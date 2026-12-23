# 자동차 금융 상담 API

차량 정보와 고객 상담 내역을 관리하는 서버 API입니다.

## 주요 기능

- 차량 정보: 제조사 · 모델 · 등급 · 트림 등록, 조회, 수정
- 상담 내역: 등록, 고객명 · 연락처 · 트림 수정
- 입력값 검사

## 사용 기술

Java 17, Spring Boot, JPA, PostgreSQL, Swagger

## 실행

```bash
cp .env.example .env    # DB 정보를 채웁니다
./gradlew bootRun
```

## API 문서 화면

![상담 내역 API 목록](images/car1.png)

차량 정보 API: [1](images/car2.png) · [2](images/car3.png) · [3](images/car4.png)
