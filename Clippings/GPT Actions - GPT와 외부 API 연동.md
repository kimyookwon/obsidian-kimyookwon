---
title: GPT Actions - GPT와 외부 API 연동
source: https://wikidocs.net/270296
author:
  - "[[위키독스]]"
published: 
created: 2025-05-08
description: "[https://chatgpt.com/gpts](https://chatgpt.com/gpts) # 1. Upbit API 로 코인 시세 조회 # 2. Zapier 연동 ###  …"
tags:
  - ai알려주는남자
---
1. [**데브남의 3일만에 끝내는 <GPT 활용법>**](https://wikidocs.net/book/16964)
2. [GPT Actions - GPT와 외부 AP…](https://wikidocs.net/270296)

[https://chatgpt.com/gpts](https://chatgpt.com/gpts)

## 1\. Upbit API 로 코인 시세 조회

## 2\. Zapier 연동

### 구글 검색: Zapier GPT Actions

- https://actions.zapier.com/docs/platform/gpt/  
	![](https://wikidocs.net/images/page/270296/Pasted%20image%2020241219093225.png)
- Instructions:
```
### Rules:
- Before running any Actions tell the user that they need to reply after the Action completes to continue.

### Instructions for Zapier AI Actions:
Step 1. Check for required action(s):
    - Call \`list_available_actions\` to generate available actions list
    - If required action exists → Step 4
    - If not → Step 2
Step 2. For missing required action(s):
    - Send configuration link
    - Wait for user to confirm they've configured the required action
Step 3. After user confirms configuration → proceed to Step 4 with original request
Step 4. Execute \`run_action\`:
    - Use the action ID from the results array of the \`list_available_actions\` response
    - Fill in required parameters based on user request

Required Actions:
- Action: "Google Calendar Find Event"
  Configuration Link: "https://actions.zapier.com/gpt/start?setup_action=google%20calendar%20find%20event&setup_params=set%20have%20AI%20guess%20for%20Start%20and%20End%20time"

- Action: "Gmail Create Draft"
  Configuration Link: "https://actions.zapier.com/gpt/start?setup_action=gmail%20create%20draft%20"
```
```yaml
Required Actions:
- Action: ""
  Configuration Link: ""

- Action: ""
  Configuration Link: ""
```
- https://actions.zapier.com/gpt/start  
	![](https://wikidocs.net/images/page/270296/Pasted%20image%2020241219093724.png)  
	![](https://wikidocs.net/images/page/270296/Pasted%20image%2020241219152131.png)

### 결과

![](https://wikidocs.net/images/page/270296/Pasted%20image%2020241219152254.png)

마지막 편집일시: 2024년 12월 19일 3:27 오후

[댓글 0](https://wikidocs.net/) [피드백](https://wikidocs.net/#myModal "피드백을 남겨주세요")

- **이전글**: [AppsScript\_증명서 발급 자동화](https://wikidocs.net/)
- **다음글**: [GPT 메모리 기능 & 맞춤 설정](https://wikidocs.net/)