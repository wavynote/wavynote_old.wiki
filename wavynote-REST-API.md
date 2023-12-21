<H1>wavynote REST API</H1>

<H2>목차</H2>

- [wavynote REST API](#wavynote-rest-api)
- [Flowchart 기반 REST API 리스트업](#flowchart-기반-rest-api-리스트업)
- [요구사항](#요구사항)
- [요청](#요청)
- [응답](#응답)
- [나의노트 페이지](#나의노트-페이지)
  - [존재하는 모든 폴더 목록 조회](#존재하는-모든-폴더-목록-조회)
  - [특정 폴더에 존재하는 모든 노트 조회](#특정-폴더에-존재하는-모든-노트-조회)
  - [폴더 추가](#폴더-추가)
  - [특정 폴더 이름 변경](#특정-폴더-이름-변경)
  - [특정 폴더 삭제](#특정-폴더-삭제)
  - [노트가 저장되는 폴더 변경](#노트가-저장되는-폴더-변경)
  - [내가 작성한 특정 노트 삭제](#내가-작성한-특정-노트-삭제)
  - [전체 폴더를 대상으로 노트 내용 검색](#전체-폴더를-대상으로-노트-내용-검색)
  - [특정 폴더를 대상으로 글 내용 검색](#특정-폴더를-대상으로-글-내용-검색)
  - [내가 작성한 노트 저장](#내가-작성한-노트-저장)
  - [내가 작성한 노트를 특정 대상에게 보내기](#내가-작성한-노트를-특정-대상에게-보내기)
  - [내가 작성한 노트를 오픈 노트에 공유하기](#내가-작성한-노트를-오픈-노트에-공유하기)
  - [내가 작성한 노트를 랜덤 매칭을 통해 (비슷한 관심 주제를 갖는)임의의 대상에게 보내기](#내가-작성한-노트를-랜덤-매칭을-통해-비슷한-관심-주제를-갖는임의의-대상에게-보내기)
  - [내가 작성한 노트 조회](#내가-작성한-노트-조회)
  - [내가 작성한 노트 갱신](#내가-작성한-노트-갱신)
- [받은노트 페이지](#받은노트-페이지)
  - [노트를 주고 받는 대화방 목록 조회(최대 3개)](#노트를-주고-받는-대화방-목록-조회최대-3개)
  - [특정 친구와 주고받은 노트 목록](#특정-친구와-주고받은-노트-목록)
  - [특정 노트 조회](#특정-노트-조회)
  - [특정 대화방 삭제](#특정-대화방-삭제)
- [오픈노트 페이지](#오픈노트-페이지)
  - [사용자 키워드 기반으로 오픈노트에 공유된 노트 목록 조회](#사용자-키워드-기반으로-오픈노트에-공유된-노트-목록-조회)
  - [특정 오픈노트 조회](#특정-오픈노트-조회)
  - [오픈노트 대상으로 노트 내용 검색](#오픈노트-대상으로-노트-내용-검색)
- [SignUp/SignIn 페이지](#signupsignin-페이지)
  - [로그인 요청](#로그인-요청)
  - [회원 가입 시 ID 중복 체크](#회원-가입-시-id-중복-체크)
  - [회원 가입 요청](#회원-가입-요청)

<br>

## wavynote REST API
Wavy Note에서 제공할 백엔드 API를 설계 내용을 포함한다.

<br>

## Flowchart 기반 REST API 리스트업
https://www.figma.com/file/7fY7Jos8W7BYVs141IJsT1/wavy-note?type=design&node-id=76-152&mode=design&t=xxOKgOeHLWJe8P0d-0

## 요구사항
- Wavy note에서 제공하는 REST API는 SSL(Secure Sockets Layer)이 적용된 HTTPS 프로토콜로만 호출이 가능함

<br>

## 요청
- **메서드(Method)**: API 호출 시 사용해야할 HTTP 요청 메서드
- **IP 주소**: Wavy Note 백엔드 모듈이 구동 중인 서버의 IP 주소
- **포트 번호**: Wavy Note 백엔드 모듈이 열고 있는 REST API용 HTTPS 서버 포트
- **URL**: API를 통해 제공되는 리소스마다 지정된 요청 경로로 IP주소:PORT와 함께 각 API의 엔드포인트를 구성함. 반드시 Base URL(/wavynote/v1.0)을 추가해주어야 함
- **헤더(Header)**: API 호출 시 필요한 인증 정보(현재는 Basic Authentication 방식만을 제공함)를 전달하는데 사용 (예시: Authorization: Basic {ID:PW Base64 인코딩 데이터})
- **경로 변수(Path variable)**: API 호출 시 사용자가 전달한 값을 포함해 URL을 구성할 때 사용

<br>

## 응답
- REST API 항목 별로 응답 값을 별도로 정의함

<br>

## 나의노트 페이지
### 존재하는 모든 폴더 목록 조회
- 메서드: GET
- URL: https://{ip}:{port}/wavynote/v1.0/main/folderlist?id={user_id}
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/x-www-form-urlencoded
  - 본문
    - `id`: 사용자 id
- 응답
  - 본문
    - `data`: 해당 사용자가 생성한 모든 폴더 목록
     - `folder_id`: 폴더의 고유 id 값
     - `folder_name`: 폴더 이름
     - `note_count`: 폴더에 존재하는 노트의 총 개수
  - 응답 본문 예시
    ```json
    {
        "data": [
        {
          "folder_id": "a3106a0c-5ce7-40f6-81f4-ff9b8ebb240b",
          "folder_name": "생각정리",
          "note_count": 5
        },
        {
          "folder_id": "980e71ba-0395-49aa-833e-3ebc76b3ec88",
          "folder_name": "나의웨이비노트",
          "note_count": 3
        }
      ]
    }
    ```

### 특정 폴더에 존재하는 모든 노트 조회
*노트의 수가 많아지는 경우 페이징 처리는 어떻게 해야 하는가?*<br>
*사용자가 별도의 폴더 생성 없이 노트만 추가한 경우는 어떻게 처리해야 하는가?*

- 메서드: GET
- URL: https://{ip}:{port}/wavynote/v1.0/main/notelist?uid={user_id}&fid={folder_id}
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/x-www-form-urlencoded
  - 본문
    - `uid`: 사용자 id
    - `fid`: 폴더의 고유 id 값
    - ~~`pn`: 페이지 번호~~
    - ~~`mc`: 페이지별로 보여줄 최대 노트 개수~~
- 응답
  - 본문
    - `note_id`: 해당 폴더에 존재하는 노트의 고유 id 값
    - `title`: 해당 폴더에 존재하는 노트의 제목
    - `preview`: 해당 폴더에 존재하는 노트의 본문 미리보기(글자수 제한)
  - 응답 본문 예시
    ```json
    {
        "data": [
            {
                "note_id": "09d05df1-2958-4a3d-b910-3b4fb079327b",
                "title": "나의첫번째노트",
                "preview": "나의 첫 웨이비노트 본문 내용입니다.",
            },
            {
                "note_id": "1a092b35-dc9e-472e-be39-7391ca176040",
                "title": "나의두번째노트",
                "preview": "나의 두번째 웨이비노트 본문 내용입니다."
            }
        ]
    }
    ```

### 폴더 추가
- 메서드: POST
- URL: https://{ip}:{port}/wavynote/v1.0/main/folder
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/json
  - 본문
    - `user_id`: 추가할 폴더를 소유하고 있는 사용자 ID
    - `folder_name`: 추가할 폴더 이름
  - 요청 본문 예시
    ```json
    {
        "user_id": "wavynoteadmin@gmail.com",
        "folder_name": "새해목표"
    }
    ```
- 응답
  - 본문
    - `result`: 폴더 추가에 대한 성공/실패 여부(true/false)
    - `msg`: 실패 시 반환하는 에러 메시지
  - 응답 본문 예시
    ```json
    {
        "result": "true",
        "msg": ""
    }
    ```

### 특정 폴더 이름 변경
- 메서드: PUT
- URL: https://{ip}:{port}/wavynote/v1.0/main/folder
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/json
  - 본문
    - `folder_id`: 이름을 변경할 폴더의 고유 id 값
    - `user_id`: 이름을 변경할 폴더를 소유하고 있는 사용자 ID
    - `folder_name`: 변경할 폴더 이름
  - 요청 본문 예시
    ```json
    {
        "folder_id": "a3106a0c-5ce7-40f6-81f4-ff9b8ebb240b",
        "user_id": "wavynoteadmin@gmail.com",
        "folder_name": "생각정리"
    }
    ```
- 응답
  - 본문
    - `result`: 특정 폴더 이름 변경에 대한 성공/실패 여부(true/false)
    - `msg`: 실패 시 반환하는 에러 메시지
  - 응답 본문 예시
    ```json
    {
        "result": "true",
        "msg": ""
    }
    ```

### 특정 폴더 삭제
- 메서드: DELETE
- URL: https://{ip}:{port}/wavynote/v1.0/main/folder
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/json
  - 본문
    - `user_id`: 삭제할 폴더를 소유하고 있는 사용자 ID
    - `data`: 삭제할 폴더 정보를 배열 형태로 입력
      - `folder_id`: 삭제할 폴더의 고유 id 값
      - `folder_name`: 삭제할 폴더의 이름
  - 요청 본문 예시
    ```json
    {
      "user_id": "wavynoteadmin@gmail.com",
      "data": [
        {
          "folder_id": "a3106a0c-5ce7-40f6-81f4-ff9b8ebb240b",
          "folder_name": "생각정리"
        },
        {
          "folder_id": "980e71ba-0395-49aa-833e-3ebc76b3ec88",
          "folder_name": "나의웨이비노트"
        }
      ]
    }
    ```
- 응답
  - 본문
    - `result`: 특정 폴더 삭제에 대한 성공/실패 여부(true/false)
    - `msg`: 실패 시 반환하는 에러 메시지
  - 응답 본문 예시
    ```json
    {
        "result": "true",
        "msg": ""
    }
    ```

### 노트가 저장되는 폴더 변경
- 메서드: PUT
- URL: https://{ip}:{port}/wavynote/v1.0/main/notefolder
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/json
  - 본문
    - `user_id`: 사용자 id
    - `folder_id`: 노트를 저장할 폴더의 고유 id 값
    - `notes`: 폴더를 변경할 노트의 고유한 id 값
  - 요청 본문 예시
    ```json
    {
      "user_id": "wavynoteadmin@gmail.com",
      "folder_id": "980e71ba-0395-49aa-833e-3ebc76b3ec88",
      "notes": [
        "ebec3eaf-b2f3-45f9-9d7a-4488492f7bfc",
        "09d05df1-2958-4a3d-b910-3b4fb079327b"
      ]
    }
    ```
- 응답
  - 본문
    - `result`: 노트가 저정되는 폴더 변경에 대한 성공/실패 여부(true/false)
    - `msg`: 실패 시 반환하는 에러 메시지
  - 응답 본문 예시
    ```json
    {
        "result": "true",
        "msg": ""
    }
    ```

### 내가 작성한 특정 노트 삭제
- 메서드: DELETE
- URL: https://{ip}:{port}/wavynote/v1.0/main/note
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/json
  - 본문
    - `user_id`: 사용자 id
    - `data`: 삭제할 노트 정보를 배열 형태로 입력
      - `folder_id`: 삭제할 노트가 포함되어 있는 폴더의 고유 id 값
      - `note_id`: 삭제할 노트의 고유한 id 값
  - 요청 본문 예시
    ```json
    {
      "user_id": "wavynoteadmin@gmail.com",
      "data": [
        {
          "folder_id": "a3106a0c-5ce7-40f6-81f4-ff9b8ebb240b",
          "note_id": "ebec3eaf-b2f3-45f9-9d7a-4488492f7bfc"
        },
        {
          "folder_id": "980e71ba-0395-49aa-833e-3ebc76b3ec88",
          "note_id": "09d05df1-2958-4a3d-b910-3b4fb079327b"
        }
      ]
    }
    ```
- 응답
  - 본문
    - `result`: 내가 작성한 특정 노트 삭제에 대한 성공/실패 여부(true/false)
    - `msg`: 실패 시 반환하는 에러 메시지
  - 응답 본문 예시
    ```json
    {
        "result": "true",
        "msg": ""
    }
    ```

### 전체 폴더를 대상으로 노트 내용 검색
- 메서드: GET
- URL: https://{ip}:{port}/wavynote/v1.0/search/top?id={user_id}&query={검색어}
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/x-www-form-urlencoded
  - 본문
    - `id`: 사용자 id
    - `query`: 검색어(노트의 제목과 본문에서 검색을 수행함)
- 응답
  - 본문
    - `data`: 검색된 노트 정보를 배열 형태로 전달
      - `note_id`: 검색어가 포함된 노트의 고유한 id 값
      - `title`: 검색어가 포함된 노트의 제목
      - `preview`: 검색어가 포함된 노트의 본문 미리보기
  - 응답 본문 예시
    ```json
    {
        "data": [
            {
                "note_id": "09d05df1-2958-4a3d-b910-3b4fb079327b",
                "title": "나의첫번째노트",
                "preview": "나의 첫 웨이비노트 본문 내용입니다.",
            },
            {
                "note_id": "1a092b35-dc9e-472e-be39-7391ca176040",
                "title": "나의두번째노트",
                "preview": "나의 두번째 웨이비노트 본문 내용입니다."
            }
        ]
    }
    ```

### 특정 폴더를 대상으로 글 내용 검색
- 메서드: GET
- URL: https://{ip}:{port}/wavynote/v1.0/search/folder?id={folderid}&query={검색어}
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/x-www-form-urlencoded
  - 본문
    - `id`: 검색을 수행할 폴더의 고유 id 값
    - `query`: 검색어(노트의 제목과 본문에서 검색을 수행함)
- 응답
  - 본문
    - `data`: 검색된 노트 정보를 배열 형태로 전달
      - `note_id`: 검색어가 포함된 노트의 고유한 id 값
      - `title`: 검색어가 포함된 노트의 제목
      - `preview`: 검색어가 포함된 노트의 본문 미리보기
  - 응답 본문 예시
    ```json
    {
        "data": [
            {
                "note_id": "09d05df1-2958-4a3d-b910-3b4fb079327b",
                "title": "나의첫번째노트",
                "preview": "나의 첫 웨이비노트 본문 내용입니다.",
            },
            {
                "note_id": "1a092b35-dc9e-472e-be39-7391ca176040",
                "title": "나의두번째노트",
                "preview": "나의 두번째 웨이비노트 본문 내용입니다."
            }
        ]
    }
    ```

### 내가 작성한 노트 저장
*대화 상대가 지정된 경우가 아님*<br>
*노트의 고유한 id 값은 저장 시점에 자동으로 생성(uuid)*<br>
*노트 별로 카테고리를 설정할 수 있는가?*<br>

- 메서드: POST
- URL: https://{ip}:{port}/wavynote/v1.0/write/save
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/json
  - 본문
    - `folder_id`: 내가 작성한 노트가 포함되어 있는 폴더의 고유 id 값
    - `from_id`: 작성자의 id
    - `title`: 내가 작성한 노트의 제목
    - `content`: 내가 작성한 노트의 본문 내용
    - `keywords`: 내가 작성한 노트의 키워드의 고유 id 값
  - 요청 본문 예시
    ```json
    {
        "folder_id": "980e71ba-0395-49aa-833e-3ebc76b3ec88",
        "from_id": "wavynoteadmin@gmail.com",
        "title": "나의첫번째노트",
        "content": "나의 첫 웨이비노트 본문 내용입니다.",
        "keywords": [
            "b0d88d67-01fd-47f8-b426-6ca0657d0f6e"
        ]
    }
    ```
- 응답
  - 본문
    - `result`: 내가 작성한 노트 저장에 대한 성공/실패 여부(true/false)
    - `msg`: 실패 시 반환하는 에러 메시지
  - 응답 본문 예시
    ```json
    {
        "result": "true",
        "msg": ""
    }
    ```

### 내가 작성한 노트를 특정 대상에게 보내기
- 메서드: POST
- URL: https://{ip}:{port}/wavynote/v1.0/write/send
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/json
  - 본문
    - `note_id`: 내가 작성한 노트의 고유 id 값
    - `from_id`: 작성자의 id
    - `to_id`: 내가 작성한 노트를 보내는 대상의 id
    - `conversation_id`: 대화방의 고유 id 값
  - 요청 본문 예시
    ```json
    {
        "note_id": "09d05df1-2958-4a3d-b910-3b4fb079327b",
        "from_id": "wavynoteadmin@gmail.com",
        "to_id": "somebody@naver.com",
        "conversation_id": "1afc571d-61bf-4cef-95ce-ab791f999297",
    }
    ```
- 응답
  - 본문
    - `result`: 내가 작성한 노트 보내기에 대한 성공/실패 여부(true/false)
    - `msg`: 실패 시 반환하는 에러 메시지
  - 응답 본문 예시
    ```json
    {
        "result": "true",
        "msg": ""
    }
    ```

### 내가 작성한 노트를 오픈 노트에 공유하기
*대화방에 부여되는 고유한 id 값은 저장 시점에 자동으로 생성(uuid)*

- 메서드: POST
- URL: https://{ip}:{port}/wavynote/v1.0/write/opennote
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/json
  - 본문
    - `note_id`: 오픈 노트에 공유할 노트의 고유 id 값
    - `host_id`: 공유자의 id
  - 요청 본문 예시
    ```json
    {
        "note_id": "09d05df1-2958-4a3d-b910-3b4fb079327b",
        "host_id": "wavynoteadmin@gmail.com"
    }
    ```
- 응답
  - 본문
    - `result`: 내가 작성한 노트 (오픈 노트에)공유하기에 대한 성공/실패 여부(true/false)
    - `msg`: 실패 시 반환하는 에러 메시지
  - 응답 본문 예시
    ```json
    {
        "result": "true",
        "msg": ""
    }
    ```

### 내가 작성한 노트를 랜덤 매칭을 통해 (비슷한 관심 주제를 갖는)임의의 대상에게 보내기
*응답값에 매칭된 대화방에 대한 정보가 필요한가?*

- 메서드: POST
- URL: https://{ip}:{port}/wavynote/v1.0/write/random
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/json
  - 본문
    - `note_id`: 랜덤 매칭을 통해 임의의 대상에게 보낼 노트의 고유 id 값
    - `from_id`: 노트를 보내는 사용자의 id
  - 요청 본문 예시
    ```json
    {
        "note_id": "09d05df1-2958-4a3d-b910-3b4fb079327b",
        "from_id": "wavynoteadmin@gmail.com"
    }
    ```
- 응답
  - 본문
    - `result`: 랜덤 매칭을 통한 임의의 대상에게 보내기에 대한 성공/실패 여부(true/false)
    - `msg`: 실패 시 반환하는 에러 메시지
  - 응답 본문 예시
    ```json
    {
        "result": "true",
        "msg": ""
    }
    ```

### 내가 작성한 노트 조회
*응답값에 `conversation_id`와 `to` 정보가 필요한가?*

- 메서드: GET
- URL: https://{ip}:{port}/wavynote/v1.0/write/show?uid={user_id}&nid={note_id}
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/x-www-form-urlencoded
  - 본문
    - `uid`: 사용자 id
    - `nid`: 조회 대상이 되는 노트의 고유 id 값
- 응답
  - 본문
    - `note_id`: 내가 조회한 노트의 고유 id 값
    - `folder_id`: 내가 조회한 노트가 포함되어 있는 폴더의 고유 id 값
    - `conversation_id`: 내가 조회한 노트가 포함되어 있는 대화방의 고유 id 값
    - `from_id`: 내가 조회한 노트 작성자의 id
    - `to_id`: 내가 조회한 노트를 수신한 사용자의 id
    - `save_at`: 내가 조회한 노트를 저장한 마지막 날짜 및 시간 정보
    - `send_at`: 내가 조회한 노트를 송신한 날짜 및 시간 정보
    - `title`: 내가 조회한 노트의 제목 
    - `content`: 내가 조회한 노트의 본문 내용
    - `keywords`: 내가 조회한 노트의 키워드
  - 응답 본문 예시
    ```json
    {
        "note_id": "09d05df1-2958-4a3d-b910-3b4fb079327b",
        "folder_id": "980e71ba-0395-49aa-833e-3ebc76b3ec88",
        "conversation_id": "",
        "from_id": "wavynoteadmin@gmail.com",
        "to_id": "somebody@naver.com",
        "save_at": "2023-11-01 21:00:00",
        "send_at": "2023-11-01 23:20:12",
        "title": "나의첫번째노트",
        "content": "나의 첫 웨이비노트 본문 내용입니다.",
        "keywords": [
            "b0d88d67-01fd-47f8-b426-6ca0657d0f6e"
        ]
    }
    ```

### 내가 작성한 노트 갱신
*응답값에 `conversation_id`와 `to` 정보가 필요한가?*

- 메서드: PUT
- URL: https://{ip}:{port}/wavynote/v1.0/write/save
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/json
  - 본문
    - `note_id`: 갱신할 노트의 고유 id 값
    - `folder_id`: 갱신할 노트가 포함되어 있는 폴더의 고유 id 값
    - `from_id`: 갱신할 노트 작성자의 id
    - `title`: 갱신할 노트의 제목 
    - `content`: 갱신할 노트의 본문 내용
    - `keywords`: 갱신할 노트의 키워드
  - 요청 본문 예시
    ```json
    {
        "note_id": "09d05df1-2958-4a3d-b910-3b4fb079327b",
        "folder_id": "980e71ba-0395-49aa-833e-3ebc76b3ec88",
        "from_id": "wavynoteadmin@gmail.com",
        "title": "나의첫번째노트(수정본)",
        "content": "나의 첫 웨이비노트 본문 수정 내용입니다.",
        "keywords": [
            "b0d88d67-01fd-47f8-b426-6ca0657d0f6e"
        ]
    }
    ```
- 응답
  - 본문
    - `result`: 내가 작성한 노트 갱신 요청에 대한 성공/실패 여부(true/false)
    - `msg`: 실패 시 반환하는 에러 메시지
  - 응답 본문 예시
    ```json
    {
        "result": "true",
        "msg": ""
    }
    ```

<br>

## 받은노트 페이지
### 노트를 주고 받는 대화방 목록 조회(최대 3개)
- 메서드: GET
- URL: https://{ip}:{port}/wavynote/v1.0/box/conversationlist?id={user_id}
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/x-www-form-urlencoded
  - 본문
    - `id`: 사용자 id
- 응답
  - 본문
    - `data`: 노트를 주고 받는 대화방 정보를 배열 형태로 전달
      - `conversation_id`: 대화방 고유의 id 값
      - `opp_nickname`: 대화 상대의 별명
      - `note_count`: 대화방에 존재하는 노트의 총 개수
      - `new_note`: 대화방에 읽지않은 노트가 존재하는지 여부(true:존재함 false:존재하지않음)
  - 응답 본문 예시
    ```json
    {
        "data": [
            {
                "conversation_id": "1afc571d-61bf-4cef-95ce-ab791f999297",
                "opp_nickname": "누군가",
                "note_count": 20,
                "new_note": false
            },
            {
                "conversation_id": "e1ce587c-c6c0-46fc-b59d-fd8316a4502a",
                "opp_nickname": "또다른누군가",
                "note_count": 2,
                "new_note": true
            }
        ]
    }
    ```

### 특정 친구와 주고받은 노트 목록
*받은 노트와 보낸 노트 구분은 from_id, to_id 필드를 통해서 + timestamp를 통해 노트의 순서 배치*<br>
*노트의 개수가 많은 경우 페이징 처리가 필요함*

- 메서드: GET
- URL: https://{ip}:{port}/wavynote/v1.0/box/notelist?id={conversation_id}
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/x-www-form-urlencoded
  - 본문
    - `id`: 특정 친구와 주고받은 노트 목록이 저장되는 대화방의 고유 id 값
- 응답
  - 본문
    - `data`: 특정 친구와 주고받은 노트 정보가 배열 형태로 전달(send_at을 기준으로 정렬됨)
      - `note_id`: 노트의 고유 id 값
      - `from_id`: 노트의 송신자 id
      - `to_id`: 노트의 수신자 id
      - `title`: 노트의 제목
      - `preview`: 노트의 본문 내용 미리보기
      - `send_at`: 노트를 보낸 날짜 및 시간 정보
    - 응답 본문 예시
    ```json
    {
        "data": [
            {
                "note_id": "1e5b9d7b-dfaa-4ad0-bcdb-d82cd3819650",
                "from_id": "somebody@naver.com",
                "to_id": "wavynoteadmin@gmail.com",
                "title": "일상공유해요",
                "preview": "일상공유에 대한 본문내용입니다.",
                "send_at": "2023-10-29 21:00:48"
            },
            {
                "note_id": "09d05df1-2958-4a3d-b910-3b4fb079327b",
                "from_id": "wavynoteadmin@gmail.com",
                "to_id": "somebody@naver.com",
                "title": "나의첫번째노트",
                "preview": "나의 첫 웨이비노트 본문 내용입니다.",
                "send_at": "2023-11-01 23:20:12",
            }
        ]
    }
    ```

### 특정 노트 조회
- 메서드: GET
- URL: https://{ip}:{port}/wavynote/v1.0/box/show?cid={}&nid={note_id}&uid={user_id}
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/x-www-form-urlencoded
  - 본문
    - `cid`: 조회할 노트가 존재하는 대화방의 고유 id 값
    - `nid`: 조회할 노트의 고유 id 값
    - `uid`: 사용자 id
- 응답
  - 본문
    - `note_id`: 내가 조회한 노트의 고유 id 값
    - `folder_id`: 내가 조회한 노트가 포함되어 있는 폴더의 고유 id 값
    - `conversation_id`: 내가 조회한 노트가 포함되어 있는 대화방의 고유 id 값
    - `from_id`: 내가 조회한 노트 작성자의 id
    - `to_id`: 내가 조회한 노트를 수신한 사용자의 id
    - `save_at`: 내가 조회한 노트를 저장한 마지막 날짜 및 시간 정보
    - `send_at`: 내가 조회한 노트를 송신한 날짜 및 시간 정보
    - `title`: 내가 조회한 노트의 제목 
    - `content`: 내가 조회한 노트의 본문 내용
    - `keywords`: 내가 조회한 노트의 키워드
  - 응답 본문 예시
    ```json
    {
        "note_id": "09d05df1-2958-4a3d-b910-3b4fb079327b",
        "folder_id": "980e71ba-0395-49aa-833e-3ebc76b3ec88",
        "conversation_id": "1afc571d-61bf-4cef-95ce-ab791f999297",
        "from_id": "wavynoteadmin@gmail.com",
        "to_id": "somebody@naver.com",
        "save_at": "2023-11-01 21:00:00",
        "send_at": "2023-11-01 23:20:12",
        "title": "나의첫번째노트",
        "content": "나의 첫 웨이비노트 본문 내용입니다.",
        "keywords": [
            "b0d88d67-01fd-47f8-b426-6ca0657d0f6e"
        ]
    }
    ```

### 특정 대화방 삭제
- 메서드: DELETE
- URL: https://{ip}:{port}/wavynote/v1.0/box/conversation?uid={user_id}&cid={conversation_id}
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/x-www-form-urlencoded
  - 본문
    - `uid`: 사용자 id
    - `cid`: 삭제할 대화방의 고유 id 값
- 응답
  - 본문
    - `result`: 특정 대화방 삭제에 대한 성공/실패 여부(true/false)
    - `msg`: 실패 시 반환하는 에러 메시지
  - 응답 본문 예시
    ```json
    {
        "result": "true",
        "msg": ""
    }
    ```

<br>

## 오픈노트 페이지
### 사용자 키워드 기반으로 오픈노트에 공유된 노트 목록 조회
- 메서드: GET
- URL: https://{ip}:{port}/wavynote/v1.0/opennote/list?uid={user_id}
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/x-www-form-urlencoded
  - 본문
    - `uid`: 사용자 id
- 응답
  - 본문
    - `data`: 오픈 노트에 공유된 노트 정보
     - `note_id`: 오픈 노트에 공유한 노트의 고유 id 값
     - `conversation_id`: 오픈 노트 공유를 통해 생성된 대화방 고유 id 값
     - `title`: 오픈 노트에 공유한 노트의 제목
     - `preview`: 오픈 노트에 공유한 노트의 본문 미리보기
     - `post_at`: 오픈 노트에 공유한 시간
  - 응답 본문 예시
    ```json
    {
        "data": [
        {
          "note_id": "09d05df1-2958-4a3d-b910-3b4fb079327b",
          "conversation_id": "1afc571d-61bf-4cef-95ce-ab791f999297",
          "title": "my first note",
          "preview": "This is the main text of my first wavy note.",
          "post_at": "2023-12-19 15:55:48"
        }
      ]
    }
    ```

### 특정 오픈노트 조회
- 메서드: GET
- URL: https://{ip}:{port}/wavynote/v1.0/opennote/show?nid={note_id}&cid={conversation_id}
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/x-www-form-urlencoded
  - 본문
    - `nid`: 조회할 특정 오픈 노트의 고유 id 값
    - `cid`: 조회할 특정 오픈 노트의 대화방 고유 id 값
- 응답
  - 본문
  - 응답 본문 예시
    ```json
    {
        "note_id": "09d05df1-2958-4a3d-b910-3b4fb079327b",
        "folder_id": "980e71ba-0395-49aa-833e-3ebc76b3ec88",
        "conversation_id": "1afc571d-61bf-4cef-95ce-ab791f999297",
        "from_id": "wavynoteadmin@gmail.com",
        "to_id": "somebody@naver.com",
        "save_at": "2023-11-01 21:00:00",
        "send_at": "2023-11-01 23:20:12",
        "title": "나의첫번째노트",
        "content": "나의 첫 웨이비노트 본문 내용입니다.",
        "keywords": [
            "b0d88d67-01fd-47f8-b426-6ca0657d0f6e"
        ]
    }
    ```

### 오픈노트 대상으로 노트 내용 검색
- 메서드: GET
- URL: https://{ip}:{port}/wavynote/v1.0/search/opennote?query={query}
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/x-www-form-urlencoded
  - 본문
    - `query`: 검색어
- 응답
  - 본문
    - `data`: 오픈 노트에 공유된 노트 정보
     - `note_id`: 오픈 노트에 공유한 노트의 고유 id 값
     - `conversation_id`: 오픈 노트 공유를 통해 생성된 대화방 고유 id 값
     - `title`: 오픈 노트에 공유한 노트의 제목
     - `preview`: 오픈 노트에 공유한 노트의 본문 미리보기
     - `post_at`: 오픈 노트에 공유한 시간
  - 응답 본문 예시
    ```json
    {
        "data": [
        {
          "note_id": "09d05df1-2958-4a3d-b910-3b4fb079327b",
          "conversation_id": "1afc571d-61bf-4cef-95ce-ab791f999297",
          "title": "my first note",
          "preview": "This is the main text of my first wavy note.",
          "post_at": "2023-12-19 15:55:48"
        }
      ]
    }
    ```

<br>

## SignUp/SignIn 페이지
### 로그인 요청
- 메서드: POST
- URL: https://{ip}:{port}/wavynote/v1.0/profile/signin
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/json
  - 본문
    - `id`: 로그인시 입력한 ID
    - `password`: 로그인시 입력한 패스워드
  - 요청 본문 예시
    ```json
    {
        "id": "somebody@naver.com",
        "password": "04F0BF9AB5963706415A0EC4C0E8167EBC8640B0B9A40870CDC39BE8A8DA813B"
    }
    ```
- 응답
  - 본문
    - `folder_id`: 랜딩 페이지에서 보여줄 폴더의 고유 id 값
    - `user_id`: 사용자 id
  - 응답 본문 예시
    ```json
    {
        "folder_id": "283744fe-7074-4ffa-abc6-dae8cb786058",
        "user_id": "somebody@naver.com"
    }
    ```

### 회원 가입 시 ID 중복 체크
- 메서드: GET
- URL: https://{ip}:{port}/wavynote/v1.0/profile/duplicate?id={user_id}
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/x-www-form-urlencoded
  - 본문
    - `id`: 사용자 id
- 응답
  - 본문
    - `result`: ID 중복 여부(true:중복된 ID가 없음, false:중복된 ID가 존재함)
    - `msg`: 실패 시 반환하는 에러 메시지
  - 응답 본문 예시
    ```json
    {
        "result": "false",
        "msg": "duplicated id"
    }
    ```

### 회원 가입 요청
*SIGN UP 시, 프로필 사진이 등록됨(이모지). 따라서 회원 정보에 프로필 사진 정보가 추가될 수 있도록 칼럼 추가 해야함*
- 메서드: POST
- URL: https://{ip}:{port}/wavynote/v1.0/profile/signup
- 요청
  - 헤더
    - Authorization: Basic {ID:PW Base64 인코딩 데이터}
    - Content-Type: application/json
  - 본문
    - `id`: 회원 가입시 입력한 ID
    - `password`: 회원 가입시 입력한 패스워드
    - `nickname`: 회원 가입시 입력한 닉네임
    - `keywords`: 회원 가입시 입력한 키워드
    - `emoji`: 회원 가입시 입력한 이모지
  - 요청 본문 예시
    ```json
    {
        "id": "somebody@naver.com",
        "password": "04F0BF9AB5963706415A0EC4C0E8167EBC8640B0B9A40870CDC39BE8A8DA813B",
        "nickname": "somebody",
        "keywords": [
            "b0d88d67-01fd-47f8-b426-6ca0657d0f6e"
        ],
        "emoji": "😎"
    }
    ```
- 응답
  - 본문
    - `folder_id`: 랜딩 페이지에서 보여줄 폴더의 고유 id 값
    - `user_id`: 사용자 id
  - 응답 본문 예시
    ```json
    {
        "folder_id": "283744fe-7074-4ffa-abc6-dae8cb786058",
        "user_id": "somebody@naver.com"
    }
    ```