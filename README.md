# 전유나 · 데이터 분석

결과가 나오면 빠진 게 없는지 한 번 더 확인하는 편이다. 분석할 때는 이 결과를 쓸 사람이 무엇을 궁금해할지 먼저 생각한다.

팀원의 방식이 더 좋으면 왜 그런지 살펴보고 배운다. 지난 프로젝트에서 아쉬웠던 점은 다음 프로젝트에서 하나씩 고치고 있다. 모델을 하나만 써 본 게 아쉬워서, 지금 하는 최종 프로젝트에서는 여러 모델을 비교하고 있다.

AIFFEL 데이터 인텔리전스 과정

## 대표 프로젝트

모두 4인 팀 프로젝트이며, 내가 맡은 부분을 따로 적었다. 그래프와 결과는 팀의 최종 분석이다.

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/reward.png" width="100%" alt="등록 고객과 미등록 고객의 완료 1건당 순이익 비교">
<h3>순이익 12.03달러 vs 1.98달러</h3>
<b><a href="https://github.com/msjeonc-stack/reward-program-profit-leak">리워드 수익 누수</a></b> · 2026.09<br>
<b>질문</b> 순이익은 어디서 새는가?<br>
<b>내가 한 일</b> 고객군 가설 검증, 무임승차 정의 수정, 발표
</td>
<td width="50%" valign="top">
<img src="assets/palace.png" width="100%" alt="정보를 더할 때마다 줄어드는 배치 비용">
<h3>가정한 배치 비용 −42.8%</h3>
<b><a href="https://github.com/msjeonc-stack/palace-visitor-forecast-staffing">궁·능 관람객 예측</a></b> · 2026.10<br>
<b>질문</b> 근무 인원을 몇 명으로 정할 것인가?<br>
<b>내가 한 일</b> 예측 모델링
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/bigcontest.png" width="100%" alt="지역별 재해일 소비 변화율과 90% 구간">
<h3>최우선 지원 대상 14건</h3>
<b><a href="https://github.com/msjeonc-stack/bigcontest2026-climate-risk-district">기후위기 취약상권</a></b> · 2026.10 빅콘테스트<br>
<b>질문</b> 폭염과 호우 피해를 어디부터 지원할 것인가?<br>
<b>내가 한 일</b> 소비 손실 모델링(LightGBM), 팀원 모형과 비교
</td>
<td width="50%" valign="top">
<img src="assets/cx.png" width="100%" alt="학습 통화와 시험 통화의 시스템 업무 문의 비중">
<h3>일치율 84.8%를 다시 의심</h3>
<b><a href="https://github.com/msjeonc-stack/cx-analysis-pipeline">콜센터 통화 분류</a></b> · 2026.11<br>
<b>질문</b> 분류 모델을 처음 보는 데이터에도 쓸 수 있는가?<br>
<b>내가 한 일</b> BERTopic, 분류 결과 확인, 보고서 최종본, 추가 연구
</td>
</tr>
</table>

## 프로젝트를 거치며 배운 점

1. **리워드**: 무임승차의 정의를 바꾸자 기존 결론 하나가 근거를 잃었다. 정의부터 확인하는 습관이 생겼다.
2. **궁·능**: 예측을 인원 결정까지 연결했다. 모델을 하나만 써서 비교하지 못한 점이 아쉬웠다.
3. **빅콘테스트**: 팀원의 모형이 목적에 더 맞아 그쪽을 채택했다. 비교하면서 모델을 고르기 전에 데이터를 더 파악해야 한다는 것을 배웠다.
4. **콜센터**: 점수보다 데이터와 목적이 맞는지가 먼저라는 것을 배웠다.
5. **최종 프로젝트(진행 중)**: 탐색적 분석을 충분히 한 뒤 여러 모델을 비교하고 있다.

## 사용한 기술

| 구분 | 기술 |
|---|---|
| 분석·검정 | Python, pandas, SciPy, statsmodels(리워드) |
| 예측·모델링 | Chronos-2(궁·능), LightGBM(빅콘테스트) |
| 텍스트 분석 | BERTopic(콜센터) |

분석과 문서 정리에 AI 도구를 활용했고, 정의와 수치, 해석은 직접 검토했다.
