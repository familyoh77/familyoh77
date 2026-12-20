# 귀인두관기능부전 Eustachian Tube Dysfunction, ETD

## <mark style="color:green;">일반 사항</mark>

* functional valve 장애로 인하여 귀인두관(이관, Eustachian tube)의 적절한 개폐가 이루어지지 않아, 중이 내 압력 조절 이상과 관련된 증상·징후가 나타나는 증후군
* 다른 이름 : 이관기능부전, 유스타키오관 기능장애
* 급성(＜3개월)과 만성(≥3개월)으로 구분
* 편측 또는 양측 발생
* 귀인두관의 기능 : 중이 내 환기·압력 조절(중이와 주변 기압 균형), 중이 분비물 배출, 비인두 내용물의 중이 역류 차단
* 귀인두관의 정상 움직임 : 휴식 시 닫혀 있다가 하품·저작·삼킴 동작 시 개방

### <mark style="color:orange;">분류</mark>

1. 폐쇄성 ETD(obstructive ETD, dilatory ETD) : 이관이 충분히 열리지 않아 중이 환기가 저하되는 형태
   * 유병률 : 미국 성인의 약 4.6%(tympanometry상 중이 음압 기준 추정치) <mark style="color:$info;">\[JAMA Otolaryngol Head Neck Surg 2019]</mark>
   * 지속적 폐쇄는 삼출성 중이염·진주종 등 심각한 합병증을 유발할 수 있음
2. 기압 유발형 ETD(baro-challenge-induced ETD) : 평소에는 정상이지만 비행·잠수 등 급격한 기압 변화 시에는 증상이 발생
3. 개방성 ETD(patulous ETD, PET) : 이관이 비정상적으로 지속적 또는 간헐적으로 열려 있는 형태
   * 중이의 구조적 합병증은 드물지만, 심한 autophony로 인한 일상생활 장애와 반복적 sniffing habit에 따른 이차적 고막 후퇴가 문제가 될 수 있음

### <mark style="color:$danger;">🚩 Red Flags!</mark>

<mark style="color:$danger;">**즉각 조치**</mark>

* 갑작스러운 청력 저하에 급성 지속성 현훈·자발 안진·현저한 보행 장애 또는 급성 신경학적 이상 동반 `AICA 경색` `급성 미로 질환`
* 귀 통증·발열과 함께 귀 뒤 부종·발적, 귓바퀴 돌출, 안면마비, 심한 두통·경부 경직·의식 변화 `급성 유양돌기염` `두개내 합병증`
* 복시에 심한 두통·동공 확대 동반, 의식 변화 또는 다른 급성 신경학적 이상 `급성 신경계 병변`
* 비행·잠수 후 발생한 청력 저하, 이명, 지속적 현훈 또는 신경학적 증상 `내이 압력손상` `외림프 누공` `감압병`

<mark style="color:$warning;">**당일\~수일 내 평가**</mark>

* **(당일)** 외이·중이 질환으로 설명되지 않는 갑작스러운 청력 저하(편측 또는 양측) `돌발성 감각신경성 난청`
* **(당일)** 새로 생긴 복시 등 뇌신경 증상 `비인두암` `두개저 병변`
* 성인에서 상기도 감염으로 설명되지 않는 편측 삼출성 중이염 `비인두암`
* 편측 귀 충만감에 경부 림프절 종대, 혈성 비루·비출혈 또는 편측 코막힘 동반 `비인두암`
* 고막 후상방 retraction pocket의 진행, 상고실 골미란, 진주빛 상피 덩어리 또는 악취 나는 이루 `진주종`
* 박동성 이명(특히 편측) `혈관성 병변` `부신경절종`
* 비행·잠수 후 심한 이통과 고막 내 출혈 또는 고막 천공 `중이 압력손상`

<mark style="color:$info;">**조기 평가 및 추적**</mark>

* 3개월 이상 지속되는 증상 또는 보존적 치료 후 호전 없음
* 반복되는 급성 중이염
* 3개월 이상 지속되는 삼출성 중이염
* 체위 의존성 autophony가 지속되어 일상생활에 지장 `개방성 ETD`
* 비행·잠수 때마다 반복되는 이통·충만감 `기압 유발형 ETD`

***

```mermaid
flowchart TD
    Start["귀 먹먹함·충만감"] --> RF["Red Flags의 즉각 조치 <br/>항목에 해당?"]
    RF -- "예" --> Urgent["즉시 평가·이비인후과 <br/>또는 응급 의뢰"]
    RF -- "아니요" --> Early["Red Flags의 당일~수일 내 <br/>평가 항목에 해당?"]
    Early -- "아니요" --> Exam["이경·청력검사·<br/>tympanometry"]
    Early -- "예" --> Refer["해당 시한 내 <br/>원인 평가·의뢰"]
    Exam --> Oth["귀지·외이도염·급성 중이염 <br/>등 다른 원인?"]
    Oth -- "예" --> OthT["원인 질환 치료"]
    Oth -- "아니요" --> Pos["자기 목소리나 호흡음 울림 <br/>등 개방성 ETD 의심 소견?"]
    Pos -- "예" --> PETs["<u>개방성 ETD</u> 평가: <br/>호흡 동기화 고막 운동 등"]
    PETs --> Confirm["개방성 ETD 소견 <br/>확인?"]
    Confirm -- "예" --> P1["원인 교정·수분 섭취·<br/>sniffing 자제·<br/>울혈 제거제 회피"]
    Confirm -- "아니요" --> Rev["감별 재검토·증상 시 재검사;<br/>지속되거나 일상생활에 <br/>지장이 크면<br/>이비인후과 의뢰(원인 확인)"]
    Pos -- "아니요" --> Bar["기압 변화 때만 증상?"]
    Bar -- "예" --> B1["<u>기압 유발형 ETD</u>: <br/>압력 평형 교육·반복 시 의뢰"]
    Bar -- "아니요" --> Obj["고막 후퇴·중이 음압 <br/>또는 삼출 소견?"]
    Obj -- "예" --> S1["<u>폐쇄성 ETD</u> 평가·원인 치료·<br/>가능한 경우 자가 통기"]
    Obj -- "아니요" --> Rev
    S1 --> R1["3개월 이상 지속 또는 <br/>불편·청력 저하 지속?"]
    R1 -- "예" --> ENT["이비인후과 의뢰·<br/>환기관 또는 BET 평가"]
    R1 -- "아니요" --> FU["경과 관찰·재평가"]
    classDef start fill:#eeeeee,stroke:#888888,stroke-width:2px
    classDef decision fill:#fff9c4,stroke:#ffe082
    classDef emergency fill:#f8d7da,stroke:#dc3545
    classDef caution fill:#fdebd0,stroke:#e67e22
    classDef lab fill:#e8f8e8,stroke:#4caf50
    classDef care fill:#e3f2ff,stroke:#2196f3
    class Start start
    class RF,Early,Oth,Pos,Confirm,Bar,Obj,R1 decision
    class Urgent emergency
    class Refer,ENT caution
    class Exam lab
    class OthT,P1 care
    classDef plain fill:#ECECFF,stroke:#9370DB
    class FU,Rev plain
    classDef diagnosis fill:#fde8f0,stroke:#e91e8c
    class B1,S1,PETs diagnosis
```

<p align="center"><strong>진단 및 치료 알고리듬</strong></p>

<p align="center"><em><mark style="color:$info;">저자 재구성 (참고 문헌 : Clin Otolaryngol 2015; Otolaryngol Head Neck Surg 2019;</mark></em><br><em><mark style="color:$info;">CMAJ 2025; J Laryngol Otol 2024)</mark></em></p>

***

## ■ **기압 유발형 귀인두관기능부전 (Baro-challenge-induced ETD)**

* 평소에는 이관 기능이 정상이나, 비행·잠수·급격한 고도 변화 시에만 증상이 나타나는 ETD
* 증상 : 이착륙·수중 입수 시 귀 통증·충만감·일시적 청력 저하; 회복 후 정상
* 고막 출혈·삼출액·고막 파열(barotrauma) 동반 시 의뢰; 청력 저하·현훈·이명이 동반되면 내이 압력손상을 의심하여 즉시 평가

## <mark style="color:$warning;">Management</mark>

* 상기도 감염·활동성 알레르기 시 비행·잠수 가급적 회피
* 비행 예방 : 이착륙, 특히 착륙 하강 중 삼킴·하품·저작과 부드러운 압력 평형 반복이 기본
  * pseudoephedrine : 항공 여행 시 귀 통증 병력이 있는 성인에서 이륙 30분 전 경구제 120 ㎎이 항공 중이 압력손상을 줄였다는 보고가 있으나 <mark style="color:$info;">\[Am J Emerg Med 1998]</mark>, 허가된 통상 1회 용량은 30\~60 ㎎임
  * 국소 분무제(oxymetazoline)는 비충혈 완화에 단기 사용할 수 있으나, 같은 연구에서 압력손상 예방 효과는 위약과 차이가 없었음
* 잠수 : 하강 전·하강 중 자주 압력 평형
  * 이통 시 하강을 멈추고 약간 상승하여 평형 재시도, 실패하면 잠수를 중단하고 천천히 상승
  * 상승 중에는 Valsalva를 하지 않음
* 잠수 전 코 울혈 제거제는 잠수 중 효과가 소실되면 상승 시 압력 평형 실패(reverse block) 위험이 있어 일상적으로 권하지 않음
* 반복적 barotrauma
  * 비행 : 환기관 또는 BET 의뢰 고려
  * 잠수 : 환기관 유치 중에는 물이 중이로 들어가 현훈·감염 위험이 있어 잠수를 권장하지 않으므로, 이비인후과·잠수의학 평가 후 치료와 잠수 복귀 여부 결정
* 잠수 후 내이 손상이 의심되면 추가 Valsalva와 강한 코풀기를 중단

***

## ■ **임신 중 이관 증상**

* 임신 중에는 폐쇄성 ETD(임신 후기 점막 부종 등)와 개방성 ETD가 모두 발생할 수 있음
* 임신 중 발생하는 이관 증상은 분만 후 대부분 자연 소실됨

## <mark style="color:$warning;">Management</mark>

* 약물 사용보다 보존적 요법 우선
  * 폐쇄성 ETD : 부드러운 Valsalva와 생리식염수 비강 세척; 증상 지속 시 의뢰
  * 개방성 ETD : 증상이 있을 때 잠시 눕거나 고개를 숙이면 완화될 수 있음. 수분 충분 섭취
* 비강 세척 : 임신 비염 등 코막힘을 줄여 이관 입구 부종 완화를 기대하는 방법으로, 임신 중에도 안전하게 사용 가능 (귀 증상에 대한 직접 효과 근거는 제한적)
  * 방법 : 고개를 앞으로 숙이고 입으로 숨쉬며, 등장성 식염수(시판 세척 키트 또는 생리식염수) 약 120\~240 ㎖를 세척병으로 한쪽 콧구멍에 주입하여 반대쪽으로 흘려 보냄
    * 1일 1\~2회
    * 세척이 부담스러우면 식염수 분무제로 대체 가능
  * 주의 : 수돗물을 그대로 쓰지 말고 멸균수·증류수 또는 끓여 식힌 물을 사용
    * 세척 중·직후에는 코를 세게 풀지 말고, 한 쪽씩 가볍게 풀 것 - 세게 풀면 세척액이 이관으로 밀려들어 갈 수 있음
    * 세척병은 사용 후 세척·건조
* 약물이 필요한 경우 비강 스테로이드는 비교적 안전하게 사용 가능
  * 알레르기비염 치료가 필요한 경우 budesonide <mark style="color:blue;">\[</mark>[<mark style="color:blue;">나리타점비액</mark>](https://health.kr/drug/A11A0840A0274)<mark style="color:blue;">]</mark> 등 임신 중 사용 자료가 있는 비강 스테로이드를 고려; ETD 자체의 치료 효과는 입증되지 않음

***

## ■ **폐쇄성 귀인두관기능부전 (Obstructive/Dilatory ETD)**

## <mark style="color:green;">원인</mark>

**확립된/직접적 원인**

* 염증 : 상기도 감염(아데노이드·비인두·부비동염), 알레르기비염, 담배 연기 등 자극, 임신 후기(호르몬성 점막 부종), primary ciliary dyskinesia, 육아종성 질환(GPA 등), 만성 호산구성 염증 질환
* 해부학적·기계적 : 아데노이드 비대, 비인두 종괴, cleft palate(구개범장근 부착 이상), 비위관·경비 삽관
* 두경부(특히 비인두) 방사선 치료 후
* 압력 조절 문제 : 잠수·항공 여행·급격한 고도 변화
* 신경근육 이상 : myasthenia gravis

**연관/위험인자** (역학적으로 ETD와 연관성이 보고되나, 단독으로 직접적 원인기전이 확립되지 않음)

* 후두인두역류, 위식도역류
* 비중격 만곡
* 비만
* 낮은 사회경제적 상태

## <mark style="color:green;">임상 양상</mark>

* 귀 충만감·압박감, 귀 통증, 청력 감소, 이명
* "귀가 막힘", 삼킴·하품 시 "펑/딱" 소리 발생
* 자기 목소리가 웅웅 울려 들릴 수 있음
  * autophony는 폐쇄성 ETD에서도 나타날 수 있음(외부 소리는 공기 전달 차단으로 작아지고, 자기 목소리는 골전도로 전달되어 상대적으로 크게 들림)
* 중증에서 어지럼, 불균형 동반 가능

#### <mark style="color:$primary;">합병증</mark>

* 개방 부전 지속 → 중이 내 음압 발생 → 장액성 삼출액 → 삼출성 중이염
* 만성 음압 → 고막 후퇴·retraction pocket 형성 → 진주종(cholesteatoma)
* 유착성 중이염, 이소골 미란에 따른 전음성 난청
* 재발성 급성 중이염, 만성 유양돌기염

## <mark style="color:green;">진단</mark>

* pneumatic otoscopy : 고막 후퇴, 삼출액, 고막 움직임 감소
* Valsalva maneuver : 코와 입을 막고 부드럽게 내쉬어 중이 압력 평형을 시도하는 방법
  * 이때 이경으로 고막이 바깥쪽으로 부풀어 오르는 것이 보이거나, 환자가 귀가 "뻥" 뚫리는 느낌을 받으면 중이 통기가 된 것으로, 이관이 열릴 수 있음을 시사함; 통기가 되지 않으면 폐쇄를 시사하지만 Valsalva maneuver 동작이 서툴러서일 수도 있음
  * 민감도·특이도가 충분하지 않아 통기 여부만으로 ETD를 확진하거나 배제하지 않음
* Toynbee maneuver : 코를 막은 채 침을 삼켜 중이·비인두 압력 변화를 유발하는 방법
  * 고막 내측 움직임 관찰에 보조적으로 사용하나 단독으로 ETD를 확진하기에는 충분하지 않음
* audiogram : 정상이거나 경도·중등도 전음성 난청
* Weber test : tuning fork(512 ㎐)를 이마 중앙에 대면 이환 귀 쪽에서 더 크게 들림(전음성 난청)
* Rinne test : 유양돌기에서 귀 앞보다 크게/오래 들림(BC＞AC, Rinne 음성; 전음성 난청 패턴)
  * tuning fork를 유양돌기에 대어 골전도(BC)로 소리를 듣게 하고, 소리가 더 이상 들리지 않게 되면 tuning fork를 즉시 귀 앞쪽으로 옮기고(AC) 환자가 소리를 다시 듣는지 확인
  * 기도-골도 차이(air-bone gap)가 일정 수준 이상이면 BC＞AC가 됨(전환 역치는 연구마다 약 13\~40 dB로 다양함). 경미한 전음성 난청에서는 Rinne 양성(AC＞BC)일 수 있음
* tympanometry : type B(외이도 용적 정상 시 삼출액, 증가 시 고막 천공·환기관 개통, 감소 시 귀지 전색 등 시사) 또는 type C(중이 음압, 대개 -100 daPa 이하)
  * tympanometry상 중이 음압은 폐쇄성 ETD를 지지하나, 정상 소견만으로 간헐적 ETD를 배제하지 못함 <mark style="color:$info;">\[PLoS One 2018]</mark>
* 이관기능 정밀검사(의뢰검사) : tubomanometry(TMM), sonotubometry, 9-step inflation-deflation test, pressure chamber test, Eustachian Tube Score(ETS)
* 영상 검사 : ETD 자체의 routine 진단에는 필요하지 않음
  * 지속적 편측 삼출성 중이염, 비인두 병변 의심, 진주종·측두골 병변 의심 등 다른 병리가 시사되는 경우에 한해 비인두 내시경 및 CT·MRI를 선택적으로 시행
* 원인 질환 감별을 위한 비인두 내시경, 알레르기 검사 등 고려

{% hint style="info" %}
폐쇄성 ETD는 증상만으로 확진하지 않음 - 귀 충만감·압력감 등의 증상에 고막 후퇴 또는 tympanometry상 중이 음압 등 객관적 소견을 더해 병력·이경·tympanometry·청력 검사를 종합하여 진단하며, Valsalva 통기 여부나 ETDQ-7 점수 하나만으로 진단하지 않음 <mark style="color:$info;">\[Otolaryngol Head Neck Surg 2019]</mark>
{% endhint %}

#### <mark style="color:$primary;">ETDQ-7 설문</mark>

* 지난 1개월간 7개 항목에 대해 없음(1점)\~극심함(7점)으로 설문
* 항목 : ① 귀 압박감, ② 귀 통증, ③ 귀가 막히거나 물속에 있는 느낌, ④ 감기 또는 부비동염이 있을 때 귀의 문제, ⑤ 귀에서 "딱딱" 또는 "펑" 소리, ⑥ 귀 울림, ⑦ 잘 들리지 않음
* 원 개발 연구에서 제시한 절단값은 총점 ≥14.5점(정수 합계로는 15점 이상) <mark style="color:$info;">\[Laryngoscope 2012]</mark>
* 증상 부담을 평가하는 보조 척도로, 객관적 이관기능 검사와의 일치도가 낮아(민감도 54%, 특이도 78%) <mark style="color:$info;">\[Otolaryngol Head Neck Surg 2018]</mark> 단독 진단 도구로 쓰지 않음
  * 개방성 ETD 평가에는 사용하지 않음

#### <mark style="color:$primary;">증상에 따른 감별</mark>

<table data-search="false"><thead><tr><th>핵심 증상·상황</th><th>가장 의심되는 질환</th><th>감별 포인트</th></tr></thead><tbody><tr><td>감기 후 귀 막힘, 하품 시 잠깐 뚫림</td><td><strong>폐쇄성 ETD</strong></td><td>tympanometry type B/C, 고막 후퇴</td></tr><tr><td>먹먹함 + 이경에서 귀지 또는 외이도 부종</td><td><strong>귀지 전색, 외이도염</strong></td><td>이경으로 바로 확인; 귀 먹먹함의 흔한 원인</td></tr><tr><td>내 목소리·숨소리가 울려 들림 (autophony), 누우면 호전</td><td><strong>개방성 ETD (PET)</strong></td><td>호흡 동기화 고막 움직임; long time-base tympanometry의 호흡 동기화 변화; sniffing 시 고막 내측 함몰 관찰</td></tr><tr><td>자신의 안구 움직이는 소리·발소리가 머리에서 울림; 큰 소리에 어지럼 유발</td><td><strong>상반고리관 결손 증후군 (SCDS)</strong></td><td>저주파 전음성 난청 유사; 등골근 반사 보존은 이경화증 등 중이 전음성 병변과의 감별에 도움(단독 확진 소견은 아님); VEMP·고해상도 측두골 CT로 확진</td></tr><tr><td>서서히 진행하는 전음성 난청, 고막 정상</td><td><strong>이경화증</strong></td><td>tympanometry type A(또는 As), 등골근 반사 소실</td></tr><tr><td>갑작스러운 편측 청력 저하 ("막힌 느낌"으로 표현하는 경우 흔함)</td><td><strong>돌발성 감각신경성 난청 (SSNHL)</strong></td><td>Weber 건측 편위, Rinne 양성(AC＞BC)이 전형적; 당일 이비인후과 의뢰(급성 지속성 현훈·신경학적 이상 등 동반 시 즉시 응급 의뢰)</td></tr><tr><td>편측 먹먹함 + 서서히 진행하는 감각신경성 난청·이명</td><td><strong>청신경초종</strong></td><td>비대칭 감각신경성 난청 시 MRI</td></tr><tr><td>회전성 어지럼 + 이명 + 변동성 난청, 반복</td><td><strong>메니에르병</strong></td><td>episodic vertigo, 저주파 난청 패턴</td></tr><tr><td>턱 통증, 입 벌릴 때 클릭음, 귀 검사 정상</td><td><strong>TMJ dysfunction</strong></td><td>저작근·TMJ 압통, 정상 이경 소견</td></tr><tr><td>비행기·잠수 후 심한 귀 통증·충만감</td><td><strong>기압 유발형 ETD / 압력손상</strong></td><td>고막 충혈·삼출, 평소에는 정상</td></tr><tr><td>리듬성 클릭성 이명</td><td><strong>구개 진전(palatal tremor/myoclonus), 중이 근간대경련</strong></td><td>구개·고막의 리듬성 움직임 확인; PET의 호흡 동기화 움직임 및 혈관성 박동성 이명과 감별</td></tr><tr><td>박동성 이명 ("심장 소리가 들림")</td><td><strong>혈관성 원인</strong> (부신경절종(glomus), 경막 동정맥루(dAVF), 특발성 두개내압 상승, S상 정맥동 게실·결손 등)</td><td>pulsatile tinnitus = red flag; 혈관성·두개저 병변을 포함한 원인 평가 필요 - 이비인후과/신경영상의학적 판단에 따라 CTA/MRA/CTV/MRV, 측두골 CT 등 적절한 영상검사 선택</td></tr><tr><td>성인 지속 편측 충만감 + OME (URI 무관)</td><td><strong>비인두 종양 (NPC 포함)</strong></td><td>비인두 내시경, 영상 검사 필요</td></tr><tr><td>귀는 정상인데 어지럼 + 불안 + 과호흡</td><td><strong>불안 장애 / 신체화 증폭</strong></td><td>정상 이경·청력 검사, 공황 증상 동반</td></tr><tr><td>저음 이명 + 충만감 + 경미한 어지럼 (초기)</td><td><strong>초기 메니에르 / 달팽이 수종</strong></td><td>연속 청력 검사로 추적</td></tr></tbody></table>

{% hint style="warning" %}
**ETD와 혼동하기 쉬운 질환**

* **TMJ dysfunction** : "귀 먹먹함 + 정상 이경 소견"의 흔한 원인 중 하나; 저작근 압통·하악 운동 시 통증·클릭음 확인
* **Superior canal dehiscence (SCDS)** : 자신의 안구 움직이는 소리·발소리·심장 소리가 머리 안에서 울림 (third window effect에 의한 autophony); 큰 소리에 의한 어지럼(Tullio 현상), 외이도 압력 변화에 의한 어지럼·안진(Hennebert 징후); 저주파 전음성 난청처럼 보이나 등골근 반사 보존은 이경화증 등 중이 전음성 병변과의 감별에 도움; VEMP·고해상도 측두골 CT 등을 종합하여 확진
* **Early Ménière** : 초기에는 ETD와 구별 어려움; 반복 episodic 경과 + 순음 청력 검사 추적으로 감별
* **불안/신체화** : 정상 검사에도 증상 지속 시 고려; 과호흡·공황 증상 동반 여부 확인
{% endhint %}

{% hint style="info" %}
**"귀가 막혔어요, 먹먹해요"**

* 내 목소리·숨소리가 머리 안에서 울리나요? → **개방성 ETD(PET)** 의심 (SCDS 등 감별 필요)
* 갑자기 청력이 뚝 떨어졌나요? → **돌발성 감각신경성 난청(SSNHL)** 먼저 배제 (당일 의뢰; 급성 지속성 현훈·신경학적 이상 등 동반 시 즉시 응급 의뢰) <mark style="color:$info;">\[NICE NG98; GRACE-3 2023]</mark>
* 회전성 어지럼이 같이 있나요? → **메니에르병 / 미로 질환** 고려
* 턱이 아프거나 입 벌릴 때 딱 소리 나나요? → **TMJ dysfunction** 가능성 고려
* 박동성 이명("심장 뛰는 소리")이 들리나요? → **혈관성 원인** (vascular evaluation 필요)
{% endhint %}

## <mark style="color:$warning;">Management</mark>

### <mark style="color:orange;">치료 방침</mark>

* 원인 치료 우선 : 확인된 치료 가능한 동반 질환(알레르기비염·부비동염 등) 치료
  * 역류질환은 해당 적응증에 따라 평가·치료
* 급성·일과성 ETD는 대부분 자연 호전되거나 보존적 치료로 호전되나, 만성 증상은 지속될 수 있음
* 수술은 보존 치료 실패 후 고려

#### <mark style="color:$primary;">치료 Step</mark>

**Step 1.** 대상 - 모든 폐쇄성 ETD

* 치료 : 원인 치료(알레르기비염·부비동염 동반 시 해당 치료) + 금기가 없고 시행 가능한 경우 부드러운 Valsalva/autoinflation 고려
  * 증상 지속 중 비행·잠수 회피

**Step 2.** 대상 - 알레르기비염·비부비동염 동반

* 치료 : 동반 질환 치료로서 비강 스테로이드 ± 2세대 항히스타민제(재채기·가려움·콧물 등 증상에 따라 추가)
  * 4\~6주에 귀 증상을 재평가
    * 호전이 없으면 폐쇄성 ETD 치료 목적으로는 연장하지 않음
    * 비염 자체의 치료가 필요하면 해당 적응증에 따라 지속
  * 비강 스테로이드는 tympanometry 정상화를 대조군보다 유의하게 개선하지 못했고(4개 연구, 512귀; OR 1.21, 95% CI 0.65–2.24; 성인·소아 연구 포함) <mark style="color:$info;">\[J Laryngol Otol 2024]</mark>, 만성 폐쇄성 ETD의 증상 반응률도 11\~18%에 그침 <mark style="color:$info;">\[Laryngoscope 2022]</mark>

**Step 3.** 대상 - 보존 치료 및 필요한 동반 질환 치료에도 불편·청력 저하가 지속되거나, 증상 또는 삼출성 중이염이 3개월 이상 지속

* 치료 : 의뢰; tympanostomy tube 또는 balloon Eustachian tuboplasty(BET) 고려

### <mark style="color:orange;">비-약물 치료</mark>

* Valsalva autoinflation : 코와 입을 막고 부드럽게 내뱉는 동작으로 중이에 양압을 가하여 이관 개통
  * "귀로 바람을 세게 불어넣는 느낌"이 아니라 "중이 압력을 살짝 맞춘다는 느낌으로 짧고 약하게" 시행
    * 너무 강하게 시행하면 귀 통증·어지럼, 드물게 고막·중이 손상 또는 내이 압력손상(외림프 누공 등)이 발생할 수 있으므로 부드럽게 시행하고, 통증이나 어지럼이 생기면 즉시 중단하도록 교육
  * 성인 폐쇄성 ETD에서 Valsalva 요법의 이득은 미미함 <mark style="color:$info;">\[Laryngoscope 2022]</mark>
  * 비내 감염·급성 중이염 시에는 중이 내 감염 촉진 위험이 있으므로 금기
* 비강 풍선 자가 통기([Otovent](https://www.youtube.com/watch?v=O5Y_bUqmQ1o) 등) : 소아 삼출성 중이염에서는 RCT 근거가 있으나 <mark style="color:$info;">\[CMAJ 2015]</mark>, 성인 폐쇄성 ETD 근거는 제한적; 위해가 적어 시도 가능
* Politzer법 : 한쪽 콧구멍에 bulb를 대고 반대쪽 콧구멍을 막은 채 삼키는 순간 가압(물을 입에 물고 있다가 삼키게 함)
  * 비인두 압력 상승으로 이관 개통 유도; 성인 폐쇄성 ETD 근거 제한적
* TMJ 질환이 의심되면 턱관절·저작근 평가와 해당 질환 관리
* 비행기 여행·급격한 고도 상승·잠수는 증상이 해결될 때까지 피함
  * 불가피한 경우 이착륙, 특히 착륙 하강 중 삼킴·하품·저작과 부드러운 압력 평형 반복

### <mark style="color:orange;">약물 치료</mark>

#### <mark style="color:$primary;">국소 비강 약제</mark>

* 코 울혈 제거제 비강 분무 : 비충혈 완화에 단기 사용 가능하나 항공 중이 압력손상 예방 효과는 입증되지 않음
  * 반동성 충혈 위험으로 장기 사용 금지 - 허가 용법은 최대 7일이지만, 보통 3일, 길어도 5일 이내에 필요한 최소 횟수만 사용(비급여)
  * xylometazoline 0.1% : 만 12세 이상, 8시간 이상 간격으로 1일 3회 이내 <mark style="color:blue;">\[</mark>[<mark style="color:blue;">오트리빈멘톨</mark>](https://health.kr/drug/A11ALLLLL0153)<mark style="color:blue;">]</mark>
    * 금기 : 폐쇄각 녹내장, 건성·위축성 비염, 크롬친화세포종, 전립선 비대증, MAO 억제제 복용 중 또는 중단 후 2주 이내, 뇌경질막 노출 수술·경접형동 뇌하수체절제술 후
    * 삼환계·사환계 항우울제 병용 시 주의
  * oxymetazoline : 만 6세 이상, 각 비강에 12시간 간격으로 투여; 성인·만 10세 이상은 2\~3방울을 1\~2회 분무, 만 6세 이상\~10세 미만은 2\~3방울을 1회 분무 <mark style="color:blue;">\[</mark>[<mark style="color:blue;">레스피비엔</mark>](https://health.kr/drug/A11ALLLLL0015)<mark style="color:blue;">]</mark>
    * 금기 : 녹내장(특히 폐쇄각), 건조성 비염, 전립선 비대로 인한 배뇨곤란, 경접형동 뇌하수체절제술 후, 급성 관상동맥 질환·심장 천식
    * 병용 금기 : MAO 억제제, 삼환계 항우울제, maprotiline, 혈압 상승제
  * phenylephrine 0.5% : 만 7세 이상, 3시간 이상 간격으로 1일 6회 이내 <mark style="color:blue;">\[</mark>[<mark style="color:blue;">시네프린나잘</mark>](https://www.health.kr/drug/2011040500003)<mark style="color:blue;">]</mark>
  * naphazoline/chlorpheniramine/글리시리진산이칼륨 복합 : 3시간 이상 간격으로 1일 6회 이내; 허가 용법은 7세 이상이나 DUR에서는 12세 미만 연령금기로 표시됨 <mark style="color:blue;">\[</mark>[<mark style="color:blue;">나리스타에스</mark>](https://www.health.kr/drug/A11A0840A0173)<mark style="color:blue;">]</mark>
* 비강 스테로이드 : 알레르기비염 동반 시 1차 선택; 폐쇄성 ETD 자체에 대한 직접 효과는 근거 불충분
  * 동반 비염·비부비동염의 치료 목적으로 사용 (☞ [알레르기비염](051_-allergic-rhinitis.md#management))

#### <mark style="color:$primary;">전신 약제</mark>

* 경구 코 울혈 제거제 : 폐쇄성 ETD에 대한 직접 근거 불충분. 단기 증상 완화 목적의 제한적 trial만 고려
  * pseudoephedrine : 30\~60 ㎎ 필요시(최소 4시간 간격), 1일 최대 4회·240 ㎎ <mark style="color:blue;">\[</mark>[<mark style="color:blue;">슈다페드</mark>](https://health.kr/drug/A11A0500A0112)<mark style="color:blue;">]</mark>; 5\~7일 이내 단기 사용
  * 금기 : 고혈압·허혈성 심질환 등 심혈관 질환, 갑상선 기능항진증, 당뇨병, 폐쇄각 녹내장, 크롬친화세포종, 중증 신장애, 수유부, MAO 억제제 복용 중 또는 중단 후 2주 이내(파킨슨병 치료제 selegiline·rasagiline 포함), 다른 교감신경흥분제 또는 베타차단제 투여 중
  * 신중 투여 : 전립선 비대증·배뇨 장애, 안압 상승, 갑상선 질환, 신장애·중증 간부전, 디곡신 복용(부정맥 위험), 비만, 임부
  * 불면·고령자에서는 이득보다 위해가 큰 경우가 많아 가급적 회피
  * 갑작스러운 심한 두통, 구역·구토, 시야 이상, 혼돈·경련 시 즉시 중단·진료 (☞ 핵심 복약 지도)
  * phenylephrine : 권장 용량에서 비충혈 완화 효과가 입증되지 않아 FDA가 2024년 OTC 비충혈 제거제 성분 목록에서 삭제를 제안함
* 2세대 항히스타민제 : 알레르기비염 동반 시 재채기·가려움·콧물 등 증상에 따라 추가; ETD 자체의 치료를 위한 일상적 사용은 권하지 않음
  * loratadine : 10 ㎎ qd <mark style="color:blue;">\[</mark>[<mark style="color:blue;">클라리틴</mark>](https://health.kr/drug/2009091800015)<mark style="color:blue;">]</mark>
    * 클라리틴정은 만 6세 미만 금기
* 항생제 : ETD 자체에는 사용하지 않으며, 급성 중이염 등 세균 감염이 확인되고 해당 질환의 항생제 적응증에 해당할 때 사용
* 알레르기비염 치료 : 해당 챕터의 치료 원칙을 따름; 류코트리엔 길항제는 비강 스테로이드·항히스타민제로 조절되지 않거나 사용할 수 없는 경우 등에 선택적으로 고려
* 전신 스테로이드 : 폐쇄성 ETD에 대한 근거가 없어 사용하지 않음

### <mark style="color:orange;">수술</mark>

* Tympanostomy tube : 중이 환기관 삽입; 삼출성 중이염·재발성 급성 중이염 시
* Balloon Eustachian Tuboplasty (BET) : 이관 연골부를 풍선 카테터로 확장; 만성 폐쇄성 ETD에서 선택적으로 고려(모든 환자에 대한 표준 치료로 확립되지는 않음)
  * 대상 <mark style="color:$info;">\[Otolaryngol Head Neck Surg 2019]</mark> : 18세 이상에서 폐쇄성 ETD 증상이 3개월 이상 지속되어 삶의 질에 영향을 주고, 동반 질환(비염·부비동염 등)이 있는 경우 이를 적절히 치료했음에도 증상이 지속되며, 고막 후퇴·tympanometry type B/C 등 객관적 소견이 있는 경우
    * ETDQ-7 점수만으로 대상을 정하지 않으며, 기압 유발형 ETD는 전문 평가에서 개별 판단
  * 금기 : 개방성 ETD(확장 시 증상 악화), 내경동맥관 결손(깊이 표지가 없는 기구 사용 시)
  * 아데노이드 비대·비인두 종양·점막하 종괴 등 기계적 폐쇄는 BET 대상이 아니므로 먼저 확인·배제
  * 효과 : 비수술 치료보다 3개월 이내 증상을 개선할 가능성이 있으나 근거 확실성이 낮고, 장기 효과와 드문 중대한 이상반응은 불확실 <mark style="color:$info;">\[Cochrane 2025]</mark>
* 기타 Eustachian tuboplasty(레이저·미세수술 등) : 근거가 제한적인 전문 시술

***

## ■ **개방성 귀인두관기능부전 (Patulous ETD, PET)**

## <mark style="color:green;">원인</mark>

* 체중 감소 : 최근의 유의한 체중 감소; 만성 질환·영양 결핍·다이어트 동반 시 흔함
* 점막 위축·섬유화 : 알레르기, 후두인두역류(LPR)·만성 위식도역류와의 연관성이 보고되나 인과관계는 아직 확립되지 않음; 방사선 치료 후 mucosal atrophy, mucosal scarring
* 신경근육 이상 : 뇌졸중, multiple sclerosis, poliomyelitis 등 근위축
* 호르몬 관련 요인 : 임신, 경구 피임제 사용 등
* 기타 : 코 울혈 제거제 과다 사용, 두개·안면 기형
* 원인을 특정할 수 없는 특발성 개방성 ETD도 상당수 존재함

## <mark style="color:green;">임상 양상</mark>

* autophony : 자신의 말소리·숨소리가 울려 크게 들림 (가장 특징적 증상)
* 귀 충만감
* 앉거나 서면 악화되고, 누우면 호전될 수 있음
  * 체위 의존성은 진단의 단서이나 SCDS 등에서도 나타날 수 있어 단독 확진 소견은 아님

## <mark style="color:green;">진단</mark>

* otoscopy : 건측 콧구멍을 막고 환측 콧구멍으로 깊게 호흡하게 하면서 고막이 호흡에 따라 안팎으로 움직이는지 관찰
* supine position 검사 : 누운 자세에서 증상 및 고막 움직임 일시적 소실 → 개방성 ETD 진단 지지
* tympanometry : long time-base 측정에서 호흡에 동기화된 immittance 변화를 확인 <mark style="color:$info;">\[World J Otorhinolaryngol Head Neck Surg 2019]</mark>
  * 방법 : 앉은 자세로, 외이도 압력을 고정한 채(0 daPa 또는 최고점 압력) immittance를 10\~20초 이상 연속 기록하며, 건측 콧구멍을 막고 환측 콧구멍으로 깊게 호흡하게 함
    * 숨을 참게 하면 변동이 사라지는지 함께 확인
    * 큰 호흡 소리가 잡음으로 기록되지 않도록 주의
  * 양성 : 호흡 주기에 동기화된 반복적인 immittance 변화(톱니 모양 등)
  * 간헐적 PET는 무증상 시 검사에서 이상이 없을 수 있음 - 증상이 있을 때 검사하거나, 운동 등으로 증상을 유발한 뒤 재검사
  * 일반 압력 스윕 검사는 정상(type A)일 수 있음 - 열린 이관을 통해 중이 압력이 대기압과 같아지기 때문
* Sniffing test : 코를 세게 들이마시게 하면 증상이 일시적으로 호전 → 개방성 ETD를 시사하는 보조적 단서(음압으로 이관이 강제 폐쇄되는 기전); 이후 고막의 일시적 내측 함몰(retraction) 관찰되기도 함
  * 단독으로는 확진할 수 없으며 증상·호흡 동기화 고막 운동 등과 종합하여 판단

{% hint style="warning" %}
**Sniffing 습관 주의 - PET**

PET 환자는 autophony를 일시적으로 줄이려고 반복적으로 코를 들이마시는 습관(sniffing habit)이 생기는 경우가 흔함. 이 동작은 이관을 강제로 닫아 증상을 잠시 완화하지만, 반복하면 중이 내 만성 음압이 형성되어 이차적 고막 후퇴(secondary retraction)를 유발할 수 있음. 따라서 PET 환자가 폐쇄성 ETD처럼 보일 수 있고, retraction pocket이 진행할 위험이 있음. sniffing 자제를 교육하고 고막 후퇴 여부를 추적 관찰함.
{% endhint %}

#### <mark style="color:$primary;">폐쇄성 ETD vs 개방성 ETD 감별</mark>

<table data-search="false"><thead><tr><th width="145">특징</th><th>폐쇄성 ETD</th><th>개방성 ETD</th></tr></thead><tbody><tr><td><strong>주증상</strong></td><td>귀 막힘·충만감·통증</td><td>autophony (폐쇄성에서도 발생 가능)</td></tr><tr><td><strong>증상 완화 양상</strong></td><td>하품·삼킴 시 일시 호전</td><td>누우면 호전, 앉거나 서면 악화</td></tr><tr><td><strong>고막 소견</strong></td><td>후퇴, 삼출액, 움직임 감소</td><td>호흡 동기화 움직임</td></tr><tr><td><strong>tympanometry</strong></td><td>type B 또는 C</td><td>long time-base 측정에서 호흡에 동기화된 immittance 변화</td></tr><tr><td><strong>유발 인자</strong></td><td>감기, 알레르기, 비행</td><td>급격한 체중 감소, 임신, 코 울혈 제거제 과다 사용</td></tr><tr><td><strong>청감 양상</strong></td><td>외부 소리가 작고 멀게 들림; 자기 목소리가 웅웅 울릴 수 있음(폐쇄 효과)</td><td>자기 목소리와 호흡음이 머리 안에서 크게 울림; 누우면 완화될 수 있음</td></tr><tr><td><strong>코 울혈 제거제</strong></td><td>비충혈 동반 시 단기 사용 고려</td><td>회피 (악화 가능)</td></tr></tbody></table>

## <mark style="color:green;">Management</mark>

### <mark style="color:orange;">치료 방침</mark>

* 유발 요인 교정 우선 : 체중 감소·코 울혈 제거제 과다 사용 등 평가; 임신 관련 증상은 보존 치료 우선
* 유발 요인 교정과 보존 치료로 호전될 수 있으나, 만성·재발성 증상이 지속되기도 함; 약물 치료의 직접 근거는 제한적
* 코 울혈 제거제는 피하고, 사용 중인 비강 스테로이드는 필요성을 재평가하여 중단 고려

#### <mark style="color:$primary;">치료 Step</mark>

**Step 1.** 대상 - 모든 개방성 ETD

* 치료 : 원인 교정 + 체위 조정(누운 자세 또는 고개를 숙인 자세에서 호전 확인) + 수분 충분 섭취 + nasal saline
  * 코 울혈 제거제는 피하고, 사용 중인 비강 스테로이드는 필요성을 재평가하여 중단 고려
  * 동반 질환 관리 : 가슴쓰림·역류 등 전형적 GERD 증상이 있으면 생활 습관 교정과 위산 억제 치료를 고려(PET 자체에 대한 치료 효과는 입증되지 않음)
    * 인후 증상만 있는 경우에는 경험적 PPI보다 다른 원인 평가와 필요시 역류 검사를 고려

**Step 2.** 대상 - 보존 치료에 반응하지 않고 일상생활 장애 지속

* 치료 : 이비인후과 의뢰 - tympanostomy tube, intraluminal catheter, E-tube 폐쇄술, 연골 이식 등 수술적 치료 검토

### <mark style="color:orange;">비-약물 치료</mark>

* 중이의 구조적 합병증은 드물며 유발 요인 교정과 보존 치료로 호전될 수 있음을 설명
  * 만성·재발성 증상이 지속될 수 있어 경과 관찰
* nasal saline instillation : 일부 개방성 ETD 환자의 증상 완화에 사용되나 전체적인 근거 수준은 낮음
* 증상 지속 시 의뢰 : tympanostomy tube 삽입, intraluminal catheter placement, E-tube 폐쇄술, 연골 이식 등

***

## <mark style="color:red;">질병코드</mark>

* H68.0 귀인두관염 Eustachian salpingitis (세분류 : H68.00 급성, H68.01 만성, H68.09 상세불명)
* H68.1 귀인두관의 폐색 Obstruction of Eustachian tube
* H69.0 개방성 귀인두관 Patulous Eustachian tube
* H69.8 귀인두관의 기타 명시된 장애 Other specified disorders of Eustachian tube
* T70.0 이염성 압력손상 Otitic barotrauma

***

## <mark style="color:purple;">처방례</mark>

> **처방례 1. 폐쇄성 ETD - 비충혈 동반, 경증**
>
> ```
> 오트리빈멘톨0.1%분무제 10 ㎖/병  각 비공에 1회 1번 분무 prn
>   최소 8시간 간격, 1일 최대 3회  ×3d  (비급여)
> ```
>
> 약제 정보: [<mark style="color:blue;">오트리빈멘톨 0.1%</mark>](https://health.kr/drug/A11ALLLLL0153)
>
> _✽비내 감염 등 금기가 없고 시행 가능한 경우 부드러운 Valsalva autoinflation 병행 고려. 코 울혈 제거제는 길어도 5일 이내로 사용 (반동성 충혈). 알레르기비염 동반 시 비강 스테로이드 추가_

> **처방례 2. 폐쇄성 ETD - 알레르기비염 동반**
>
> ```
> 나조넥스나잘스프레이 50 ㎍/분무, 140회/병
>   각 비공에 2번씩 qd (총 200 ㎍/일)  ×4~6주
> 클라리틴 10 ㎎/T  1T  qd  ×4~6주  (재채기·가려움·콧물 동반 시)
> ```
>
> 약제 정보: [<mark style="color:blue;">나조넥스나잘스프레이 50 ㎍/분무</mark>](https://health.kr/drug/A11AGGGGA3046) · [<mark style="color:blue;">클라리틴 10 ㎎</mark>](https://health.kr/drug/2009091800015)
>
> _✽알레르기비염 치료가 목적. 4\~6주에 귀 증상을 재평가하고, 호전이 없으면 ETD 목적의 연장은 하지 않음. 비염 자체의 치료가 필요하면 해당 적응증에 따라 지속. 3개월 이상 지속 시 의뢰_

> **처방례 3. 비행 전 비충혈 완화 - 성인**
>
> ```
> 슈다페드 60 ㎎/T  1T  이륙 30분~1시간 전  (비충혈 완화가 필요한 성인)
> ```
>
> 약제 정보: [<mark style="color:blue;">슈다페드 60 ㎎</mark>](https://health.kr/drug/A11A0500A0112)
>
> _✽착륙 하강 중 삼킴·하품·부드러운 압력 평형이 기본. 장시간 비행에서는 착륙 하강 시 비충혈 완화가 필요할 수 있으므로 하강 30분\~1시간 전 투여를 고려 <mark style="color:$info;">\[CMAJ 2025]</mark>. 이륙 전에 이미 복용했다면 추가 복용까지 최소 4시간 간격을 두고, 1일 최대 4회·240 ㎎을 넘지 않음_
>
> _✽60 ㎎ 1회 투여의 항공 압력손상 예방 효과는 직접 확인되지 않음. 연구 용량(120 ㎎)은 허가 1회 용량을 넘으므로 일률적으로 적용하지 않음. 잠수 전에는 코 울혈 제거제를 일상적으로 권하지 않음_
>
> _✽금기 : 고혈압 등 심혈관 질환·갑상선 기능항진증·당뇨병·폐쇄각 녹내장·크롬친화세포종·중증 신장애·수유부·MAO 억제제 복용 중 또는 중단 후 2주 이내, 다른 교감신경흥분제 또는 베타차단제 투여 중; 전립선 비대증은 신중 투여_

> **처방례 4. 개방성 ETD**
>
> ```
> 생리식염수 점비액(0.9% NaCl)  환측 비공에 수 방울  
> ※ 적용 횟수와 자세에 대하여 상황에 맞춰 교육
> ```
>
> _✽nasal saline instillation은 일부 환자에서 증상 완화에 도움이 될 수 있으나 근거 수준은 낮음. 구체적인 자세·횟수는 주치의가 안내. 코 울혈 제거제는 사용하지 않음; 사용 중인 비강 스테로이드는 필요성을 재평가하여 중단 고려. 유발 요인 교정과 보존 치료로 호전될 수 있으나 만성·재발성 증상이 지속되기도 함. 증상 지속 시 의뢰_

***

### <mark style="color:$success;">핵심 복약 지도</mark>

> **비강 분무제(코 울혈 제거제) 사용 안내**
>
> * 사용 전 코를 가볍게 풀어 분비물을 제거하십시오.
> * 고개를 약간 앞으로 숙이고, 분무 노즐을 콧속 측벽(비중격이 아닌 바깥쪽 벽) 방향으로 향하게 하여 분무하십시오.
> * 분무할 때 코로 가볍게 숨을 들이마시고, 세게 들이마시거나 고개를 뒤로 젖히지 마십시오.
> * <mark style="color:blue;">오트리빈멘톨0.1%분무제</mark>는 각 콧구멍에 1번씩, 최소 8시간 간격으로 하루 최대 3회 사용하십시오.
> * **보통 3일만 사용하고, 3일간 사용해도 호전되지 않으면 진료를 받으십시오. 주치의의 별도 지시 없이 연속 5일을 넘겨 사용하지 마십시오.** 장기 사용 시 오히려 코막힘이 심해지는 반동 현상이 생깁니다.
> * 혈압이 높거나 심장 질환, 갑상선 질환이 있거나, 삼환계·사환계 항우울제를 복용 중이면 반드시 주치의에게 알리십시오. <mark style="color:blue;">오트리빈멘톨0.1%분무제</mark>는 전립선 비대증, 폐쇄각 녹내장, 건성·위축성 비염이 있거나 MAO 억제제를 복용 중 또는 중단 후 2주 이내에는 사용하지 마십시오.
> * 갑작스러운 심한 두통, 구역·구토, 시야 이상, 혼돈, 경련이 생기면 즉시 사용을 중단하고 진료를 받으십시오 - 드물게 심각한 뇌혈관 관련 이상반응이 보고되어 있습니다.

> **pseudoephedrine(**<mark style="color:blue;">**\[슈다페드]**</mark>**) 복용 안내**
>
> * 식사와 관계없이 복용할 수 있으나, 속이 불편하면 식후에 복용하십시오.
> * 취침 4시간 이내 복용은 피하십시오 - 불면, 심계항진을 일으킬 수 있습니다.
> * 고혈압 등 심장·혈관 질환, 갑상선 기능항진증, 당뇨병, 폐쇄각 녹내장, 중증 신장질환이 있거나 수유 중이면 복용하지 마십시오.
> * 파킨슨병 약(셀레길린, 라사길린 등) 등 MAO 억제제를 복용 중이거나 2주 이내에 중단한 경우에는 복용하지 마십시오.
> * 전립선 비대증·배뇨 장애가 있거나, 안압이 높거나, 임신 중이면 복용 전 반드시 상담하십시오.
> * 다른 교감신경흥분제(다른 코 울혈 제거제 등) 또는 베타차단제를 사용 중이면 함께 복용하지 마십시오. 복용 중인 약을 주치의·약사에게 알려 확인하십시오.
> * 갑작스러운 심한 두통, 구역·구토, 시야 이상, 혼돈, 경련이 생기면 즉시 복용을 중단하고 진료를 받으십시오 - 드물게 심각한 뇌혈관 관련 이상반응이 보고되어 있습니다.
> * 증상이 호전되면 복용을 중단해도 됩니다. 5\~7일 이상 복용 시 주치의와 상담하십시오.

> **비강 스테로이드 사용 안내**
>
> * 처방된 용량을 매일 규칙적으로 사용하십시오. 효과는 일찍 시작될 수 있으나, 충분한 효과를 얻으려면 꾸준히 사용해야 합니다(최대 효과까지 보통 1\~2주).
> * 분무 전 용기를 흔들고 처음 사용할 때는 제품 설명서에 따라 시험 분무하십시오. 고개를 약간 앞으로 숙이고 비중격(코 중앙 칸막이)을 피해 **바깥쪽 벽(귀 쪽 방향)을** 향해 분무하십시오. 세게 들이마시지 마십시오.
>   * 오른쪽 콧구멍 → **왼손**으로 분무, 노즐을 오른쪽 귀 방향으로 기울임
>   * 왼쪽 콧구멍 → **오른손**으로 분무, 노즐을 왼쪽 귀 방향으로 기울임
> * 올바른 분무 각도는 코피 등 국소 부작용을 줄이고 약물이 비강 측벽에 고르게 분포하도록 돕는 표준적인 사용법입니다.
> * 코피가 자주 나거나 비강 통증이 지속되면 사용을 중단하고 내원하십시오.
> * 장기 사용 시에도 전신 흡수가 적어 상대적으로 안전하나, 처방받은 기간과 용량을 지켜 사용하십시오.

> **언제 다시 병원을 방문해야 하나요?**
>
> * 치료 후 **3\~4주가 지나도 귀 막힘·충만감이 호전되지 않는** 경우
> * 귀 통증이 **점점 심해지거나 발열이 동반**되는 경우 - 급성 중이염 합병 가능, 즉시 내원
> * **청력이 갑자기 떨어지는** 경우 - 당일 이비인후과 진료(당일 진료가 어려우면 응급실)
> * 갑작스러운 청력 저하와 함께 **심한 어지럼이 계속되거나, 걷기 어렵거나, 얼굴·팔다리 마비·말하기 어려움** 등이 생기는 경우 - 즉시 응급실
> * 갑작스러운 어지럼이나 청력 저하와 함께 말이 어눌해지거나, 물체가 둘로 보이거나, 한쪽 팔다리에 힘이 빠지거나, 혼자 서지 못하면 119에 연락하십시오.
> * 잠수 후 의식 변화·마비·감각 이상·호흡곤란·가슴 통증이 생기면 즉시 119에 연락하십시오.
> * 한쪽 귀에서만 증상이 **수 주 이상 지속**되는 경우 - 비인두암 등 기저 질환 배제 필요
> * 치료 중 **귀에서 분비물**이 나오는 경우

***

## <mark style="color:green;">주요 참고문헌 및 확인 자료</mark>

### <mark style="color:orange;">임상 근거</mark>

* \[JAMA Otolaryngol Head Neck Surg 2019] [Shan A, et al. Prevalence of Eustachian Tube Dysfunction in Adults in the United States. JAMA Otolaryngol Head Neck Surg. 2019;145(10):974-975.](https://doi.org/10.1001/jamaoto.2019.1917) - tympanometry 기준 미국 성인 유병률(4.6%)
* \[Am J Emerg Med 1998] [Jones JS, et al. A double-blind comparison between oral pseudoephedrine and topical oxymetazoline in the prevention of barotrauma during air travel. Am J Emerg Med. 1998;16(3):262-264.](https://pubmed.ncbi.nlm.nih.gov/9596428/) - 비행 전 pseudoephedrine 120 ㎎과 oxymetazoline의 압력손상 예방 비교
* \[PLoS One 2018] [Smith ME, et al. Eustachian tube dysfunction: A diagnostic accuracy study and proposed diagnostic pathway. PLoS One. 2018;13(11):e0206946.](https://doi.org/10.1371/journal.pone.0206946) - tympanometry 등 이관기능검사의 진단 정확도
* \[Otolaryngol Head Neck Surg 2019] [Tucci DL, et al. Clinical Consensus Statement: Balloon Dilation of the Eustachian Tube. Otolaryngol Head Neck Surg. 2019;161(1):6-17.](https://doi.org/10.1177/0194599819848423) - 성인 폐쇄성 ETD의 풍선확장술 대상과 사전 평가
* \[Laryngoscope 2012] [McCoul ED, et al. Validating the clinical assessment of eustachian tube dysfunction: The Eustachian Tube Dysfunction Questionnaire (ETDQ-7). Laryngoscope. 2012;122(5):1137-1141.](https://doi.org/10.1002/lary.23223) - ETDQ-7 개발과 절단값(≥14.5)
* \[Otolaryngol Head Neck Surg 2018] [Teixeira MS, et al. Accuracy of the ETDQ-7 for Identifying Persons with Eustachian Tube Dysfunction. Otolaryngol Head Neck Surg. 2018;158(1):83-89.](https://doi.org/10.1177/0194599817731729) - 객관적 이관기능검사 대비 민감도 54%·특이도 78%
* \[J Laryngol Otol 2024] [Nibhanupudy TJ, et al. Efficacy of intranasal corticosteroid sprays in relieving clinical signs of Eustachian tube dysfunction: a systematic review and meta-analysis of randomised, controlled trials. J Laryngol Otol. 2024;138(11):1065-1072.](https://doi.org/10.1017/S0022215124000756) - 비강 스테로이드의 tympanometry 개선 효과 평가
* \[Laryngoscope 2022] [Mehta NK, et al. Medical Management for Eustachian Tube Dysfunction in Adults: A Systematic Review and Meta-Analysis. Laryngoscope. 2022;132(4):849-856.](https://doi.org/10.1002/lary.29878) - 성인 ETD의 약물·보존 치료 근거 한계
* \[CMAJ 2015] [Williamson I, et al. Effect of nasal balloon autoinflation in children with otitis media with effusion in primary care: an open randomized controlled trial. CMAJ. 2015;187(13):961-969.](https://doi.org/10.1503/cmaj.141608) - 소아 삼출성 중이염의 비강 풍선 자가 통기
* \[Clin Otolaryngol 2015] [Schilder AGM, et al. Eustachian tube dysfunction: consensus statement on definition, types, clinical presentation and diagnosis. Clin Otolaryngol. 2015;40(5):407-411.](https://doi.org/10.1111/coa.12475) - ETD 유형과 증상·객관적 소견을 종합한 진단
* \[World J Otorhinolaryngol Head Neck Surg 2019] [Bance M, et al. Patulous Eustachian tube (PET), a practical overview. World J Otorhinolaryngol Head Neck Surg. 2019;5(3):137-142.](https://doi.org/10.1016/j.wjorl.2019.08.003) - 개방성 ETD의 진단 검사와 치료
* \[CMAJ 2025] [Pradhan A, et al. Eustachian tube dysfunction in adults. CMAJ. 2025;197(37):E1227.](https://doi.org/10.1503/cmaj.250163) - 일차진료의 성인 ETD 평가와 초기 관리 요약
* \[Cochrane 2025] [Swords C, et al. Balloon dilatation of the Eustachian tube for obstructive Eustachian tube dysfunction in adults. Cochrane Database Syst Rev. 2025;2:CD013429.](https://doi.org/10.1002/14651858.CD013429.pub2) - 단기 효과와 장기 효과·안전성의 근거 한계
* \[NICE NG98] [NICE. Hearing loss in adults: assessment and management. NICE guideline NG98. 2018.](https://www.nice.org.uk/guidance/ng98) - 외이·중이 질환으로 설명되지 않는 갑작스러운 청력 저하의 24시간 이내 평가
* \[GRACE-3 2023] [Edlow JA, et al. Guidelines for reasonable and appropriate care in the emergency department 3 (GRACE-3): Acute dizziness and vertigo in the emergency department. Acad Emerg Med. 2023;30(5):442-486.](https://pubmed.ncbi.nlm.nih.gov/37166022/) - 급성 전정증후군에서 새 청력 저하와 AICA 경색 감별

### <mark style="color:orange;">허가·급여 확인 자료</mark>

* [식품의약품안전처. 의약품안전나라 - 의약품 품목허가정보.](https://nedrug.mfds.go.kr/index) - 제품별 적응증·용법·금기 및 허가 상태 확인
* 통계청. [한국표준질병·사인분류(KCD-9)](https://www.koicd.kr/kcd/kcd9.do)

***

## <mark style="color:blue;">환자 안내서</mark>

{% hint style="info" %}
**귀가 먹먹하고 막히는 느낌, 왜 생기나요?**

귀인두관(이관)은 귀와 코 사이를 연결하는 약 3.5 ㎝ 길이의 관입니다. 평소에는 닫혀 있다가 하품·삼킴·저작 시 열려 중이(고막 안쪽)의 기압을 조절합니다. 이 관이 제대로 열리지 않으면 귀 막힘, 먹먹함, 통증, 청력 저하 등이 생깁니다. 대부분 감기·알레르기·기압 변화가 원인이며, 보존적 치료로 호전됩니다.
{% endhint %}

#### <mark style="color:$primary;">귀인두관기능부전이란 무엇인가요?</mark>

* 귀인두관이 제대로 열리지 않아(폐쇄성) 중이의 기압 균형이 맞지 않고 음압이 생길 수 있거나, 반대로 너무 열려 있어(개방성) 자신의 말소리가 울려 들리는 상태입니다.
* 폐쇄성은 감기, 알레르기비염, 비행기 여행, 잠수 후 흔히 발생합니다.
* 개방성은 급격한 체중 감소, 임신, 피임약 등 호르몬제 복용 후 발생할 수 있으며, 코막힘 제거제(코 울혈 제거제)를 지나치게 오래 쓴 것과 관련될 수도 있습니다.

#### <mark style="color:$primary;">어떤 증상이 생기나요?</mark>

**폐쇄성 (귀인두관이 잘 열리지 않는 경우)**

* 귀가 꽉 막히거나 물속에 있는 듯한 느낌
* 귀 통증, 청력 감소, 이명
* 하품·삼킴 시 일시적으로 "펑" 소리와 함께 호전되었다가 다시 막히는 느낌

**개방성 (귀인두관이 계속 또는 자주 열려 있는 경우)**

* 내 목소리나 숨소리가 귀 안에서 크게 울려 들림
* 귀 충만감
* 누우면 증상이 줄어들고, 앉거나 서면 다시 악화

#### <mark style="color:$primary;">가정에서 어떻게 관리하나요?</mark>

* **Valsalva 동작 (폐쇄성)** : 입을 다문 채 손가락으로 코를 가볍게 막고 부드럽게 내뱉는 동작을 시도하십시오.
  * "귀로 바람을 세게 불어넣는 느낌"이 아니라 **"중이 압력을 살짝 맞춘다는 느낌으로 짧고 약하게"** 시행하는 것이 핵심입니다.
  * 너무 세게 하면 고막이나 내이(속귀)가 손상될 수 있습니다.
  * 감기나 코에 염증이 있을 때는 코 분비물이 귀로 들어갈 수 있으므로 삼가십시오.
* **비강 풍선 자가 통기 (폐쇄성; Otovent 등)** : 주치의가 권한 경우 한쪽 콧구멍으로 작은 풍선을 부풀리는 비강 풍선 자가 통기를 시도할 수 있습니다. 성인에서의 효과 근거는 제한적입니다. 감기나 코에 염증이 있을 때는 사용하지 마십시오.
* **비강 식염수 (개방성)** : 일부 환자에서 증상 완화에 도움이 될 수 있으나 근거는 제한적입니다. 생리식염수를 콧구멍에 점적하는 구체적인 자세·횟수는 주치의의 안내를 따르십시오.
* **개방성에는 코 스프레이(코막힘 제거제)를 사용하지 마십시오.** 사용 중인 비강 스테로이드 스프레이는 필요한지 주치의와 상의하십시오.
* **개방성에서 코를 세게 들이마시는 습관을 삼가십시오** : 일시적으로 증상이 완화되는 것처럼 느껴지지만, 반복하면 중이에 만성 음압이 생겨 고막이 안쪽으로 당겨지는 합병증이 생길 수 있습니다.

#### <mark style="color:$primary;">비행기·잠수 전 어떻게 준비하나요?</mark>

* 상기도 감염(감기) 중에는 비행이나 잠수를 가급적 피하십시오.
* 비행기가 내려갈 때(착륙 전 30분 무렵부터) 침 삼키기, 하품, 껌 씹기를 자주 하고, 귀가 막히면 코와 입을 막고 부드럽게 압력을 맞추십시오.
* 잠수 전에는 코 스프레이에 의존하지 마십시오.
  * 물속에서 약효가 떨어지면 올라올 때 귀 압력을 맞추지 못할 수 있습니다.
  * 내려가는 중 귀가 아프면 더 내려가지 말고 조금 올라와 압력을 맞추고, 그래도 안 되면 천천히 올라와 잠수를 중단하십시오.
* 환기관을 넣은 상태에서는 물이 중이로 들어가 어지럼·감염이 생길 수 있으므로 잠수하지 마십시오. 잠수 복귀 여부는 이비인후과·잠수의학 평가 후 결정하십시오.
* 잠수 후 청력 저하·어지럼·귀울림이 생기면 추가 압력 평형 동작과 강한 코풀기를 멈추고 즉시 진료를 받으십시오.
* 수유 중인 아기는 이착륙 중 수유하거나 공갈 젖꼭지를 사용하면 삼킴 동작이 유발되어 도움이 됩니다.

#### <mark style="color:$primary;">비강 스테로이드 스프레이, 올바르게 사용하는 방법</mark>

* 약을 코 중앙 칸막이(비중격)가 아닌 **귀 쪽 바깥 방향**으로 분무하는 것이 코피 등 부작용을 줄이는 올바른 사용법입니다.
* 오른쪽 콧구멍에 넣을 때는 **왼손**으로 분무기를 잡고 노즐을 오른쪽 귀 방향으로 기울이십시오.
* 왼쪽 콧구멍에 넣을 때는 **오른손**으로 잡고 왼쪽 귀 방향으로 기울이십시오.

#### <mark style="color:$primary;">재발 예방을 위한 생활 습관</mark>

* 알레르기비염이 있다면 꾸준히 치료하십시오 - 비강 염증은 귀인두관 입구를 막는 흔한 원인 중 하나입니다.
* 금연하십시오. 담배 연기는 이관 점막을 직접 자극합니다.
* 급격한 체중 감소를 피하십시오 - 귀인두관이 계속 열려 있는 개방성의 원인이 될 수 있습니다.
* 가슴쓰림·위산 역류가 있으면 주치의와 상의하십시오. 목 이물감만으로 위산 억제제를 임의로 복용하지 마십시오.
* **건조한 환경에서는 충분한 수분 섭취와 비강 생리식염수 사용을 고려해 보십시오.** 건조한 실내가 이관 증상을 직접 개선·악화시킨다는 근거는 아직 제한적이지만, 코 점막 건강 전반에는 도움이 될 수 있습니다. 겨울철 난방 중에는 가습기 사용도 고려해 보십시오.

#### <mark style="color:$primary;">이럴 때는 즉시 병원을 방문하세요</mark>

* 갑작스러운 어지럼이나 청력 저하와 함께 말이 어눌해지거나, 물체가 둘로 보이거나, 한쪽 팔다리에 힘이 빠지거나, 혼자 서지 못하면 119에 연락하십시오.
* 잠수 후 의식 변화·마비·감각 이상·호흡곤란·가슴 통증이 생기면 즉시 119에 연락하십시오.
* 발열과 함께 귀 통증이 점점 심해지는 경우
* 갑작스러운 청력 저하와 함께 심한 어지럼이 계속되거나, 걷기 어렵거나, 얼굴·팔다리 마비·말하기 어려움 등이 생기는 경우
* 청력이 갑자기 떨어지는 경우 - 당일 이비인후과 진료를 받으십시오. 당일 진료가 어려우면 응급실을 방문하십시오.
* 비행기 탑승이나 잠수 후 청력이 떨어지거나 어지럽고 귀가 울리는 경우

#### <mark style="color:$primary;">이럴 때는 진료 예약을 하세요</mark>

* 한쪽 귀에서만 증상이 수 주 이상 지속되는 경우
* 치료 후 3\~4주가 지나도 호전이 없는 경우
* 증상이 3개월 이상 지속되거나 청력 저하가 있는 경우 - 이비인후과 전문 평가가 필요합니다.
