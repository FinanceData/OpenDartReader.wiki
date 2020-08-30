## 1) 단일회사 전체 재무제표 추가
fs_div (문자열): 재무제표가 재무제표인지 ('CFS'=연결제무제표, 'OFS'=별도(개별)제무제표) 구분자 접근 FIX

```python
# fs_div: 'CFS'(기본: 연결재무제표), 
dart.finstate_all(corp, bsns_year, reprt_code='11011', fs_div='CFS')
```