# API 명세서
이 문서는 `img-host-server` 프로젝트의 API 명세서입니다. 
해당 API는 파일 업로드, 수정, 다운로드, 삭제와 사용자 등록 기능을 제공합니다.

## 기본 정보
- API URL: `https://img.aleph.kr`

## 인증
일부 엔드포인트는 사용자 인증을 요구합니다. 인증은 HTTP 헤더의 `X-Username`과 `X-Secret` 값을 통해 처리됩니다.
- `X-Username`: 사용자 이름
- `X-Secret`: 사용자의 비밀번호 (랜덤 생성 후 제공)

## 엔드포인트 목록

### 1. 파일 업로드

```
POST /files
```

파일을 서버에 업로드합니다.

- **요청**
  - 헤더: 
    ```
    X-Username: <username>
    X-Secret: <secret>
    Content-Type: multipart/form-data
    ```
  - 바디: 
    - `file`: 업로드할 파일 (multipart/form-data)
    - `filename` (선택): 지정할 파일명 (기본값은 업로드 파일명)
- **응답**
  - 성공: 
    ```json
    {"code": 201, "msg": "파일 업로드 성공: <filename>"}
    ```
  - 실패: 
    - `401 Unauthorized`: 인증 실패
    - `400 Bad Request`: 잘못된 요청 (파일명 유효성 검사 실패 등)
    - `409 Conflict`: 동일한 파일명 존재
    - `500 Internal Server Error`: 서버 오류
- **참고사항**: 최대 파일 크기 10MB, 파일명은 한글, 알파벳, 숫자, `_`, `-`, `.`만 허용

### 2. 파일 수정

```
PUT /files/{filename}
```

기존 파일을 새로운 파일로 덮어씁니다.

- **요청**
  - 헤더: 
    ```
    X-Username: <username>
    X-Secret: <secret>
    Content-Type: multipart/form-data
    ```
  - 경로 파라미터: 
    - `filename`: 수정할 파일명
  - 바디: 
    - `file`: 새로운 파일 (multipart/form-data)
- **응답**
  - 성공: 
    ```json
    {"code": 200, "msg": "파일 수정 성공: <filename>"}
    ```
  - 실패: 
    - `401 Unauthorized`: 인증 실패
    - `400 Bad Request`: 잘못된 요청
    - `404 Not Found`: 파일이 존재하지 않음
    - `500 Internal Server Error`: 서버 오류
- **참고사항**: 지정된 파일이 존재해야 함

### 3. 파일 다운로드

```
GET /files/{username}/{filename}
```

파일을 다운로드합니다.

- **요청**
  - 경로 파라미터: 
    - `username`: 사용자 이름
    - `filename`: 다운로드할 파일명
    - `size`: 리사이징할 크기 (예: "100x100")
- **응답**
  - 성공: 파일 데이터 (Content-Type은 파일 형식에 따라 다름)
  - 실패: 
    - `400 Bad Request`: 경로 파라미터 누락
    - `400 Bad Request`: 잘못된 크기 형식
    - `400 Bad Request`: 지원하지 않는 이미지 형식
      - 지원하는 이미지 형식: jpg, jpeg, png, webp
    - `404 Not Found`: 파일이 존재하지 않음
- **참고사항**: 인증이 필요하지 않음

### 4. 파일 삭제

```
DELETE /files/{filename}
```

파일을 삭제합니다.

- **요청**
  - 헤더: 
    ```
    X-Username: <username>
    X-Secret: <secret>
    ```
  - 경로 파라미터: 
    - `filename`: 삭제할 파일명
- **응답**
  - 성공: 
    ```json
    {"code": 200, "msg": "파일 삭제 성공: <filename>"}
    ```
  - 실패: 
    - `401 Unauthorized`: 인증 실패
    - `400 Bad Request`: 파일명 누락
    - `404 Not Found`: 파일이 존재하지 않음
    - `500 Internal Server Error`: 서버 오류
- **참고사항**: 인증된 사용자만 자신의 파일을 삭제 가능

### 5. 사용자 등록

```
POST /users
```

새로운 사용자를 등록합니다.

- **요청**
  - 헤더: 
    ```
    Authorization: <admin_password>
    Content-Type: application/json
    ```
  - 바디: 
    ```json
    {"username": "<new_username>"}
    ```
- **응답**
  - 성공: 
    ```json
    {"code": 201, "msg": "사용자 등록 성공: Secret Key: <random_secret>"}
    ```
  - 실패: 
    - `403 Forbidden`: 관리자 인증 실패
    - `400 Bad Request`: 잘못된 요청
    - `409 Conflict`: 이미 존재하는 사용자명
    - `500 Internal Server Error`: 서버 오류
- **참고사항**: 요청 성공 시 랜덤 생성된 `Secret Key`를 반환합니다. 해당 비밀번호는 재발급이 불가하며 모든 비밀번호는 암호화하여 안전하게 저장됩니다.