<html>
<body>
<!--StartFragment--><html><head></head><body><h1>DevFlow Wiki</h1><blockquote><p>⚠️ 이 위키는 현재 진행 중인 <strong>DevFlow 2차 프로젝트</strong>의 내용을 반영합니다.<br>애플리케이션 및 인프라 아키텍처는 개발·통합 과정에서 변경될 수 있으며, 변경사항은 지속적으로 문서에 반영합니다.</p></blockquote><h2>프로젝트 개요</h2><p><strong>DevFlow</strong>는 프로젝트 및 업무 관리 기능과 <strong>DevOps 운영 상태를 하나의 환경에서 관리·확인할 수 있도록 구성하는 프로젝트 관리 시스템</strong>입니다.</p><p>단순한 프로젝트/업무 관리 기능 구현에 그치지 않고, <strong>AWS · Kubernetes · GitLab CI/CD · Monitoring 환경을 직접 구축하고 애플리케이션과 통합하는 것</strong>을 주요 목표로 합니다.</p><h3>주요 기능</h3><ul><li><p>사용자 회원가입 / 로그인 및 JWT 기반 인증</p></li><li><p>프로젝트 생성 및 관리</p></li><li><p>프로젝트 팀원 등록 및 관리</p></li><li><p>업무(Task) 생성 및 관리</p></li><li><p>업무 담당자 지정 및 상태 변경</p></li><li><p>AWS 기반 클라우드 인프라 구축</p></li><li><p>Kubernetes 기반 Frontend / Backend 배포</p></li><li><p>GitLab CI/CD Pipeline을 통한 Build / Test / Image Build / Deploy 자동화</p></li><li><p>Prometheus / Grafana 기반 애플리케이션 및 Kubernetes 모니터링</p></li><li><p>HPA를 활용한 애플리케이션 Auto Scaling</p></li><li><p>Health Check 및 Kubernetes Liveness / Readiness Probe 구성</p></li></ul><hr><h2>프로젝트 목표</h2><h3>2차 프로젝트</h3><p>2차 프로젝트에서는 <strong>애플리케이션의 핵심 기능과 DevOps 인프라를 연결하여 실제 배포 가능한 환경을 구축하는 것</strong>을 목표로 합니다.</p><ul><li><p>Frontend / Backend 기본 기능 구현</p></li><li><p>PostgreSQL 기반 데이터베이스 구성</p></li><li><p>Docker 기반 애플리케이션 컨테이너화</p></li><li><p>AWS 네트워크 및 Kubernetes 환경 구축</p></li><li><p>Self-managed GitLab 및 GitLab Runner 구축</p></li><li><p>GitLab CI/CD Pipeline 구성</p></li><li><p>Kubernetes 자동 배포 환경 구축</p></li><li><p>Prometheus / Grafana 기반 모니터링</p></li><li><p>HPA 및 Health Check 구성</p></li><li><p>장애 상황 및 Rollback 검증</p></li></ul><h3>3차 프로젝트</h3><p>3차 프로젝트에서는 2차 프로젝트에서 구축한 환경을 기반으로 <strong>애플리케이션 기능과 DevOps 가시성을 고도화</strong>할 예정입니다.</p><ul><li><p>프로젝트 관리 기능 고도화</p></li><li><p>업무 검색 / 필터 / 페이지네이션</p></li><li><p>사용자 및 프로젝트 관리 기능 확장</p></li><li><p>CI/CD 상태 시각화</p></li><li><p>배포 상태 및 이력 확인</p></li><li><p>Kubernetes / 애플리케이션 상태 시각화</p></li><li><p>모니터링 데이터와 프로젝트 관리 기능 연계</p></li><li><p>운영 및 장애 대응 기능 고도화</p></li></ul><hr><h2>현재 진행 상황</h2>
영역 | 상태
-- | --
기획 / 기능 요구사항 | 정리 완료
시스템 아키텍처 | 초안 작성 완료, 세부 구성 조정 중
Backend 개발환경 | Java 21 / Gradle / Spring Boot 환경 구성 완료
Backend DB 연동 | PostgreSQL 연동 완료
Backend 공통 구조 | Response / Exception / Swagger 구성 완료
회원가입 / 로그인 | 구현 및 동작 검증 완료
JWT 인증 / 인가 | 추가 구현 진행
Project / ProjectMember | 구현 예정
Task 관리 | 구현 예정
Frontend 개발환경 | React + Vite 기반 구성 및 Build 검증 완료
Frontend Docker | Image Build / Container 실행 검증 완료
Backend Docker | Backend Dockerfile 준비 및 검증 예정
AWS / Kubernetes | Terraform 및 EKS 배포 구조 검토 중
GitLab | Self-managed GitLab 구축 진행 예정
GitLab Runner | GitLab 구축 후 등록 예정
CI/CD Pipeline | .gitlab-ci.yml 1차 작성 완료, Runner 연동 예정
Monitoring | Prometheus / Grafana 구성 예정
HPA / 운영 검증 | 애플리케이션 배포 이후 진행 예정

<blockquote><p>역할은 주요 담당 영역을 기준으로 구분하며, 실제 통합 과정에서는 영역 간 협업을 통해 진행합니다.</p></blockquote><hr><h2>문서 목차</h2><ul><li><p>[[프로젝트 개요]]</p></li><li><p>[[기능 요구사항]]</p></li><li><p>[[비기능 요구사항]]</p></li><li><p>[[API 명세서]]</p></li><li><p>[[ERD]]</p></li><li><p>[[기술 스택]]</p></li><li><p>[[프로젝트 구조]]</p></li><li><p>[[시스템 아키텍처]]</p></li><li><p>[[AWS 인프라 아키텍처]]</p></li><li><p>[[Kubernetes 구성]]</p></li><li><p>[[CI CD 파이프라인]]</p></li><li><p>[[모니터링 구성]]</p></li><li><p>[[Git 브랜치 전략]]</p></li><li><p>[[개발 환경]]</p></li><li><p>[[기능별 구현 문서]]</p></li><li><p>[[트러블슈팅]]</p></li></ul><hr><h2>문서 관리 기준</h2><p>GitHub Wiki는 프로젝트의 <strong>현재 구조와 구현 상태를 설명하는 기술 문서</strong>를 중심으로 관리합니다.</p><p>기능 또는 인프라 구조가 변경될 경우 관련 Wiki 문서도 함께 수정하여 실제 프로젝트 상태와 문서의 차이가 발생하지 않도록 관리합니다.</p><p>주요 설계 결정 및 트러블슈팅 내용은 각 기능별 구현 문서 또는 트러블슈팅 문서에 기록합니다.</p><hr><h2>참고</h2><ul><li><p><strong>소스 코드 관리:</strong> GitHub Repository</p></li><li><p><strong>이슈 / PR 트래킹:</strong> GitHub Issues / Pull Requests</p></li><li><p><strong>CI/CD:</strong> Self-managed GitLab / GitLab Runner</p></li><li><p><strong>인프라:</strong> AWS / Terraform / Kubernetes</p></li><li><p><strong>모니터링:</strong> Prometheus / Grafana</p></li><li><p><strong>회의 및 진행 기록:</strong> 팀 협업 문서에서 별도 관리</p></li></ul></body></html><!--EndFragment-->
</body>
</html>