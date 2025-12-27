# シェルのRGBカラー制御とBase64エンコードされたRGBデータの抽出

## 概要

このドキュメントでは、以下の2つのトピックについて解説します：

1. シェルでRGB（24ビットTrue Color）を使用したカラー制御
2. C言語でBase64エンコードされたRGBデータをデコード・抽出する方法

## 1. シェルでのRGBカラー制御

### 従来の16色カラーコード

従来のANSIカラーコードは16色（基本8色 + 明るい8色）のみをサポートしていました：

```bash
# Text attributes
#  0  All attributes off
#  1  Bold on
#  4  Underscore
#  5  Blink on
#  7  Reverse video on
#  8  Concealed on

# Foreground colors
#  0;30   Black          1;30   Dark Gray
#  0;34   Blue           1;34   Light Blue
#  0;32   Green          1;32   Light Green
#  0;36   Cyan           1;36   Light Cyan
#  0;31   Red            1;31   Light Red
#  0;35   Purple         1;35   Light Purple
#  0;33   Brown          1;33   Yellow
#  0;37   Light Gray     1;37   White

# Background colors
#  40   Black
#  41   Red
#  42   Green
#  43   Yellow
#  44   Blue
#  45   Magenta
#  46   Cyan
#  47   White
```

### 24ビットTrue Colorの使用

モダンなターミナルでは、RGB値を直接指定して約1677万色を表現できます。

#### エスケープシーケンス構文

```bash
# 前景色（文字色）
\033[38;2;<R>;<G>;<B>m

# 背景色
\033[48;2;<R>;<G>;<B>m

# リセット
\033[0m
```

- `R`, `G`, `B` は 0〜255 の整数値

#### 基本的な使用例

```bash
#!/bin/bash

# 前景色の例
echo -e "\033[38;2;255;0;0mRed text\033[0m"           # 赤 (255,0,0)
echo -e "\033[38;2;0;255;0mGreen text\033[0m"         # 緑 (0,255,0)
echo -e "\033[38;2;0;0;255mBlue text\033[0m"          # 青 (0,0,255)
echo -e "\033[38;2;255;165;0mOrange text\033[0m"      # オレンジ (255,165,0)
echo -e "\033[38;2;138;43;226mPurple text\033[0m"     # 紫 (138,43,226)

# 背景色の例
echo -e "\033[48;2;255;0;0mRed background\033[0m"
echo -e "\033[48;2;0;255;0mGreen background\033[0m"
echo -e "\033[48;2;0;0;255mBlue background\033[0m"

# 前景色と背景色の組み合わせ
echo -e "\033[38;2;255;255;0m\033[48;2;0;0;255mYellow on Blue\033[0m"

# 属性との組み合わせ（太字）
echo -e "\033[1;38;2;255;0;0mBold Red text\033[0m"
```

#### Bash Promptでの使用

```bash
# PS1などで使用する場合は \[ \] で囲む
PS1="\[\033[38;2;100;200;255m\]\u@\h\[\033[0m\]:\[\033[38;2;255;100;50m\]\w\[\033[0m\]\$ "
```

#### ターミナルのTrue Colorサポート確認

```bash
# True Colorサポートを確認
echo $COLORTERM  # "truecolor" または "24bit" が表示されればサポートあり
```

**対応ターミナル:**
- iTerm2
- Windows Terminal
- GNOME Terminal
- Alacritty
- Kitty
- その他多くのモダンなターミナル

## 2. Base64エンコードされたRGBデータの抽出（C言語）

### 概要

Base64エンコードされたバイナリデータをデコードし、RGB値（各ピクセル3バイト）を抽出する方法を示します。

### 完全な実装例

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdint.h>

// Base64デコード用のテーブル
static const unsigned char base64_table[256] = {
    ['A'] = 0,  ['B'] = 1,  ['C'] = 2,  ['D'] = 3,  ['E'] = 4,  ['F'] = 5,
    ['G'] = 6,  ['H'] = 7,  ['I'] = 8,  ['J'] = 9,  ['K'] = 10, ['L'] = 11,
    ['M'] = 12, ['N'] = 13, ['O'] = 14, ['P'] = 15, ['Q'] = 16, ['R'] = 17,
    ['S'] = 18, ['T'] = 19, ['U'] = 20, ['V'] = 21, ['W'] = 22, ['X'] = 23,
    ['Y'] = 24, ['Z'] = 25, ['a'] = 26, ['b'] = 27, ['c'] = 28, ['d'] = 29,
    ['e'] = 30, ['f'] = 31, ['g'] = 32, ['h'] = 33, ['i'] = 34, ['j'] = 35,
    ['k'] = 36, ['l'] = 37, ['m'] = 38, ['n'] = 39, ['o'] = 40, ['p'] = 41,
    ['q'] = 42, ['r'] = 43, ['s'] = 44, ['t'] = 45, ['u'] = 46, ['v'] = 47,
    ['w'] = 48, ['x'] = 49, ['y'] = 50, ['z'] = 51, ['0'] = 52, ['1'] = 53,
    ['2'] = 54, ['3'] = 55, ['4'] = 56, ['5'] = 57, ['6'] = 58, ['7'] = 59,
    ['8'] = 60, ['9'] = 61, ['+'] = 62, ['/'] = 63, ['='] = 64
};

typedef struct {
    uint8_t r;
    uint8_t g;
    uint8_t b;
} RGB;

// Base64デコード関数
unsigned char* base64_decode(const char* input, size_t* out_len) {
    size_t in_len = strlen(input);
    if (in_len % 4 != 0) return NULL;

    *out_len = in_len / 4 * 3;
    if (input[in_len - 1] == '=') (*out_len)--;
    if (input[in_len - 2] == '=') (*out_len)--;

    unsigned char* output = malloc(*out_len);
    if (!output) return NULL;

    size_t i, j;
    for (i = 0, j = 0; i < in_len;) {
        uint32_t a = input[i] == '=' ? 0 : base64_table[(unsigned char)input[i]];
        uint32_t b = input[i+1] == '=' ? 0 : base64_table[(unsigned char)input[i+1]];
        uint32_t c = input[i+2] == '=' ? 0 : base64_table[(unsigned char)input[i+2]];
        uint32_t d = input[i+3] == '=' ? 0 : base64_table[(unsigned char)input[i+3]];

        uint32_t triple = (a << 18) | (b << 12) | (c << 6) | d;

        if (j < *out_len) output[j++] = (triple >> 16) & 0xFF;
        if (j < *out_len) output[j++] = (triple >> 8) & 0xFF;
        if (j < *out_len) output[j++] = triple & 0xFF;

        i += 4;
    }

    return output;
}

// RGB値を抽出する関数
RGB* extract_rgb_values(const unsigned char* data, size_t data_len, size_t* rgb_count) {
    // データ長がRGBの倍数でない場合はエラー
    if (data_len % 3 != 0) {
        return NULL;
    }

    *rgb_count = data_len / 3;
    RGB* rgb_array = malloc(sizeof(RGB) * (*rgb_count));
    if (!rgb_array) return NULL;

    for (size_t i = 0; i < *rgb_count; i++) {
        rgb_array[i].r = data[i * 3];
        rgb_array[i].g = data[i * 3 + 1];
        rgb_array[i].b = data[i * 3 + 2];
    }

    return rgb_array;
}

// ANSIカラーコードで表示
void print_rgb_ansi(RGB rgb) {
    printf("\033[48;2;%d;%d;%dm  \033[0m RGB(%d, %d, %d)\n",
           rgb.r, rgb.g, rgb.b, rgb.r, rgb.g, rgb.b);
}

int main() {
    // 例: RGB値をbase64エンコードしたもの
    // 元データ: R=255,G=0,B=0 (赤), R=0,G=255,B=0 (緑), R=0,G=0,B=255 (青)
    const char* base64_data = "/wAAAP8AAAD/";  // "\xFF\x00\x00\x00\xFF\x00\x00\x00\xFF"

    printf("Base64 encoded data: %s\n\n", base64_data);

    // 1. Base64デコード
    size_t decoded_len;
    unsigned char* decoded = base64_decode(base64_data, &decoded_len);
    if (!decoded) {
        fprintf(stderr, "Base64 decode failed\n");
        return 1;
    }

    printf("Decoded %zu bytes\n", decoded_len);

    // 2. RGB値を抽出
    size_t rgb_count;
    RGB* rgb_values = extract_rgb_values(decoded, decoded_len, &rgb_count);
    if (!rgb_values) {
        fprintf(stderr, "RGB extraction failed\n");
        free(decoded);
        return 1;
    }

    printf("Extracted %zu RGB values:\n\n", rgb_count);

    // 3. RGB値を表示
    for (size_t i = 0; i < rgb_count; i++) {
        printf("Pixel %zu: ", i);
        print_rgb_ansi(rgb_values[i]);
    }

    // メモリ解放
    free(decoded);
    free(rgb_values);

    return 0;
}
```

### コンパイルと実行

```bash
gcc -o rgb_extractor rgb_extractor.c
./rgb_extractor
```

### 出力例

```
Base64 encoded data: /wAAAP8AAAD/

Decoded 9 bytes
Extracted 3 RGB values:

Pixel 0:   RGB(255, 0, 0)     # 赤い四角が表示される
Pixel 1:   RGB(0, 255, 0)     # 緑の四角が表示される
Pixel 2:   RGB(0, 0, 255)     # 青い四角が表示される
```

### 処理フロー

1. **Base64デコード** (`base64_decode()`):
   - Base64文字列をバイナリデータに変換
   - 4文字ごとに3バイトにデコード
   - パディング文字 `=` を考慮

2. **RGB抽出** (`extract_rgb_values()`):
   - デコードされたバイナリデータから3バイトずつ読み取り
   - RGB構造体の配列として格納

3. **表示** (`print_rgb_ansi()`):
   - ANSIエスケープシーケンスを使用して色付き表示
   - 背景色として2文字分の四角を表示

### Base64エンコーディングの仕組み

Base64は3バイト（24ビット）を4文字（各6ビット）にエンコードします：

```
入力: 0xFF 0x00 0x00  (赤のRGB)
      11111111 00000000 00000000

Base64グループ化 (6ビットずつ):
      111111 110000 000000 000000
      63     48     0      0
      /      w      A      A
```

### 画像フォーマットの場合

PNG/JPEGなどの画像フォーマットの場合は、デコード後にさらに画像フォーマットのパースが必要です：

```c
// stb_imageライブラリを使用する例
#define STB_IMAGE_IMPLEMENTATION
#include "stb_image.h"

int width, height, channels;
unsigned char* img = stbi_load_from_memory(decoded, decoded_len,
                                           &width, &height, &channels, 3);
// imgからRGB値を取得
// img[0] = R, img[1] = G, img[2] = B, img[3] = R, ...
```

## まとめ

- **シェルのRGBカラー**: `\033[38;2;R;G;Bm` で前景色、`\033[48;2;R;G;Bm` で背景色を設定
- **Base64デコード**: 4文字を3バイトに変換するアルゴリズム
- **RGB抽出**: デコードされたバイナリデータから3バイトずつ読み取り
- **統合**: 抽出したRGB値をANSIエスケープシーケンスで表示可能

この組み合わせにより、Base64エンコードされたRGBデータをデコードし、ターミナル上で視覚的に表示することができます。
