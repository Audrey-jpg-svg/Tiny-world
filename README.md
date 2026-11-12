# Tiny World

사주의 오행으로 매일 다른 만다라를 만들어 주는 단일 HTML 웹앱입니다. 생년월일을 넣으면 오늘의 만다라가 가운데에 놓이고, 지난 날들은 작은 행성처럼 주위를 돕니다.

## 실행

카메라 기능은 보안 컨텍스트(https 또는 localhost)에서만 동작합니다. `index.html`을 더블클릭(file://)하면 카메라가 안 켜집니다.

```bash
python3 -m http.server 8765
# 브라우저에서 http://localhost:8765 열기
```

GitHub Pages(https)로 배포해도 카메라가 동작합니다. Settings > Pages > Deploy from a branch > main / root.

## 참고

- 손동작과 얼굴 인식은 MediaPipe 모델을 CDN(jsdelivr, googleapis)에서 불러오므로 인터넷 연결이 필요합니다.
- 생년월일과 기록은 브라우저 localStorage에만 저장되며 서버로 보내지 않습니다.
- 폰트: Bitcount Single, Butterfly Kids, Montserrat, SUITE (`fonts/`). 각 폰트의 라이선스를 확인해 주세요.
