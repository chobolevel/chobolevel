<div align="center">

# 개발자 강인재

### About Me

쿼리 실행 계획 분석부터 인증 아키텍처 설계, 모니터링 환경 구축까지 폭넓게 경험한 백엔드 개발자입니다.<br>
라이브러리를 쓰는 것에 그치지 않고 직접 만들어보며 내부 동작을 이해하려 합니다.<br>
현재 Logback 기반 커스텀 로깅 SDK를 직접 설계하고 개발 중입니다.

[![Velog](https://img.shields.io/badge/Velog-20C997?style=flat-square&logo=velog&logoColor=white)](https://velog.io/@rodaka123)
[![Email](https://img.shields.io/badge/Email-rodaka123@naver.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:rodaka123@naver.com)

</div>

<br>

## 🛠 Tech Stack

<div align="center">

| 분류 | 기술 |
|------|------|
| Language | Java · Kotlin |
| Backend | Spring Boot · Spring Security · MyBatis · Spring Data JPA · QueryDSL |
| Database | MySQL · Oracle · Redis · PostgreSQL |
| Infra | Docker · GitHub Actions · Nginx · Linux |
| Monitoring | Spring Actuator · Prometheus · Grafana · Loki |
| Frontend | Next.js · React Query · Chakra UI |

</div>

<br>

## 🚀 Featured Projects

### [Logging SDK](https://github.com/chobolevel/logging)
Spring Boot 애플리케이션에 **의존성 하나로 끼워 넣을 수 있는** 커스텀 로깅 라이브러리

`Logback AppenderBase` 확장 기반으로 직접 설계한 SDK입니다. 단순 사용을 넘어 라이브러리 레벨에서 확장 가능한 구조(인코더 / 어펜더 플러그인 방식)를 직접 고민하고 구현했습니다.

`Java` `Logback` `Spring Boot AutoConfiguration`

---

### [초로 (chobolevel)](https://github.com/chobolevel/log)
개발 학습 내용을 기록하고 실제 서비스 운영 환경을 직접 구축해본 **개인 기술 블로그 플랫폼**

인증 시스템, 실시간 채팅, 파일 업로드부터 CI/CD와 모니터링까지 — 기능 구현을 넘어 서비스 운영에 필요한 인프라까지 직접 설계하고 구축했습니다.

- JWT 기반 인증/인가, WebSocket(STOMP) 실시간 채팅, S3 Presigned URL 파일 업로드
- Prometheus + Grafana + Loki 기반 모니터링 환경 구축, Discord Webhook 오류 알림
- API Warm-up 로직으로 초기 응답 시간 **3초 → 500ms** 개선
- GitHub Actions + Docker + Jib 기반 CI/CD 파이프라인 구축

`Kotlin` `Spring Boot` `WebSocket` `Flyway` `Docker` `Prometheus` `Grafana`

<br>

## 📊 GitHub Stats

<div align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=chobolevel&hide_border=true" />
</div>

<br>

## ✍️ Recent Posts

기술 학습과 문제 해결 경험을 [Velog](https://velog.io/@rodaka123)에 기록하고 있습니다.

<!-- velog-posts-start -->
- [[인증/인가 시리즈 #3] Refresh Token Rotation과 키 관리(Spring Boot + Kotlin)](https://velog.io/@rodaka123/%EC%9D%B8%EC%A6%9D%EC%9D%B8%EA%B0%80-%EC%8B%9C%EB%A6%AC%EC%A6%88-3-Refresh-Token-Rotation%EA%B3%BC-%ED%82%A4-%EA%B4%80%EB%A6%ACSpring-Boot-Kotlin)  `2026.11.27`
- [[인증/인가 시리즈 #2] JWT와 Access Token 구현(Spring Boot + Kotlin)](https://velog.io/@rodaka123/%EC%9D%B8%EC%A6%9D%EC%9D%B8%EA%B0%80-%EC%8B%9C%EB%A6%AC%EC%A6%88-2-JWT%EC%99%80-Access-Token-%EA%B5%AC%ED%98%84Spring-Boot-Kotlin)  `2026.10.27`
- [[인증/인가 시리즈 #1] 인증/인가와 Session 방식 인증(Spring Boot + Kotlin)](https://velog.io/@rodaka123/%EC%9D%B8%EC%A6%9D%EC%9D%B8%EA%B0%80%EC%99%80-Session-%EB%B0%A9%EC%8B%9D-%EC%9D%B8%EC%A6%9DSpring-Boot-Kotlin)  `2026.10.07`
- [캐시는 언제부터 필요할까 - 부하테스트를 통한 크로스오버 지점 찾기 기록](https://velog.io/@rodaka123/%EC%BA%90%EC%8B%9C%EB%8A%94-%EC%96%B8%EC%A0%9C%EB%B6%80%ED%84%B0-%ED%95%84%EC%9A%94%ED%95%A0%EA%B9%8C-%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8%EB%A5%BC-%ED%86%B5%ED%95%9C-%ED%81%AC%EB%A1%9C%EC%8A%A4%EC%98%A4%EB%B2%84-%EC%A7%80%EC%A0%90-%EC%B0%BE%EA%B8%B0-%EA%B8%B0%EB%A1%9D)  `2026.09.28`
- [LATERAL JOIN은 언제 사용할까](https://velog.io/@rodaka123/LATERAL-JOIN%EC%9D%80-%EC%96%B8%EC%A0%9C-%EC%82%AC%EC%9A%A9%ED%95%A0%EA%B9%8C)  `2026.09.16`
<!-- velog-posts-end -->

</div>
