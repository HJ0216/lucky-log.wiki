# 기술 선택 과정 및 문제 해결

## 기술 선택 과정

### ORM 결정 과정
**JPA**
- **장점**
  - `DDL Auto` 기능으로 초기 개발 환경(DB 스키마) 세팅이 간편
  - 메서드 기반으로 쿼리가 생성되므로 반복적인 CRUD 코드 작성 필요 없음
- **단점**
  - 복잡한 쿼리는 성능이 떨어짐
  - 의도하지 않은 성능 문제 발생 가능(N+1 문제 등)

**MyBatis**
- **장점**
  - 쿼리 성능 관리가 직관적이며 SQL 주도 개발에 유리
  - 동적 쿼리 작성이 쉬움
- **단점**
  - XML/Annotation 기반 쿼리 작성
  - CRUD 등 반복 작업이 많아짐

**최종 ORM**
- **JPA**
  - 프로젝트 도메인 구조가 복잡하지 않고 CRUD 중심이기 때문에 JPA의 개발 생산성이 높음
  - 연관관계 매핑, 메서드 기반 쿼리(Repository 인터페이스), Cascade 등 JPA 기능을 익숙하게 활용 가능


---
### DB 연결 방식 결정 과정
**EC2 내 직접 설치**
- **장점**: EC2 한 곳에서 애플리케이션과 DB를 함께 관리할 수 있어 초기 관리 포인트가 적음
- **단점**
  - EC2 인스턴스 장애 발생 시 애플리케이션 + DB 모두에 영향
  - 스토리지 확장, 백업/복구 등 관련 기능 수동 관리 필요

**RDS**
- **장점**: 장애 복구, 자동 백업 제공, 읽기 전용 Read Replica 등 편의 기능 제공
- **단점**
  - 초기 설정(보안 그룹, 네트워크 그룹 등) 과정이 EC2 직접 설치보다 복잡
  - 비용이 EC2 내 직접 설치보다 증가할 수 있음

**최종 DB 연결 방식**
- **RDS**
  - EC2에 MySQL을 함께 운영할 경우 리소스 부족 및 장애 위험이 큼
  - 데이터 안정성(백업/복구)과 확장성을 고려할 경우 RDS가 적합


---
### 배포 방식 결정 과정
**EC2 내 직접 빌드 & 배포**
- **장점**: 모든 작업(테스트, 빌드, 실행)을 EC2 한 곳에서 처리 → 관리 포인트가 적음
- **단점**: 빌드/테스트 시 CPU·메모리 리소스 부족으로 서버 장애 발생  
→ 리소스 분리 필요

**CI/CD**  
**1. GitHub Actions**
- **장점**
  - GitHub 서버 리소스를 사용하여 테스트·빌드 수행 → EC2 부담 제거
  - GitHub 저장소와 연동
- **단점**: 파이프라인 작성 필요

**2. Jenkins**
- **장점**: 자유로운 커스터마이징 가능
- **단점**: 초기 설정 부담이 GitHub Actions보다 큼

**최종 배포 방식**
- **GitHub Actions**
  - EC2에서 테스트/빌드가 실행될 때 리소스 부족 문제가 지속적으로 발생
  - GitHub Actions는 GitHub 제공 리소스로 테스트·빌드를 수행하여 안정적


---
### 인증/인가 방식 결정 과정
**Session**
- **장점**: Thymeleaf에서 Spring Security Session을 위한 편의 기능 제공
- **단점**
  - 세션 저장소(메모리/Redis/ElastiCache 등)을 관리해야 함
  - 서버 확장 시 세션 공유 구성 필요

**JWT**
- **장점**: 서버 측 세션 저장소가 필요 없음
- **단점**: SSR 기반(Thymeleaf)의 경우, 불필요한 토큰 주고받기 과정 증가

**최종 인증/인가 방식**
- **Session**
  - SSR(서버 사이드 렌더링) 환경에서 JWT보다 Session 방식을 간편하게 관리할 수 있음


---
### Session 저장 방식 결정 과정
**1. In Memory**  
- **장점**: 별도 설정 없이 JVM 메모리에 세션 저장 가능
- **단점**: 서버 재시작 시 세션이 모두 초기화됨  
→ 개발 단계에서 서버를 자주 재시작하므로 사용이 어려움

**2. Local Redis**  
- **장점**: 서버 재시작과 무관하게 세션 유지 가능
- **단점**: 개발 PC마다 Redis를 설치해야 해서 환경 불일치 가능성 존재    
→ Docker 사용으로 환경 차이를 줄이는 방식으로 개선 가능

**3. Docker 기반 Redis**  
- **장점**: 개발 환경을 표준화할 수 있고, 팀 개발 시 환경 세팅이 쉬워짐
- **단점**: 운영 환경에서 Docker를 세션 저장소로 직접 운용할 경우 관리 대상이 증가(환경변수, 헬스 체크, 스토리지 설정 등)

**4. AWS ElastiCache**  
- **장점**: 운영 환경에서 가장 안정적, 설정이 Docker보다 간단, 장애 자동 복구, 스냅샷 자동 백업 등 추가 기능 제공  
→ 운영 환경(Session Storage)으로 적합

**최종 Session 저장 방식**
- 개발 환경: Docker Redis
- 운영 환경: ElastiCache Redis



---
## 문제 해결
### Session에 저장하지 않는 객체의 직렬화 오류 발생
**문제**  
명시적으로 Session에 저장하지 않았음에도 불구하고, RedirectAttributes의 FlashAttribute 사용 시 직렬화 오류 발생

**원인**  
`RedirectAttributes.addFlashAttribute()`는 내부적으로 FlashMap을 사용하며, FlashMap 자체가 **Session에 임시 저장**되기 때문에 객체가 **Serializable**을 구현해야 함

**Flash Attributes 동작 방식**
1. Redirect 직전: FlashMap을 Session에 저장
2. Redirect 이후: 다음 요청에서 FlashMap의 데이터를 Model로 자동 추가
3. 다음 요청 처리 완료 시점: FlashMap을 Session에서 자동 삭제

**해결**
- [x] FlashAttributes에 담기는 객체에 `Serializable` 구현
- [ ] Redirect URL에 쿼리 파라미터로 전달

이번 프로젝트에서는 전달해야 하는 데이터 양이 많아 URL 파라미터로 포함하기에 부적합  
따라서 FlashAttributes를 유지하고, 직렬화 구현을 통해 오류 해결


---
### EC2 서버에서 실행 시 로그 시간이 KST와 다르게 출력
**문제**  
로컬 환경에서는 로그 시간이 KST로 출력되지만, EC2 서버에서 실행 시 로그 시간이 KST와 다르게 출력됨

**원인**
1. 서버 OS Timezone이 UTC로 설정됨
  - EC2 기본 설정은 UTC 기준
2. JVM Timezone 결정 우선순위
  - 실행 옵션에 `-Duser.timezone=...` 이 있으면 최우선 적용
  - 해당 옵션이 없을 경우 OS Timezone을 그대로 사용  
    → 서버 OS가 UTC일 경우, JVM도 UTC 기준으로 동작

**해결**
```bash
# EC2 서버 timezone 확인
date

# 리눅스 시스템에서 표준 시간대 설정 파일 교체
sudo ln -sf /usr/share/zoneinfo/Asia/Seoul /etc/localtime

# tzdata 패키지를 재설치하여 최신 timezone 데이터로 갱신
sudo yum reinstall -y tzdata
```

**추가 정리 (+)**
로그 시간 및 데이터 일관성을 위해 Timezone을 단일 기준(KST)으로 고정해야 하며, 다음 3가지 설정을 모두 맞추는 것이 중요
1. Server Timezone: OS 레벨에서 KST 설정
2. JVM Timezone
  - OS Timezone보다 우선 적용되는 경우에 대비
  - JVM 실행 옵션에 명시적으로 설정(`-Duser.timezone=Asia/Seoul`)
3. DB Timezone: DB와 애플리케이션 간 시간 불일치 방지(`time_zone: Asia/Seoul`)