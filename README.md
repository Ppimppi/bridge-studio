# Bridge Studio

API 사이에서 데이터 구조가 다를 때 원본 JSON을 대상 시스템의 형식에 맞게 변환하고 검사하는 클라이언트 도구. AI 응답을 서비스에서 사용하는 데이터 형식으로 바꾸는 과정 등에 활용할 수 있습니다.

## 실행 / 배포
- `index.html`, `style.css`, `app.js`, `README.md`를 같은 폴더에 두고 `index.html`을 엽니다.
- GitHub 저장소 `bridge-studio`를 Public으로 생성하고 네 파일을 루트에 업로드합니다.
- Settings → Pages → Deploy from a branch → main → / (root) → Save.

## 사용법
1. 원본 JSON 객체 또는 배열을 입력합니다.
2. 원본 경로, 출력 경로, 목표 자료형, 필수 여부를 지정합니다.
3. Transform payload를 눌러 변환하고 결과와 규칙별 검증을 확인합니다.
4. 오류가 없으면 결과를 복사하거나 JSON 파일로 다운로드합니다.

## 핵심 로직
- 점 경로를 분리하고 원본 객체를 단계적으로 탐색합니다. 배열은 `items.0.name`과 같이 인덱스로 조회합니다.
- Keep/String/Number/Boolean 변환을 지원하며 필수 원본 누락, 잘못된 형 변환, 중복 및 상하위 출력 경로 충돌을 검출합니다.
- 출력은 중첩 객체입니다. `__proto__`, `constructor`, `prototype`을 경로로 허용하지 않습니다.
- 오류가 있으면 결과 복사 및 다운로드를 제한하고 입력 변경 시 이전 결과를 무효화합니다.

## 제한
실제 API 연결이나 서버 저장은 제공하지 않습니다. 배열 전체 복사는 Keep으로 가능하지만 출력 배열을 경로로 새로 조립하는 기능, 와일드카드, 점을 포함한 키, JSON Schema 검증은 지원하지 않습니다. 브라우저의 JSON 숫자 정밀도 제한이 적용됩니다. 복사는 브라우저 권한에 따라 제한될 수 있습니다.

## 기술
HTML, CSS, JavaScript, DOM API, JSON API, Blob API. 별도 설치 없이 사용 가능.
