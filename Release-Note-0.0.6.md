## 1) 단일회사 전체 재무제표 추가
상장법인(금융업 제외) 정기보고서 모든 계정과목을 제공합니다. 200개가 넘는 재무항목을 상세하게 살펴볼 수 있으며 XBRL태그를 함께 제공합니다.

```python
dart.finstate_all('005930', 2018)
```
<img src="https://i.imgur.com/NCdXWvx.png">


## 2) 재무제표 다중회사 주요계정 추가
여러 회사를 한번에 조회하여 비교할 수 있습니다

```python
# 상장기업 재무정보 목록, 다중회사 주요계정 추가
dart.finstate('00126380,00164779,00164742', 2018)
dart.finstate('005930, 000660, 005380', 2018)
dart.finstate('삼성전자, SK하이닉스, 현대자동차', 2018)
```

<img src="https://i.imgur.com/RfLKhZL.png">

## 3) dart.sub_docs() - 유사제목 매칭 소트 파라미터(match)
제목과 가장 잘 매치(match 문자열)되는 순으로 소트하여 결과를 반환합니다.  
보고서에 따라 제목에 띄어쓰기를 동일하게 하지 않은 경우에 특정 보고서 제목으로 문서를 얻는데 유용합니다.

```python
dart.sub_docs('20190401004781')
```

```
[('사 업 보 고 서',
  'http://dart.fss.or.kr/report/viewer.do?rcpNo=20190401004781&dcmNo=6616741&eleId=1&offset=793&length=4059&dtd=dart3.xsd'),
 ('【 대표이사 등의 확인 】',
  'http://dart.fss.or.kr/report/viewer.do?rcpNo=20190401004781&dcmNo=6616741&eleId=2&offset=12878&length=418&dtd=dart3.xsd'),
 ('I. 회사의 개요',
  'http://dart.fss.or.kr/report/viewer.do?rcpNo=20190401004781&dcmNo=6616741&eleId=3&offset=13300&length=314299&dtd=dart3.xsd'),
 ('1. 회사의 개요',
  'http://dart.fss.or.kr/report/viewer.do?rcpNo=20190401004781&dcmNo=6616741&eleId=4&offset=13390&length=212568&dtd=dart3.xsd'),
 ('2. 회사의 연혁',
  'http://dart.fss.or.kr/report/viewer.do?rcpNo=20190401004781&dcmNo=6616741&eleId=5&offset=225962&length=17460&dtd=dart3.xsd'),
 ('3. 자본금 변동사항',
  'http://dart.fss.or.kr/report/viewer.do?rcpNo=20190401004781&dcmNo=6616741&eleId=6&offset=243426&length=3817&dtd=dart3.xsd'),
 ('4. 주식의 총수 등',
  'http://dart.fss.or.kr/report/viewer.do?rcpNo=20190401004781&dcmNo=6616741&eleId=7&offset=247247&length=63793&dtd=dart3.xsd'),
 ('5. 의결권 현황',
  'http://dart.fss.or.kr/report/viewer.do?rcpNo=20190401004781&dcmNo=6616741&eleId=8&offset=311044&length=7390&dtd=dart3.xsd'),
... 생략 ...
```

```python
dart.sub_docs('20190401004781', match='사업의 내용')
```

```
[('II. 사업의 내용',
  'http://dart.fss.or.kr/report/viewer.do?rcpNo=20190401004781&dcmNo=6616741&eleId=10&offset=327603&length=276012&dtd=dart3.xsd'),
 ('사 업 보 고 서',
  'http://dart.fss.or.kr/report/viewer.do?rcpNo=20190401004781&dcmNo=6616741&eleId=1&offset=793&length=4059&dtd=dart3.xsd'),
 ('X. 이해관계자와의 거래내용',
  'http://dart.fss.or.kr/report/viewer.do?rcpNo=20190401004781&dcmNo=6616741&eleId=29&offset=3742033&length=59316&dtd=dart3.xsd'),
 ('I. 회사의 개요',
  'http://dart.fss.or.kr/report/viewer.do?rcpNo=20190401004781&dcmNo=6616741&eleId=3&offset=13300&length=314299&dtd=dart3.xsd'),
 ('1. 회사의 개요',
  'http://dart.fss.or.kr/report/viewer.do?rcpNo=20190401004781&dcmNo=6616741&eleId=4&offset=13390&length=212568&dtd=dart3.xsd'),
 ('2. 회사의 연혁',
  'http://dart.fss.or.kr/report/viewer.do?rcpNo=20190401004781&dcmNo=6616741&eleId=5&offset=225962&length=17460&dtd=dart3.xsd'),
 ('【 대표이사 등의 확인 】',
  'http://dart.fss.or.kr/report/viewer.do?rcpNo=20190401004781&dcmNo=6616741&eleId=2&offset=12878&length=418&dtd=dart3.xsd'),
 ('V. 감사인의 감사의견 등',
  'http://dart.fss.or.kr/report/viewer.do?rcpNo=20190401004781&dcmNo=6616741&eleId=19&offset=2174350&length=15062&dtd=dart3.xsd'),
... 생략 ...
```
'II. 사업의 내용'이 가장 처음에 나오는 것을 확인할 수 있습니다. 

## 4) XBRL 관련 API 추가
XBRL원문(ZIP)파일을 저장하는 기능이 추가 되었습니다.XBRL 표준계정과목체계(계정과목) 조회하는 API가 추가되었습니다.

```python
# 삼성전자 2018 사업보고서 XBRL문서를 파일명(save_as)으로 저장
dart.finstate_xml('20190401004781', save_as='삼성전자_2018_사업보고서_XBRL.zip')

# XBRL 표준계정과목체계(계정과목) 조회
dart.xbrl_taxonomy('BS1')
```

