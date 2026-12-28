# 「구름 위의 성」 기사·경비병·하인 3종 (애니메이션 포함)

![패키지에 들어 있는 GLB를 직접 렌더한 미리보기](preview.png)

「구름 위의 성」을 걷는 기사·경비병·하인 3종입니다. 세 모델 모두 스킨(46개 본)과 게임에 들어 있던 애니메이션 클립(idle·walk·guard, 하인은 5개)이 GLB 안에 함께 들어 있어, 그대로 불러와 재생할 수 있습니다. 색상·노멀·러프니스 맵과 알파 컷아웃(alphaTest 0.42)도 원본 그대로입니다.

[ZIP 내려받기](https://github.com/sigco3111/assets-3d-lowpoly-5/releases/download/pack-castle-above-clouds/castle-above-clouds-citizens.zip)

## 들어 있는 파일

- `knight.glb` — 기사 (by__Rx 원본 · 각색 Kiara Marku)
- `guard.glb` — 경비병 (Leonardo Carvalho 원본 · 각색 Kiara Marku)
- `servant.glb` — 하인 (Leonardo Carvalho 원본 · 각색 Kiara Marku)
- `previews/` — 모델별 렌더 이미지(PNG)
- `CREDITS.md`, `LICENSE-SOURCE.txt` — 출처·라이선스·변경 사항

## 라이선스와 크레딧

모델은 **CC BY 4.0**입니다. 저작자 표시를 하면 상업적 이용·수정·재배포가 가능합니다. 아래 표기를 게임이나 결과물에 남겨 주세요.

| 파일 | 게임 속 인물 | 원본 제작자 | 원본 페이지 |
| --- | --- | --- | --- |
| `knight.glb` | 기사 | by__Rx 원본 · 각색 Kiara Marku | https://sketchfab.com/3d-models/medieval-knight-sculpture-game-ready-6cdd055b4afa41eb9360dbbfe75c7f10 |
| `guard.glb` | 경비병 | Leonardo Carvalho 원본 · 각색 Kiara Marku | https://sketchfab.com/3d-models/fuse-civilian-1-6fc4bddf4d364e6b9fa2f050011e03ce |
| `servant.glb` | 하인 | Leonardo Carvalho 원본 · 각색 Kiara Marku | https://sketchfab.com/3d-models/fuse-civilian-2-671bd73d045f47b4952fe2899772e124 |

표기 예시: `"기사" — by__Rx 원본 · 각색 Kiara Marku, CC BY 4.0, 원본: https://sketchfab.com/3d-models/medieval-knight-sculpture-game-ready-6cdd055b4afa41eb9360dbbfe75c7f10 (각색: Kiara Marku, 「구름 위의 성」)`

## 참고

- 원작 게임은 본 행렬을 프레임별 팔레트 텍스처로 구워 재생합니다. 이 팩은 그 팔레트를 표준 glTF 스킨과 애니메이션 채널로 옮긴 것으로, 클립 이름과 길이(idle 6.58s·walk 1.16s·guard 4.90s)는 게임 값 그대로입니다. 애니메이션 없이 열면 idle 첫 프레임 자세로 보입니다. 게임 코드·배경·소품·음원은 들어 있지 않습니다.
- 원작 게임: https://github.com/KiaraMarku/castle-above-the-clouds · 플레이: https://kiaramarku.github.io/castle-above-the-clouds/
- 한국어판: https://github.com/sigco3111/castle-above-the-clouds
- 이 팩은 원작자와 무관한 팬 배포물이며, 원작자의 보증을 의미하지 않습니다.
