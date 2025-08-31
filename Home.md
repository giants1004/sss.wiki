Welcome to the sss wiki!


# Create a Figma-ready UI kit package with JSON frames, tokens, and SVG components,
# then zip it for the user to download.

import json, os, zipfile, textwrap

base = "/mnt/data/worksheet_ui_kit"
os.makedirs(base, exist_ok=True)

# 1) Design tokens (colors, typography, spacing)
tokens = {
    "version": "1.0.0",
    "type": "design_tokens",
    "tokens": {
        "colors": {
            "primary": "#2F80ED",
            "secondary": "#F2F2F2",
            "accentGreen": "#27AE60",
            "accentRed": "#EB5757",
            "textMain": "#333333",
            "textLight": "#828282",
            "bg": "#FFFFFF",
            "border": "#E6E6E6"
        },
        "typography": {
            "fontFamily": "Pretendard, Noto Sans KR, Inter, Arial",
            "h1": {"size": 24, "weight": 700, "lineHeight": 32},
            "h2": {"size": 18, "weight": 600, "lineHeight": 26},
            "body": {"size": 16, "weight": 400, "lineHeight": 24},
            "small": {"size": 14, "weight": 400, "lineHeight": 20}
        },
        "radius": {"card": 16, "button": 10, "input": 10},
        "shadow": {"card": "0 2 8 0 rgba(0,0,0,0.05)"},
        "spacing": {"xs": 8, "sm": 12, "md": 16, "lg": 24, "xl": 32}
    }
}
with open(os.path.join(base, "figma_tokens.json"), "w", encoding="utf-8") as f:
    json.dump(tokens, f, ensure_ascii=False, indent=2)

# 2) Frame JSON for import (compatible with common JSON-to-Figma plugins)
frames = {
    "document": {
        "children": [
            {
                "type": "FRAME",
                "name": "App Shell",
                "absoluteBoundingBox": {"x": 0, "y": 0, "width": 1440, "height": 900},
                "fills": [{"type": "SOLID", "color": {"r": 1, "g": 1, "b": 1}}],
                "children": [
                    {
                        "type": "RECTANGLE",
                        "name": "Header",
                        "absoluteBoundingBox": {"x": 0, "y": 0, "width": 1440, "height": 60},
                        "fills": [{"type": "SOLID", "color": {"r": 0.184, "g": 0.502, "b": 0.929}}]
                    },
                    {
                        "type": "FRAME",
                        "name": "Sidebar",
                        "absoluteBoundingBox": {"x": 0, "y": 60, "width": 220, "height": 840},
                        "fills": [{"type": "SOLID", "color": {"r": 0.949, "g": 0.949, "b": 0.949}}],
                        "children": [
                            {
                                "type": "TEXT",
                                "name": "Menu / 문제 출제",
                                "characters": "문제 출제",
                                "style": {"fontSize": 16, "fontWeight": 600, "fill": {"r":0.2,"g":0.2,"b":0.2}},
                                "absoluteBoundingBox": {"x": 24, "y": 100, "width": 160, "height": 24}
                            },
                            {
                                "type": "TEXT",
                                "name": "Menu / 학습 기록",
                                "characters": "학습 기록",
                                "style": {"fontSize": 16, "fontWeight": 400, "fill": {"r":0.2,"g":0.2,"b":0.2}},
                                "absoluteBoundingBox": {"x": 24, "y": 140, "width": 160, "height": 24}
                            },
                            {
                                "type": "TEXT",
                                "name": "Menu / 다운로드",
                                "characters": "다운로드",
                                "style": {"fontSize": 16, "fontWeight": 400, "fill": {"r":0.2,"g":0.2,"b":0.2}},
                                "absoluteBoundingBox": {"x": 24, "y": 180, "width": 160, "height": 24}
                            }
                        ]
                    },
                    {
                        "type": "FRAME",
                        "name": "MainContent",
                        "absoluteBoundingBox": {"x": 220, "y": 60, "width": 1220, "height": 840},
                        "children": [
                            {
                                "type": "RECTANGLE",
                                "name": "Card / 문제 출제",
                                "cornerRadius": 16,
                                "strokes": [{"type": "SOLID", "color": {"r": 0.902, "g": 0.902, "b": 0.902}}],
                                "fills": [{"type": "SOLID", "color": {"r": 1, "g": 1, "b": 1}}],
                                "absoluteBoundingBox": {"x": 240, "y": 100, "width": 380, "height": 220}
                            },
                            {
                                "type": "RECTANGLE",
                                "name": "Card / 학습 기록",
                                "cornerRadius": 16,
                                "strokes": [{"type": "SOLID", "color": {"r": 0.902, "g": 0.902, "b": 0.902}}],
                                "fills": [{"type": "SOLID", "color": {"r": 1, "g": 1, "b": 1}}],
                                "absoluteBoundingBox": {"x": 640, "y": 100, "width": 380, "height": 220}
                            },
                            {
                                "type": "RECTANGLE",
                                "name": "Card / 다운로드",
                                "cornerRadius": 16,
                                "strokes": [{"type": "SOLID", "color": {"r": 0.902, "g": 0.902, "b": 0.902}}],
                                "fills": [{"type": "SOLID", "color": {"r": 1, "g": 1, "b": 1}}],
                                "absoluteBoundingBox": {"x": 240, "y": 340, "width": 780, "height": 220}
                            }
                        ]
                    }
                ]
            },
            {
                "type": "FRAME",
                "name": "Screen / 문제 출제",
                "absoluteBoundingBox": {"x": 0, "y": 920, "width": 1440, "height": 900},
                "children": [
                    {
                        "type": "FRAME",
                        "name": "Options Panel",
                        "absoluteBoundingBox": {"x": 0, "y": 0, "width": 420, "height": 900},
                        "fills": [{"type": "SOLID", "color": {"r": 0.98, "g": 0.98, "b": 0.98}}]
                    },
                    {
                        "type": "FRAME",
                        "name": "Question List",
                        "absoluteBoundingBox": {"x": 420, "y": 0, "width": 1020, "height": 900},
                        "fills": [{"type": "SOLID", "color": {"r": 1, "g": 1, "b": 1}}]
                    }
                ]
            }
        ]
    }
}
with open(os.path.join(base, "frames.json"), "w", encoding="utf-8") as f:
    json.dump(frames, f, ensure_ascii=False, indent=2)

# 3) Basic SVG component set (Buttons, Inputs, Card)
components_svg = textwrap.dedent("""
<svg xmlns="http://www.w3.org/2000/svg" width="1200" height="800">
  <rect x="20" y="20" width="360" height="200" rx="16" fill="#FFFFFF" stroke="#E6E6E6"/>
  <text x="40" y="60" font-family="Arial" font-size="18" font-weight="700" fill="#333">Card / Title</text>

  <rect x="40" y="90" width="300" height="44" rx="10" fill="#F2F2F2" stroke="#E6E6E6"/>
  <text x="50" y="118" font-family="Arial" font-size="14" fill="#828282">Input / Placeholder</text>

  <rect x="40" y="150" width="140" height="44" rx="10" fill="#2F80ED"/>
  <text x="70" y="178" font-family="Arial" font-size="14" fill="#FFF">Primary</text>

  <rect x="200" y="150" width="140" height="44" rx="10" fill="#FFFFFF" stroke="#2F80ED"/>
  <text x="235" y="178" font-family="Arial" font-size="14" fill="#2F80ED">Secondary</text>

  <!-- Table -->
  <rect x="420" y="20" width="760" height="200" rx="12" fill="#FFFFFF" stroke="#E6E6E6"/>
  <text x="440" y="50" font-family="Arial" font-size="18" font-weight="700" fill="#333">Table</text>
  <rect x="440" y="70" width="720" height="36" fill="#F9F9F9" stroke="#E6E6E6"/>
  <text x="450" y="93" font-family="Arial" font-size="14" fill="#333">Header 1</text>
  <text x="650" y="93" font-family="Arial" font-size="14" fill="#333">Header 2</text>
  <text x="850" y="93" font-family="Arial" font-size="14" fill="#333">Header 3</text>

  <!-- Chart placeholders -->
  <rect x="20" y="260" width="360" height="220" rx="16" fill="#FFFFFF" stroke="#E6E6E6"/>
  <text x="40" y="290" font-family="Arial" font-size="18" font-weight="700" fill="#333">Bar Chart</text>

  <rect x="420" y="260" width="360" height="220" rx="16" fill="#FFFFFF" stroke="#E6E6E6"/>
  <text x="440" y="290" font-family="Arial" font-size="18" font-weight="700" fill="#333">Pie Chart</text>

  <!-- Badge/Tag -->
  <rect x="820" y="260" width="120" height="36" rx="18" fill="#E6F0FE"/>
  <text x="850" y="284" font-family="Arial" font-size="14" fill="#2F80ED">NEW</text>
</svg>
""").strip()

with open(os.path.join(base, "components.svg"), "w", encoding="utf-8") as f:
    f.write(components_svg)

# 4) README with import instructions
readme = textwrap.dedent("""
# Worksheet UI Kit (Figma-ready)

이 패키지는 Figma에서 바로 사용할 수 있는 JSON 프레임/토큰과 SVG 컴포넌트를 포함합니다.

## 포함 파일
- `frames.json` : JSON-to-Figma 플러그인으로 불러오면 App Shell/Screen이 생성됩니다.
- `figma_tokens.json` : 디자인 토큰(컬러, 타이포, 간격). Tokens Studio 등으로 임포트하세요.
- `components.svg` : 버튼/인풋/카드/테이블 기본 컴포넌트 SVG. Figma로 드래그&드롭하여 컴포넌트화하세요.

## 사용 방법
1) Figma 열기 → 프로젝트 생성
2) `Plugins → Browse Community`에서 다음 설치
   - JSON 임포트 플러그인 (예: "JSON to Figma")
   - Tokens 관리 플러그인 (예: "Tokens Studio for Figma")
3) `frames.json`을 JSON 임포트 플러그인으로 불러오기
4) `figma_tokens.json`을 Tokens 플러그인으로 임포트 후, 스타일(Colors/Typography)에 바인딩
5) `components.svg`를 Figma 캔버스로 드래그 & 드롭 → 원하는 요소를 선택해 `Create Component`로 전환

## 권장 폰트
- Pretendard / Noto Sans KR

## 컬러 프리셋
- Primary: #2F80ED
- Secondary: #F2F2F2
- AccentGreen: #27AE60
- AccentRed: #EB5757
- TextMain: #333333
- TextLight: #828282

## 레이아웃 가이드
- 헤더 높이: 60px
- 사이드바 폭: 220px
- 카드 라운드: 16px
- 기본 패딩: 16/24/32

즐거운 디자인 작업 되세요!
""").strip()

with open(os.path.join(base, "README.md"), "w", encoding="utf-8") as f:
    f.write(readme)

# 5) Zip everything
zip_path = "/mnt/data/worksheet-ui-kit.zip"
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for fname in ["figma_tokens.json", "frames.json", "components.svg", "README.md"]:
        z.write(os.path.join(base, fname), arcname=fname)

zip_path
