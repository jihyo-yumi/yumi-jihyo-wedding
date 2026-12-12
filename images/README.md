# images 폴더

사진·리소스를 아래 이름으로 넣으면 청첩장 HTML이 자동으로 사용합니다. (없는 파일은 `[입력 필요]` 칸으로 보임)

| 파일 | 용도 |
|---|---|
| `cover.webp` | 커버 사진 (세로 4:5 권장) |
| `intro-1.webp` `intro-2.webp` | 인트로 폴라로이드 사진 2장 (정사각형으로 잘려 보임) |
| `groom.webp` `bride.webp` | 신랑·신부 소개 사진 (3:4 권장) |
| `date.webp` | 예식 일시(달력) 위 사진 (정사각형으로 보임) |
| `gallery/` | 갤러리 사진 (이름 순서대로 표시) |

## 변환 방법
1. jpg·png 사진을 위 이름 그대로(또는 `gallery/`에) 넣는다.
2. 프로젝트 폴더에서 `python3 tools/build_images.py` 실행
   - WebP로 압축하고 원본은 `_originals/` (갤러리는 `_originals/gallery/`)로 옮김
   - 갤러리 썸네일(`gallery/thumbs/`)은 얼굴이 잘리지 않게 생성, 목록은 `gallery/gallery.js`에 기록
3. `wedding-invitation.html`을 열어 확인

`_originals/`는 백업이므로 청첩장을 올릴 때는 빼도 됩니다.
