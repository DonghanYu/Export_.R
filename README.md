# Export_.R

OHDSI 비교효과연구 패키지(스켈레톤 기반 연구 패키지)의 `R/Export.R`에서 분석 중 종종 생기는 아래 오류를 막도록 보완한 파일입니다.

```
stats density.default: need at least 2 points to select a bandwidth automatically
```

## 원인

`exportDiagnostics()`가 선호점수(preference score) 분포를 그리려고 `density()`를 부르는데, 한쪽 집단(target 또는 comparator)의 표본이 2개 미만이면 `density()`가 대역폭을 정하지 못하고 멈춥니다.

## 수정 내용

- `safeDensity()`를 추가해, 표본이 2개 미만이면 오류 대신 경고를 남기고 **같은 격자(0~1, 100개 점)에 NA 밀도**를 돌려줍니다.
- 격자를 유지하므로 다른 집단의 밀도와 행 수가 맞고, 결과 파일 `preference_score_dist.csv`의 `preference_score` 열이 NA로 채워지지 않습니다.
- NA 값은 밀도 계산 전에 제외합니다.

## 사용 방법

1. 연구 패키지의 `R/Export.R`을 이 저장소의 `Export_.R` 내용으로 바꿉니다(파일명은 `Export.R` 유지).
2. 패키지를 다시 빌드·설치한 뒤 분석을 재실행합니다.

표본이 적은 비교쌍은 결과 파일에 밀도가 NA로 남으니, 결과 해석 시 해당 비교쌍을 따로 확인하세요.
