2026-12-08 릴리스

```bash
pip install opendartreader --upgrade

# CLI 사용자
uv tool install --upgrade opendartreader
```

## 주요 재무지표 조회 추가: `finindex()`
Open DART의 주요 재무지표 API(단일회사 `fnlttSinglIndx`, 다중회사 `fnlttCmpnyIndx`)를 지원합니다. 수익성·안정성·성장성·활동성 지표(ROE, 부채비율, 매출액증가율, 총자산회전율 등)를 조회할 수 있습니다. 2023 사업연도 이후 데이터를 제공합니다. ([#59](https://github.com/FinanceData/OpenDartReader/pull/59))

```python
# cl_code: 'M21'=수익성(기본값), 'M22'=안정성, 'M23'=성장성, 'M24'=활동성
dart.finindex('삼성전자', 2024)
dart.finindex('삼성전자', 2024, reprt_code='11011', cl_code='M22')

# 여러 기업
dart.finindex('삼성전자, SK하이닉스', 2024, cl_code='M23')
```

```bash
dart finindex "삼성전자" 2024 -c M22 --pretty
```

값(`idx_val`)은 API 응답 그대로(문자열) 반환합니다. 값이 없는 지표도 행이 남고 `idx_val`이 비어 있습니다.

## `finstate_all()` 연결재무제표가 없으면 별도재무제표 자동 조회 ⚠️ 동작 변경
`fs_div='CFS'`(기본값)로 조회했는데 연결재무제표가 없으면, 안내 문구를 출력하고 별도재무제표(`fs_div='OFS'`)를 조회합니다. 결과에 추가된 `fs_div` 컬럼으로 실제 구분을 확인할 수 있습니다. ([#50](https://github.com/FinanceData/OpenDartReader/issues/50))

```python
df = dart.finstate_all('036620', 2022)   # 연결이 없어 별도재무제표 반환
df['fs_div'].unique()                    # ['OFS']

# 연결재무제표만 원하면 (없으면 빈 DataFrame)
dart.finstate_all('036620', 2022, fallback=False)
```

이전에는 연결재무제표가 없으면 빈 DataFrame을 반환했습니다.

## 같은 이름의 회사는 상장사를 우선 선택 ⚠️ 동작 변경
회사 이름으로 조회할 때 이름이 같은 회사가 여럿이면, 상장사(종목코드가 있는 회사)를 먼저, 그다음 최근에 정보가 수정된 회사를 선택합니다. 이전에는 목록의 첫 번째 회사를 골라, 예를 들어 '파인텍'이 비상장 동명 회사로 조회되어 `report()`가 빈 결과를 반환했습니다. 회사 이름을 받는 모든 메서드(`list`, `report`, `finstate`, `finstate_all`, `finindex` 등)에 적용됩니다. ([#53](https://github.com/FinanceData/OpenDartReader/issues/53))

정확한 회사를 지정하려면 종목코드나 고유번호를 사용하세요.

```python
dart.report('파인텍', '배당', 2023)    # 상장사 파인텍(131760)
dart.report('131760', '배당', 2023)    # 종목코드로 지정
```

## 하위 문서가 하나뿐인 공시에서 `sub_docs()`·`attach_files()` 수정
목차가 없는 공시(하위 문서가 하나뿐인 공시)에서 `sub_docs()`가 문서를 찾지 못하고 오류가 나던 문제, `attach_files()`가 첨부파일 목록을 가져오지 못하던 문제를 수정했습니다. ([#61](https://github.com/FinanceData/OpenDartReader/pull/61), [#57](https://github.com/FinanceData/OpenDartReader/issues/57), [#55](https://github.com/FinanceData/OpenDartReader/issues/55))

```python
dart.sub_docs('20220215800605')
dart.attach_files('20240102800001')
```

## `.env` 파일 검색 개선
API 키를 담은 `.env` 파일을 다음 순서로 찾습니다. 이미 설정된 환경변수는 덮어쓰지 않습니다.

1. 현재 작업 폴더(와 그 상위 폴더)의 `.env`
2. 홈 폴더의 `~/.env`

이전에는 라이브러리가 설치된 위치를 기준으로 찾아서, `uv tool install`로 설치한 CLI 등에서는 작업 폴더의 `.env`를 읽지 못했습니다.

## 문서
- README(한국어·영어)에 연결(CFS)·별도(OFS) 재무제표 조회 예제 추가 ([#60](https://github.com/FinanceData/OpenDartReader/pull/60))
- README(한국어·영어)에 `finindex()` 예제 추가

## 기여해 주신 분
- [deylley](https://github.com/deylley): `sub_docs()`·`attach_files()` 수정 (#61)
- [LSM0116](https://github.com/LSM0116): 연결·별도 재무제표 예제 (#60)
- [oradioactor](https://github.com/oradioactor): `finindex()` 제안과 초기 구현 (#59)
