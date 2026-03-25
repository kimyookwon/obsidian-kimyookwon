---
title: "Claude-Obsidian MCP 연결하기"
source: "https://orangecake.tistory.com/26"
author:
  - "[[OC]]"
published: 2025-04-08
created: 2025-04-27
description: "설치방법 Smithery.ai 에서 obsidian MCP 검색 https://smithery.ai/server/obsidian-mcp Obsidian | SmitheryInspect available tools by running:smithery.ai 절대경로 붙여넣고 json for window 복사  Claude config.json 에 넣기 claude desktop - 좌측상단 버튼 - File - Settings - Developer - edit config 버튼 - claude_desktop_config.json 파일  {  \"mcpServers\": {    \"obsidian-mcp\": {      \"command\": \"cmd\",      \"args\": [        \"/c\",       .."
tags:
  - "clippings"
---
![claude-obsidian.png](https://orangecake.tistory.com/claude-obsidian.png)

## 설치방법

### Smithery.ai 에서 obsidian MCP 검색

[https://smithery.ai/server/obsidian-mcp](https://smithery.ai/server/obsidian-mcp)

[

Obsidian | Smithery

Inspect available tools by running:

smithery.ai

](https://smithery.ai/server/obsidian-mcp)

절대경로 붙여넣고 json for window 복사

![etc-image-1](https://blog.kakaocdn.net/dn/b7fwGl/btsNcsn0kd1/xiSLhP9A15ufdED36DJtS0/img.png)

etc-image-1

### Claude config.json 에 넣기

- claude desktop - 좌측상단 버튼 - File - Settings - Developer - edit config 버튼 - claude\_desktop\_config.json 파일

![etc-image-3](https://blog.kakaocdn.net/dn/cpteA1/btsNbOyiJ09/75nGYs9INcL3h6fwvTKKN0/img.png)

etc-image-3

```bash
{
  "mcpServers": {
    "obsidian-mcp": {
      "command": "cmd",
      "args": [
        "/c",
        "npx",
        "-y",
        "@smithery/cli@latest",
        "run",
        "obsidian-mcp",
        "--config",
        "{\"vaultPath\":\"C:\\\\Users\\\\user\\\\OneDrive\\\\문서\\\\obsidian_onedrive\"}"
      ]
    }
  }
}
```

mcp 설치가 처음이라면 아래 글 참고

[https://orangecake.tistory.com/22](https://orangecake.tistory.com/22)

[

claude - notion mcp 연결하기

https://www.youtube.com/watch?v=opl0m4SVB80 25.03.26 기준 작성 / 25.03.07 보완1. Notion API 설정Notion API 통합 페이지(https://www.notion.so/my-integrations) 에서 API 키 발급발급받은 API 키 복사해두기2. Notion 페이지와 통

orangecake.tistory.com

](https://orangecake.tistory.com/22)

두개 이상의 mcp 를 설치한다면 이런식으로 들어가야할것

```bash
{
  "mcpServers": {
    "notion": {
      "command": "npx",
      "args": ["-y", "@suekou/mcp-notion-server"],
      "env": {
         "NOTION_API_TOKEN": "---notionAPI키 입력위치---"
      }
    },
    "youtube-data-mcp-server": {
      "command": "cmd",
      "args": [
        "/c",
        "npx",
        "-y",
        "@smithery/cli@latest",
        "run",
        "@icraft2170/youtube-data-mcp-server",
        "--config",
        "{\"youtubeApiKey\":\"---youtubeAPI키 입력위치---\",\"youtubeTranscriptLang\":\"en\"}"
      ]
    },
    "obsidian-mcp": {
          "command": "cmd",
          "args": [
            "/c",
            "npx",
            "-y",
            "@smithery/cli@latest",
            "run",
            "obsidian-mcp",
            "--config",
            "{\"vaultPath\":\"C:\\\\Users\\\\user\\\\OneDrive\\\\문서\\\\obsidian_onedrive\"}"
          ]
    }
  }
}
```

  
  
이후 완전히 껐다 끄기(그냥 창닫기로는 안됨. 윈도우 우측하단 아이콘으로 꺼야됨). 작업관리자를 열어서 완전 종료 시켜도 됨

![etc-image-5](https://blog.kakaocdn.net/dn/DS9qm/btsNcnmLlOO/7IFzmyHHD5Bx14GHaIPUck/img.png)

etc-image-5

## Claude - Obsidian MCP 로 할 수 있는 것

### 개괄

![etc-image-6](https://blog.kakaocdn.net/dn/Hm88b/btsNbeEozin/9KiuIeDFDZqD2qK7k5Rp0K/img.png)

etc-image-6

- 노트 생성하기
	- 마크다운 형식의 새 노트 작성
	- 특정 볼트(vault)에 노트 저장
- 노트 관리하기
	- 기존 노트 읽기
	- 노트 내용 편집 (추가, 삽입, 교체)
	- 노트 이동 또는 이름 변경
	- 노트 삭제
- 태그 관리
	- 노트에 태그 추가
	- 노트에서 태그 제거
	- 태그 이름 변경
- 검색 기능
	- 볼트 내에서 특정 내용 검색
	- 파일명 검색
	- 태그 검색
- 디렉토리 관리
	- 새 디렉토리 생성

### 노트 목록 확인

![etc-image-7](https://blog.kakaocdn.net/dn/kFcVh/btsNcX8Srbb/5HToKZWrwrDUREKlO8se10/img.png)

etc-image-7

### 노트 생성하기

![etc-image-8](https://blog.kakaocdn.net/dn/n2eUl/btsNbxDx0sl/7AA4aEP77xfKx6barpzaE0/img.png)

etc-image-8

#### '' 카테고리의 다른 글

| [Claude - Notion MCP 연결하기 2 (공식 Notion MCP)](https://orangecake.tistory.com/37) (0) | 2025.04.11 |
| --- | --- |
| [Claude - 컴퓨터 파일시스템 연결](https://orangecake.tistory.com/27) (0) | 2025.04.08 |
| [mcp 사용을 위한 npx, uvx 설치](https://orangecake.tistory.com/24) (0) | 2025.04.07 |
| [claude desktop 폰트바꾸기](https://orangecake.tistory.com/23) (0) | 2025.04.07 |
| [Claude-Youtube mcp 연결하기](https://orangecake.tistory.com/25) (0) | 2025.04.07 |

댓글 0