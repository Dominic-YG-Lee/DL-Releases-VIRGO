# VIRGO

[English](#english) · [한국어](#한국어)

Website: https://dl-vale-virgo.pages.dev/virgo

---

## English

A personal quant trading workspace. Describe an investment idea, turn it into a
strategy with AI, check it, and run it — with every account under your control.

### Building
- Each strategy lives in its own room: code, symbols and trading frequency,
  reference documents, charts and inspection results.
- Strategies can be written by talking with VALE (connected as VIRGO's assistant),
  edited directly, or imported from GitHub.
- Cards: code, candle charts, moving averages, comparison tables, equity curves,
  drawdown, monthly returns and documents are shown as cards. Move and resize them
  by hand, or ask VALE to open, enlarge or arrange them.

### Checking
- Inspection covers execution, trading signals, costs, performance and overlap
  between strategies. Technical failures block approval; risk warnings are shown
  separately for review.
- Stress tests with higher costs and real market shocks (e.g. 2008, 2020).
- Backtests and live trading use the same rules.

### Allocating
- An allocator holds the rules for running several strategies together: how much
  each gets under which conditions, avoiding strategies that move alike.
- Unallocated money (free funds) is also decided by the allocator — kept as cash or
  invested (e.g. short-term bonds).

### Running
- Accounts: Alpaca live and paper accounts, and an in-app practice account.
  Stocks and crypto.
- Each account has a mode:
  - Automatic: only approved strategies and the allocator place orders. Automated
    trading stays off until the user turns it on.
  - Manual: trade directly, like a brokerage app. Orders VALE prepares need one
    approval.
- Emergency tab per account: freeze, sell everything, emergency stop-loss.
- One ledger per account records every change in cash and holdings.
- Reports: returns, max drawdown, volatility, Sharpe ratio, benchmark, monthly
  results. Export to Excel and PDF.

### Data
- Runs locally. Broker keys are stored in the system keychain.

### How to install

**Download just one file: `VIRGO-<version>-mac-arm64.dmg`.**

1. Get that `.dmg` from the [latest release](https://github.com/Dominic-YG-Lee/DL-Releases-VIRGO/releases/latest)
2. Open it and drag **VIRGO** into **Applications**

That's all. The other files in a release are **used by the app's own updater**,
not by you. "Source code" is added automatically by GitHub, and this repository
contains nothing but installers — **the source code is not public.**

---

## 한국어

개인 퀀트 트레이딩 작업 공간. 투자 아이디어를 말로 설명하면 AI와 함께 전략으로
만들고, 검사하고, 운용한다. 모든 계좌는 사용자가 쥐고 있다.

### 만들기
- 전략마다 방이 하나씩 있다. 코드, 종목과 매매 주기, 참고 문서, 차트, 검사 결과가
  그 방에 모인다.
- 전략은 VALE(VIRGO의 비서로 연결된다)와 대화하며 쓰거나, 직접 고치거나, GitHub에서
  가져온다.
- 카드: 코드, 캔들 차트, 이동평균, 비교표, 자산 곡선, 낙폭, 월별 수익, 문서를 카드로
  띄운다. 손으로 옮기고 크기를 바꾸거나, VALE에게 열고 키우고 배치하라고 맡긴다.

### 검사하기
- 검사는 실행, 매매 신호, 비용, 성과, 전략끼리 겹침을 본다. 기술적 실패는 승인을
  막고, 위험 경고는 따로 보여 주어 사람이 판단한다.
- 비용을 올리고 실제 시장 충격(예: 2008, 2020)을 넣어 보는 스트레스 테스트.
- 백테스트와 실전 매매가 같은 규칙을 쓴다.

### 배분하기
- 조율자(allocator)가 여러 전략을 함께 돌리는 규칙을 쥔다. 어떤 조건에서 어느 전략에
  얼마를 줄지 정하고, 비슷하게 움직이는 전략은 피한다.
- 배분되지 않은 돈(여유 자금)도 조율자가 정한다 — 현금으로 두거나 투자한다(예: 단기 채권).

### 운용하기
- 계좌: 알파카 실전·모의 계좌와 앱 안 연습 계좌. 주식과 코인.
- 계좌마다 모드가 있다:
  - 자동: 승인된 전략과 조율자만 주문을 낸다. 자동매매는 사용자가 켜기 전까지 꺼져 있다.
  - 수동: 증권사 앱처럼 직접 매매한다. VALE가 준비한 주문은 승인 한 번이 필요하다.
- 계좌마다 비상 탭: 동결, 전체 매도, 비상 손절.
- 계좌마다 장부 하나가 현금과 보유 종목의 모든 변화를 적는다.
- 보고서: 수익률, 최대 낙폭, 변동성, 샤프 비율, 벤치마크, 월별 결과. 엑셀과 PDF로 내보낸다.

### 데이터
- 내 컴퓨터에서 돌아간다. 증권사 키는 시스템 키체인에 저장된다.

### 받는 법

**`VIRGO-<판>-mac-arm64.dmg` 하나만 받으면 된다.**

1. [최신 릴리스](https://github.com/Dominic-YG-Lee/DL-Releases-VIRGO/releases/latest)에서 그 `.dmg`를 받는다
2. 열고 **VIRGO**을 **응용 프로그램** 폴더로 끌어 넣는다

끝이다. 릴리스에 있는 **나머지 파일은 앱이 혼자 업데이트할 때 쓰는 것**이라
사람이 받을 것이 아니다. 「Source code」도 깃허브가 자동으로 붙이는 것이고,
이 저장소에는 설치 파일 말고 아무것도 없다 — **소스 코드는 공개하지 않는다.**
