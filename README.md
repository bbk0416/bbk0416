# 배병권 | Security Engineer · Network & Infrastructure

육군에서 정보통신·정보보호 업무를 수행했습니다. 네트워크와 서버를 운영했고, 이후 취약점 분석·평가, 보안관제, 사이버위협 분석 업무를 맡았습니다.

취약점 점검에서는 발견한 항목을 담당부서와 확인하고 실제 조치가 끝났는지 재점검하는 일을 해왔습니다. 개인 프로젝트도 이런 실무 경험에서 출발한 것들이 많습니다.

## 실무 경험

- **취약점관리:** 2021~2024년 취약점 1,138건 식별, 1,054건 조치 완료 확인(92.6%). 연간 점검 계획을 세우고, 분기별로 조치 현황을 관리한 뒤 약 1년 후 공식 이행점검을 진행
- **네트워크:** Cisco·H3C·HP·Juniper 장비 설정과 운영. RIP·OSPF·BGP, VLAN, ACL 구성 및 라우팅·L2 장애 분석
- **서버:** Solaris·CentOS 운영, JEUS JVM 상태 모니터링용 Shell Script와 경고 화면 제작. 시스템 파일 삭제 장애 당시 기존 백업으로 직접 복원(OS 재설치 없음)
- **보안관제:** Splunk SPL·Lookup·대시보드 구성. TMS의 반복 오탐성 이벤트는 Lookup 조건으로 SIEM 조회 결과에서 제외하고, NAC 이벤트는 IP·MAC 과거 이력을 함께 확인. TMS 장비 자체의 탐지 규칙을 변경한 것은 아님
- **SOAR:** 안랩 SOAR 도입 과정에서 요구사항 검토, 미지정 기능인 수동 상황등록·상태관리 직접 구현 및 초기 운영 적용. EML 분석 플레이북은 개발·시험까지만 진행(운영 미적용)
- **가상화:** VMware Workstation 및 vCenter·ESXi를 이용한 보안위협 분석 시험환경 구성·관리(상용 서비스 운영 아님)

## 취약점 신고·공공 보안 활동

- **KVE 식별번호 3건:** KVE-2022-0820 / KVE-2024-0341 / KVE-2025-0231
- **2026 공공 CVD·VDP 시범사업:** 8개 서비스 점검, 취약점 7건 신고, 공식 유효 판정 5건(2건 무효)
- **국가정보원 초청:** CVD·VDP 시범사업 관련 행사 참석(2026.12.04)
- **2023.10.12:** 대통령 주재 ‘청년 화이트해커와의 대화’ 참석(청와대 영빈관)
- **CCE 2023:** 사이버공격방어대회 공공부문 준우승(팀)
- **CyberNet 2023:** 대한민국 우승팀 구성원으로 참가
- **Locked Shields 2023:** 대한민국 Blue Team 네트워크 분야 참가
- **2010:** 전국기능경기대회 컴퓨터정보통신 직종 1위 / Cisco Korea NetRiders 최우수상(팀)

## 논문

**Cyber Kill Web: Graph analytics for security telemetry aligned with MITRE ATT&CK® and reproducible evaluation**

- *Computers & Security* 171 (2026), Article 105085 — 단독저자
- [논문 DOI](https://doi.org/10.1016/j.cose.2026.105085) · [재현성 자료(OSF)](https://osf.io/gzs7k/)

## 대표 개인 프로젝트

### [VulnFlow](https://github.com/bbk0416/vulnflow)
Nessus·OpenVAS·CSV·XLSX 취약점 결과를 받아 자산과 취약점을 정리하고, 담당자 지정부터 조치·재검증·승인·증빙까지 추적하는 도구입니다. **공개 베타**이며 실제 고객 운영 실적은 없습니다.

### [BreachScope](https://github.com/bbk0416/BreachScope)
Windows Event Log를 정규화하고 탐지 결과를 시간·세션 기준으로 묶어 사건 흐름을 분석하는 DFIR 도구입니다. 합성·통제 데이터로 평가했으며 실제 기업 로그 검증은 하지 않았습니다.

### KillWeb
보안 이벤트를 MITRE ATT&CK 기반 조사 그래프로 연결하고, 재현 가능한 평가 자료와 함께 정리한 연구입니다. 위 논문 및 OSF 자료에서 확인할 수 있습니다.

### VulnSignal
KEV·EPSS·CPE를 활용한 취약점 우선순위 검토 프로젝트입니다. 자산·watchlist·alert·권한·감사기록 등을 구현한 **포트폴리오 MVP**이며 고객 운영 서비스는 아닙니다.

## 기타 프로젝트

- **MCP-Guard** — MCP 도구 권한 및 실행 경계 문제를 검토한 PoC(2026 공모전 제출)
- **AuditSeal-CT** — ESP32-S3 기반 USB 감사 동글 시제품(실기기 전체 흐름 검증 미완료)
- **ORACLE-ZERO** — 합성 환경에서 패치 전후 공격경로를 비교하는 시뮬레이터

## 링크

- [BBK Security Portfolio](https://bbk0416.github.io/bbk-security-portfolio/)
- [LinkedIn](https://www.linkedin.com/in/bbk0416/)

군 내부자료, 개인정보, 취약점 신고 원문은 공개하지 않습니다. 시험환경 결과와 실제 업무에 적용한 기능은 구분해 적었습니다.
