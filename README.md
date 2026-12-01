<img src="assets/name-liquid-glass.svg" width="100%" alt="Bin0917 · Fintech · Backend · AI Security" />

<br/>

금융 서비스를 만들고, 그 안에 들어간 LLM이 정말 안전한지 숫자로 확인해요.

[![Mail](https://img.shields.io/badge/leesd365@gmail.com-191F28?style=flat-square&logo=gmail&logoColor=white)](mailto:leesd365@gmail.com)
[![Mail](https://img.shields.io/badge/leesd132@naver.com-191F28?style=flat-square&logo=naver&logoColor=white)](mailto:leesd132@naver.com)
[![solved.ac](https://img.shields.io/badge/solved.ac-Gold_5-191F28?style=flat-square)](https://solved.ac/profile/shfur132)

<br/>

## 프로젝트

### PayCycle

<sub>외국인 근로자 임금 검증 챗봇 · 2026.09 · 풀스택</sub>

챗봇 API에 AI 보안 계층을 붙였어요. NeMo Guardrails와 Presidio로 보안 서버를 분리하고, garak 공격 707건을 적용 전후로 똑같이 보내 비교했어요.

> LLM까지 닿은 공격 **82.4% → 23.8%** (p < 0.001)

`Spring Boot` `Python` `FastAPI` &nbsp;·&nbsp; [Backend](https://github.com/Foreign-In-One/Backend/tree/feature/ai-guardrail-baseline) · [Frontend](https://github.com/Foreign-In-One/Front/tree/feature/ai-chat-guardrail) · [레드티밍 결과](https://github.com/Foreign-In-One/Backend/blob/feature/ai-guardrail-baseline/security-server/redteam/results/summary.md)

<br/>

### Pray for Hana

<sub>디지털하나로 8기 최종 · 2026.04 · 우수상 1등</sub>

시니어 종교인의 헌금·연금을 하나은행과 연결하는 금융 서비스예요. 서비스를 MSA로 나누고, 잔액 확인처럼 바로 맞아야 하는 호출은 OpenFeign, 통계처럼 늦어도 되는 처리는 Kafka로 나눴어요.

`Spring Boot` `Kafka` `AWS` `Docker` &nbsp;·&nbsp; [Backend](https://github.com/PrayForHanaro/Backend) · [Frontend](https://github.com/PrayForHanaro/Frontend)

<br/>

### 아이앞으로

<sub>디지털하나로 8기 1차 · 2026.01 · 챗봇, 화면 개발</sub>

미성년 자녀 증여 플랜을 짜주는 서비스예요. 증여세 한도 같은 세법 조건을 프롬프트 규칙으로 걸고, 자녀·계좌 생성은 Prisma 트랜잭션으로 묶었어요.

`Next.js` `TypeScript` `Prisma` `OpenAI API` &nbsp;·&nbsp; [Frontend](https://github.com/F1-FamilyOne/foryouhana-mobileweb-ui)

<br/>

## 오픈소스

<a href="https://pypi.org/project/presidio-ko/"><img src="assets/card-presidio-ko.svg" width="100%" alt="presidio-ko v0.2.6 · Presidio가 한국어 문서에서 놓치는 개인정보 13종을 찾아 한국식으로 가리고, LLM용 가명화까지 해요" /></a>

```bash
pip install presidio-ko
```

<a href="https://github.com/NVIDIA/garak/pulls?q=is%3Apr+author%3ABin0917+is%3Amerged"><img src="assets/card-garak.svg" width="49%" alt="NVIDIA/garak · #2305, #2326, #2362 모두 머지" /></a> <a href="https://github.com/Bin0917/presidio-ko/releases"><img src="assets/card-releases.svg" width="49%" alt="presidio-ko 배포 기록 · v0.1.0부터 v0.2.6까지 7번" /></a>

[![PyPI](https://img.shields.io/pypi/v/presidio-ko?style=flat-square&label=PyPI&color=5B55C9)](https://pypi.org/project/presidio-ko/) [![GitHub](https://img.shields.io/badge/GitHub-presidio--ko-151426?style=flat-square&logo=github)](https://github.com/Bin0917/presidio-ko)

<br/>

## 기술

**Backend**<br/>
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" /> <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" /> <img src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka" /> <img src="https://img.shields.io/badge/OpenFeign-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="OpenFeign" />

**Frontend**<br/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" /> <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" /> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" /> <img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma" />

**Infra**<br/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" /> <img src="https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />

**AI · Security**<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=FFD43B" alt="Python" /> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" /> <img src="https://img.shields.io/badge/Presidio-5B5FC7?style=flat-square" alt="Presidio" /> <img src="https://img.shields.io/badge/NeMo%20Guardrails-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="NeMo Guardrails" />

<br/>

## 그 밖에

- 디지털하나로 8기 최종 프로젝트 **우수상 (1등)** · Pray for Hana
- 멋쟁이사자처럼 대학 10기 단풍톤 **최우수상 (2등)** · Dear Santa
- **SQLD** · **ADsP** · solved.ac **Gold 5**
