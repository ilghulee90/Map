# 나만의 경매 지도 보드 (카카오맵 · 네이버지도)

GitHub Pages에 올려 **실제 카카오맵 / 네이버지도** 위에서 경매·공매 물건을 보는 웹앱입니다.
API 키는 저장소 코드에 절대 저장하지 않고, **본인 브라우저(`localStorage`)에만 저장**합니다.

## 포함된 데이터
- 서울서부지방법원 경매 10건 (`2026타경64` 서교푸르지오 실거래가 포함)
- 온비드 서울 공매 12건 (총 22건 실제 좌표 반영)

## 설정 방법
1. 저장소 **Settings → Pages → Build and deployment**에서 `main` 브랜치 `/ (root)` 선택 후 저장
2. 아래 도메인을 사용하는 지도의 허용 도메인에 등록
   - **카카오맵**: [카카오 디벨로퍼스](https://developers.kakao.com/) → 내 애플리케이션 → 플랫폼 → Web 도메인 → `https://ilghulee90.github.io`
   - **네이버지도**: [네이버 클라우드 플랫폼](https://www.ncloud.com/) → Maps → Application → Web 서비스 URL → `https://ilghulee90.github.io`
3. 배포된 페이지(`https://ilghulee90.github.io/auction-map/`)에서 **⚙️ 키 설정** 버튼을 눌러 발급받은 키를 입력하면 바로 실제 지도 위에 말풍선 핀이 뜹니다.
