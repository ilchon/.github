# 일촌에 기여하기 · Contributing to ilchon

앱 사용 중 발견한 문제는 [앱 저장소](https://github.com/ilchon/ilchon/issues)에, Rust와 WebAssembly 모듈의 동작에 관한 문제는 [통신 모듈 저장소](https://github.com/ilchon/ilchon-mdk-wasm/issues)에 제보해 주세요. 한국어와 영어를 모두 사용할 수 있습니다.

1. 먼저 해당 저장소의 기여 안내와 기존 이슈를 확인해 주세요. 외부 프로젝트의 포크라면 원본 프로젝트의 기여 안내도 확인해 주세요.
2. 문제를 재현하는 가장 짧은 순서, 기대한 결과, 실제 결과를 적어 주세요. 앱 버전과 브라우저를 함께 적으면 도움이 됩니다.
3. 변경은 한 가지 문제에 집중해 주세요. 오류를 고칠 때는 수정 전 실패하고 수정 후 통과하는 시험을 함께 올려 주세요.
4. 실행한 명령과 결과를 적어 주세요. 실패하거나 건너뛴 시험, 개별 재실행 결과는 구분해 주세요. 두 저장소를 함께 바꾼 경우 관련 PR과 함께 시험한 두 커밋을 연결해 주세요.

시험에는 임시 계정과 가상의 데이터를 사용해 주세요. 복구 단어, PIN, 개인 키, 실명과 거래 기록은 공개하지 마세요. 보안 문제는 해당 저장소의 비공개 제보 절차를 따라 주세요.

## In English

Choose the repository that owns the behavior and check its contribution
guide and existing issues. For a fork, check the upstream project first.
Reports in Korean or English are welcome.

Describe how to reproduce the problem, what you expected and what happened.
Keep each change focused and include a regression test for a fix. List the
commands you ran, failures, skips and individual reruns. If a change spans
the app and the module, link the pull requests and name both tested commits.

Use disposable profiles and synthetic data. Keep recovery words, PINs,
private keys, real names and transaction history out of public reports.
Use the relevant repository's private reporting process for security concerns.
