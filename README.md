<div align="center">

<img src="assets/aim-icon.png" width="96" height="96" alt="AIM">

# AIM

**철도·도로·교량 설계를 한 프로그램에서 — AI 친화 BIM 데스크톱 (Apex BIM)**

[![Latest release](https://img.shields.io/github/v/release/nonDeveloper0/AIM-releases?label=%EC%B5%9C%EC%8B%A0%20%EB%B2%84%EC%A0%84&color=095FBA)](https://github.com/nonDeveloper0/AIM-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/nonDeveloper0/AIM-releases/total?label=%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C&color=4c6a8c)](https://github.com/nonDeveloper0/AIM-releases/releases)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-5b6770)
![Status](https://img.shields.io/badge/status-%EC%B4%88%EB%8C%80%20%EB%B2%A0%ED%83%80-c58a1b)

[다운로드](#다운로드) · [새 기능](#v015-새-기능) · [주요 기능](#주요-기능) · [시작하기](#시작하기) · [AI와 함께 쓰기](#ai와-함께-쓰기) · [문의](#문의)

</div>

---

> [!NOTE]
> 이 저장소는 AIM의 **설치 파일과 릴리스 정보**만 제공합니다. 소스 코드는 포함되어 있지 않습니다.

## 다운로드

<a href="https://github.com/nonDeveloper0/AIM-releases/releases/latest">
  <img src="https://img.shields.io/badge/Windows-%EC%84%A4%EC%B9%98%20%ED%8C%8C%EC%9D%BC-095FBA?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 설치 파일">
</a>

최신 릴리스에서 `aim-<버전>-setup.exe`를 내려받으세요. 한 번 설치하면 이후 버전은 **앱 안에서 업데이트**됩니다. 설치 파일과 업데이트 정보(`latest.json`)는 서명되어 있고, 앱이 서명과 SHA-256을 확인한 뒤에만 설치합니다.

## v0.1.5 새 기능

- **앱 안 업데이트 알림:** 새 버전이 나오면 화면 위쪽 한 줄 막대로 알리고, 누르면 앱 안에서 내려받아 설치합니다.
- **교차로 노면:** 교차 영역 지표면, 갈래 코리더 잘라 잇기, 병합 설계면.
- **종단·횡단 도면:** 도곽·표제란(A1·A3), 종단면도·횡단면도 일괄 작성, PDF·DXF 내보내기.
- **토적표·유토곡선, 물량 일람표:** 평균단면법 토적표와 구조물 물량을 표로 정리하고 CSV로 내보냅니다.
- **도움말 창:** 앱 안 별도 창에서 목차와 검색으로 찾아봅니다.

## 주요 기능

| 선형·지형                         | 모델링                            | 성과물·연결                            |
| --------------------------------- | --------------------------------- | -------------------------------------- |
| IP법 평면선형, VIP 종단           | 코리더(횡단 구성·편경사)          | 종단·횡단 도면(PDF·DXF)                |
| 지표면(DXF·LandXML·VWorld TIN)    | 교차로(갈래 연동·교차 영역 노면)  | 토적표·유토곡선, 물량 일람표           |
| 측점·단면 보기                    | 패밀리 편집기와 배치              | IFC·Revit 교환, 표준 수량 문서         |

## 시작하기

1. [최신 릴리스](https://github.com/nonDeveloper0/AIM-releases/releases/latest)에서 설치 파일을 내려받아 실행합니다(현재 사용자 설치, 관리자 권한 불필요).
2. "Windows의 PC 보호" 창이 나타나면 **추가 정보 → 실행**을 누릅니다. 아직 코드 서명이 없어 표시되는 안내입니다.
3. 처음 실행하면 Google 계정으로 로그인합니다. 현재는 **초대 베타**라 초대받은 계정만 쓸 수 있습니다.

## AI와 함께 쓰기

AIM의 기능은 MCP 도구와 HTTP API로도 열려 있어, Claude·Codex 같은 AI 앱이 선형·지표면·코리더·수량을 조회하고 편집할 수 있습니다. AI가 바꾼 내용도 화면에서 고친 것과 같은 변경 기록·되돌리기를 거칩니다.

## 베타 안내

> [!WARNING]
> AIM은 **베타 버전**이며 있는 그대로 제공됩니다. 기능과 파일 형식은 바뀔 수 있습니다. 설계 성과물은 반드시 검토한 뒤 사용하고, 중요한 프로젝트 파일은 따로 백업해 두세요.

## 문의

앱의 **문제 보고** 메뉴나 [GitHub Issues](https://github.com/nonDeveloper0/AIM-releases/issues)에 남겨 주세요. 공개 게시물에 프로젝트 자료, 개인정보, 초대 코드를 올리지 마세요.

<div align="center">
<sub>© Via Apex</sub>
</div>
