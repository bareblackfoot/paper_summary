# 오늘의 arXiv Top 15: 2026-11-30 (월)

> 대상: cs.CV, cs.LG, cs.RO, cs.CL, cs.AI 의 **New submissions 전수 평가**

**신규 논문 수: 전체 998편 → 중복 제거 후 998편 (이번 평가 대상 998편)**

| 카테고리 | New submissions |
|---|---|
| cs.CV | 342 |
| cs.LG | 218 |
| cs.RO | 143 |
| cs.CL | 119 |
| cs.AI | 176 |

---

## Top 15

### 1. Mem-TTT: Plug-in Memory for Pretrained VLAs via Recall-Supervised Test-Time Training (84점)

[arXiv](https://arxiv.org/abs/2611.35793) · [PDF](https://arxiv.org/pdf/2611.35793) · [alphaXiv](https://www.alphaxiv.org/abs/2611.35793) (요약 있음) · [프로젝트 페이지](https://mem-ttt.github.io/)

- **저자**: Mingzhe Ye, Xiao Xia, Congsheng Xu, Zhongxi Chen, Jianbo Zhou, Wenchao Yue, Xinjun Sheng, Zhijie Deng
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> 사전학습된 VLA에 따로 학습한 fast-weight 기억 모듈을 붙여, 화면에서 사라진 정보를 나중에 꺼내 쓰게 함. RMBench에서 GR00T N1.7의 9개 과제 평균 성공률을 23.4%에서 79.9%로 올림.

**무슨 문제인가**

VLA는 주로 지금 관측이나 짧은 관측 구간만 보고 행동을 냄. 블록이 컵에 덮이거나 버튼을 몇 번 눌렀는지 세야 하는 과제에서는 결정에 필요한 정보가 이미 화면에 없음. 기존 로봇 memory 중 test-time training(TTT: 에피소드 동안 fast weight를 gradient로 갱신해 이력을 저장하는 방식)을 쓴 것은 fast-weight 상태 하나를 action loss로만 end-to-end 학습함. 저자 진단에 따르면 이 방식은 fast weight 갱신(write)이 쌓일수록 초기 정보를 덮어쓰고, 무엇을 기억할지 직접 감독하지 않으며, 학습 때 에피소드를 순서대로 다시 돌려야 해서 느림.

**어떻게 푸나**

Mem-TTT는 기억 학습과 policy 학습을 분리함. 입력은 고정된 VLM의 카메라 patch feature를 4×4 격자 16칸으로 pooling한 것과 실행한 action chunk이고, 시각과 행동 두 stream에 따로 씀. Short encoder는 fast-weight MLP에 gradient write를 4번 한 뒤 고정된 spatial anchor로 읽어 16-token 요약을 냄. Long writer는 완료된 요약 4개를 칸 위치별로 합쳐 16 write, 64 write 구간의 요약을 만들고, 이 병합을 위 단계로 반복함. 두 모듈은 과거 특정 시점을 질의하면 그 시점의 VLM feature와 action chunk를 복원하도록 demonstration만으로 학습함(recall supervision). 이 단계에는 policy gradient나 subtask annotation을 쓰지 않음. 학습된 writer를 고정하면 기억은 과거 이력만으로 정해지므로, demonstration 전체의 기억을 미리 한 번 계산해 cache로 저장함. 마지막으로 VLM은 고정한 채 action expert와 0 근처에서 시작하는 gated adapter만 fine-tuning해 기억 요약을 policy에 넣음.

**결과**

- RMBench(가림, 위치 교체, 횟수 세기 등 기억이 필요한 시뮬레이션 조작 과제 9개)에서 GR00T N1.7의 평균 성공률이 기억 없는 조건의 23.4%에서 79.9%로 오름(학습 3회 평균, ±1.3%). 최근 4 write만 기억하는 Short-only 변형은 30.1%이고, 공개된 다른 방법 중 최고 평균은 67.9%임.
- RoboMME(기억 유형 4묶음, 16개 과제)에서 VLM을 고정한 π0.5의 test 평균 성공률이 18.3%에서 34.7%로 오름. 기존 TTT baseline(22.0%)보다 12.7퍼센트포인트 높지만, 그 baseline은 VLM까지 학습하고 학습 설정도 다름. frame 32장을 남기는 FrameSamp-Modul은 평균 44.5%로 더 높고, Imitation 묶음에서는 FrameSamp-Modul이 51.4%, Mem-TTT가 19.7%임.
- 배포 때 다른 에피소드의 기억으로 바꿔 넣으면 RMBench 성공률이 이 실험의 기준값 79.1%에서 25.6%로 내림. Cover Blocks에서 목표가 다른 에피소드의 기억을 넣으면 100회 중 80회에서 그 에피소드의 덮는 순서를 그대로 따름.
- 7-DoF 양팔과 다섯 손가락 손을 쓰는 실로봇 과제 4개(블록 재배치, 가려진 물체 맞추기, 정해진 횟수 버튼 누르기, 그릇 닦기)에서 평균 성공률이 33.5%에서 77.8%로 오름. 방법마다 총 105회 시도한 결과임.

**한계**

기억 writer는 도메인마다 따로 학습하고 단일 카메라의 4×4 격자만 씀. 요약을 합쳐 나가는 구조라 시연 동작을 촘촘히 따라 해야 하는 RoboMME Imitation에서는 frame을 남기는 방식보다 낮고, RMBench Observe & Pickup은 3%에 머묾. 실로봇 시도는 과제당 20~45회이고, 코드 공개 여부는 본문에서 확인되지 않음.

**누리랩 연구와의 연결**

- robot memory 연구에서 무엇을 기억할지를 action loss가 아니라 과거 복원으로 감독하는 설계를 비교 대상으로 쓸 수 있음. 고정된 기억을 cache해 VLA만 fine-tuning하는 구조는 기존 VLA에 기억을 붙이는 실험에 그대로 가져올 수 있음.
- test-time training을 policy 적응이 아니라 에피소드 기억 저장에 쓴 사례임. 다른 에피소드 기억을 넣으면 그 목표대로 움직인다는 결과는 기억 오류로 생기는 실패를 진단하는 실험 설계에 참고가 됨.

*대표 그림: 측정 결과와 방법 구조를 함께 담은 네 칸짜리 개요 그림임. (a)는 세 블록이 차례로 덮이는 에피소드에서 Short-4, Long-16, Long-64 요약이 맡는 구간을, (b)는 네 번의 write로 쌓인 fast-weight 변화와 write마다 62~74% 줄어든 loss를 보여 줌. (c)는 고정 VLM과 action expert 사이에 Mem-TTT를 붙이는 구조이고, (d)는 세 환경의 성공률 상승과 cache 학습 step 시간 0.174초 대 1.230초를 막대로 비교함.*

---

### 2. COMPASS: Bridging Agentic Reasoning and Dexterous Policies via Compiled Task Fields (82점)

[arXiv](https://arxiv.org/abs/2611.37941) · [PDF](https://arxiv.org/pdf/2611.37941) · [alphaXiv](https://www.alphaxiv.org/abs/2611.37941) (요약 있음) · [프로젝트 페이지](https://compass-field.github.io)

- **저자**: Xiaoshen Han, Jiahang Cao, Xinghang Li, Tao Kong, Hang Lai, Weinan Zhang
- **분야**: Manipulation · robotics relevance 9/10 · 1차 스크리닝 76점
- **읽은 원문**: PDF 전문

> VLM agent가 실행 전에 한 번만 과제를 판단해 action을 평가하는 potential field로 바꿔 두고, 고정된 visuomotor policy가 낸 action chunk를 이 field로 검사해 고치게 함. 실제 양팔 로봇 과제 4개의 평균 성공률이 6.7%에서 76.7%로 오름.

**무슨 문제인가**

π0.5 같은 visuomotor policy는 집기와 끼우기 같은 접촉 동작은 잘하지만, 비슷한 물체 중 맞는 것을 고르거나 이미 넣은 개수를 기억하는 일은 잘 못함. VLM agent는 이런 판단은 잘하지만 느리고 동작이 거칠어 접촉이 많은 조작을 직접 하기 어려움. 둘을 잇는 기존 방법 중 language subgoal로 policy에 지시하는 방법은 policy가 지시와 다르게 움직여도 이를 잡아 고칠 수단이 없음. VLM을 실행 루프 안에 두고 매 chunk를 검토하게 하는 방법은 질의 지연 때문에 실로봇에서 너무 느림.

**어떻게 푸나**

COMPASS는 VLM이 실행 전에 만든 task field로 고정 policy의 action chunk를 검사하고 고치는 방법임. 상위 판단 상당수가 지시문과 첫 장면만으로 정해진다는 관찰에서 출발함. 실행 전에 VLM agent가 지시문과 첫 head camera 이미지를 받아 과제를 단계(stage)로 나누고, SAM 3와 monocular depth로 대상, 방해물, 용기의 3D 영역을 로봇 좌표계에 잡음. 그 결과물이 task field임: 그리퍼 위치, 자세, 열림 정도로 된 action에 점수를 매기는 scalar potential과, 현재 단계와 남은 대상 및 개수 할당량을 적은 장부(ledger)를 묶은 것임. potential은 목표 쪽으로 끄는 항, 장애물이나 방해물에 가까우면 벌점을 주는 항, 자세 항, 그리퍼 항을 더한 식이라 CPU에서 바로 계산됨. 실행 중에는 고정된 policy가 1초 길이의 action chunk를 내고, 목표 주변 작업 영역 밖에서는 field가 chunk마다 potential이 오르는지와 방해물 영역에 들어가는지를 검사함. 통과하지 못한 chunk는 potential의 gradient descent로 만든 보정 동작으로 바꾸고, 작업 영역 안에서는 접촉 동작을 policy에 모두 맡김. 단계 전환은 그리퍼를 쥔 상태나 물체를 들어 올린 상태 같은 측정 증거로만 하며, 실행 중에는 VLM을 부르지 않음.

**결과**

- 과제 4개를 각각 물체 배치 15가지에서 1회씩 시험함. pack box는 요청한 순서대로 물건 3~6개를 상자에 넣고, pack earphone은 거의 같은 모양의 이어버드를 맞는 케이스에 넣음. count fruit는 할당량대로 과일을 깊은 가방에 넣고, puzzle은 다른 퍼즐 조각 사이에서 맞는 조각을 골라 끼움. 평균 성공률이 고정된 base policy의 6.7%에서 76.7%로 오름. 과제별로는 15회 중 11~12회 성공했고, puzzle에서 다른 방법은 모두 2회 이하임.
- 같은 계획을 전달 방식만 바꿔 pack box와 count fruit에서 비교함. 단계마다 prompt만 바꾸는 COMPASS-language는 두 과제 모두 15회 중 0회 성공함. 목표 2.5cm 앞까지 planner로 옮긴 뒤 policy에 넘기는 COMPASS-waypoint는 10회와 4회, COMPASS는 두 과제 모두 12회 성공함.
- 매 chunk마다 VLM(GPT-6-Astra)을 부르는 online agent는 4개 과제 60회를 모두 실패함. count fruit에서 질의 한 번에 약 25초가 걸려 거의 모든 시험이 20분 제한에 걸림. COMPASS의 field 컴파일 비용은 물체 배치당 1.437달러로, online agent의 시험당 17.87달러보다 적음.
- field 보정으로 바뀐 chunk 비율은 pack earphone 13.0%, count fruit 22.3%임. pack earphone의 이어버드 삽입과 케이스 조작 chunk 5,030개 중 바뀐 것은 없음.

**한계**

field는 첫 장면에서 한 번 컴파일하므로 물체가 크게 움직이면 다시 컴파일해야 하고, segmentation과 monocular depth 오차가 목표와 회피 영역을 옮길 수 있음. 접촉 동작은 policy에 맡기므로 약한 policy인 ACT(Action Chunking with Transformers)를 쓰면 시험한 두 과제 모두 15회 중 0회 성공함. 과제마다 agent가 demonstration과 로봇 탐색으로 단계 템플릿 문서를 미리 만들어야 하고, 배치당 컴파일에 172~764초가 듦. pack earphone에서 완료 sub-goal당 실행 시간은 376.1초로 base policy의 208.9초보다 김. 코드 공개 여부는 본문에서 확인 불가함.

**누리랩 연구와의 연결**

- policy를 다시 학습하지 않고 실행 시점에 chunk를 검사하고 교체하는 test-time steering 구조임. 단계 전환 판정이 불확실하면 성공으로 치지 않고, 빈 grasp는 재시도 횟수가 정해진 recovery 단계로 보내는 설계는 failure detection/recovery 연구와 직접 비교할 수 있음.
- 개수와 할당량을 policy가 아니라 field의 ledger에 두는 방식은 robot memory 연구에서 비교 대상으로 쓸 수 있음. 장면이 바뀔 때 언제 다시 컴파일할지 정하는 문제는 저자가 남긴 과제임.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 왼쪽 (a)는 실행 전 단계로, VLM agent가 퍼즐 조각이 놓인 첫 이미지와 "Fit the puzzle" 지시를 SAM, depth, calibration 도구로 처리해 화살표가 그려진 task field를 만드는 흐름을 보임. 오른쪽 (b)는 VLM 없이 field state와 고정 policy의 chunk를 받아 policy contact, keep chunk, field correction 중 하나로 보내는 실행 루프를 보임.*

---

### 3. Endogenous and Exogenous Memory for World Action Models (82점)

[arXiv](https://arxiv.org/abs/2611.35690) · [PDF](https://arxiv.org/pdf/2611.35690) · [alphaXiv](https://www.alphaxiv.org/abs/2611.35690) · [프로젝트 페이지](https://pawteam-eai.github.io/em-wam/)

- **저자**: Zerui Gong, Marina Barannikov, Zhonghua Wu, Shanshan Lu, Junjie Gao, Zhe Yang, Jinglin He, Quanzhou Li 외 4명
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> world action model이 긴 조작 과제에서 지난 정보를 기억하도록, video expert 내부 신호만으로 남길 frame을 고르는 memory와 예상 밖 사건을 기록하는 memory를 붙임. 예상 밖 사건이 들어간 양팔 과제 8개에서 평균 성공률이 지난 frame을 모두 유지하는 기존 WAM인 LingBot-VA의 44.6%에서 58.8%로 오름.

**무슨 문제인가**

World action model(WAM)은 미래 관측과 행동을 함께 예측하는 policy이며, 짧은 조작 기술은 잘 수행함. 긴 과제에서는 더 이상 보이지 않는 정보를 기억해야 하는데, 기존 방법은 지난 frame을 모두 유지해 계산량이 episode 길이에 비례해 늘거나, frame 위치로만 압축하거나, 남길 내용을 고르려고 추가 supervision을 씀. 또 사람이 물체를 옮기거나 목표가 바뀌는 예상 밖 사건은 몇 frame 동안 작은 영역에만 보임. 그래서 frame을 남겨도 policy의 attention이 그 변화에 가지 않는 경우가 있음.

**어떻게 푸나**

EM-WAM(endogenous·exogenous memory를 붙인 WAM)은 기존 WAM인 Kairos를 바탕으로 한 video expert와 action expert에 memory 두 개를 붙임. 두 memory는 추가 supervision 없이 video expert 내부 신호만 씀. endogenous memory는 최근 관측 4개를 그대로 두고, 그보다 오래된 관측은 state-refresh score로 남길지 정함. state-refresh score는 이전 상태를 얼마나 새로 덮어쓰는지를 나타내는 값임. gated linear-attention layer의 decay gate step size를 관측마다 평균해 구함. 점수가 threshold 이상이면 visual token 120개를 그대로 두고, 아니면 summary token 4개만 남김. exogenous memory는 이전 step에서 예측한 latent와 실제 관측 latent의 RMS 차이(surprise)를 잼. surprise가 지난 값들의 상위 quantile을 넘으면 차이가 가장 큰 영역들을 event token으로 만들어 slot 8개짜리 event bank에 씀. action expert는 이 bank를 cross-attention으로 읽고, 그 결과로 정규화층(adaLN)의 shift·scale·gate를 조정하므로 사건이 화면에서 사라진 뒤에도 행동에 반영됨. 학습은 endogenous memory로 두 expert를 먼저 학습하고, 다음 단계에서 event bank를 더하는 두 단계로 함.

**결과**

- 저자들이 만든 RMBench-Dynamic(목표 변경, 효과 없는 행동, 장면 교란, 늦은 feedback이 들어간 Isaac Sim 양팔 조작 과제 8개)에서 평균 성공률이 58.8%임. 가장 강한 baseline인 LingBot-VA는 44.6%이고, exogenous memory를 뺀 EM-WAM은 50.8%임. 표시가 사라진 뒤 행동해야 하는 Restore Layout에서는 exogenous memory를 더하면 54%에서 81%로 오름.
- endogenous memory만 쓴 경우 Put Back Block Relocate 성공률이 86%로, 모든 frame을 유지한 경우의 86%와 같음. 이때 visual token은 32.2% 줄어듦. 최근 4개만 남기고 나머지를 요약한 경우는 71%임.
- 기존 memory benchmark인 RMBench(과제 9개)에서 평균 성공률이 81.7%로, MemoryWAM의 80.6%와 LingBot-VA의 77.1%보다 높음. 비교 방법의 값은 MemoryWAM 논문에서 가져온 것임.
- AgileX Nero 양팔 로봇의 실제 과제 2개에서 각 30회 시행 중 합계 57회 성공함. LingBot-VA는 27회임. 사람이 중간에 블록 순서를 바꾸는 Restore Layout에서는 EM-WAM 27회, exogenous memory를 뺀 모델 22회, LingBot-VA 11회임.

**한계**

예상 밖 사건 평가는 저자들이 만든 benchmark와 실제 과제 2개에 한정되고, 모델은 과제마다 따로 학습함. 신호가 나타나지 않는 것을 알아채야 하는 Press Button No-op에서는 EM-WAM도 15%에 그침. System 2 planner와 연결한 긴 과제 실험은 하지 않았고, 본문에 코드 공개 주소는 없음.

**누리랩 연구와의 연결**

- 예측과 관측의 차이로 무엇을 기억할지 고르는 방식이라, world model 기반 failure detection 신호를 robot memory에 쓰는 사례로 비교 대상이 됨.
- 사람이 장면을 바꾸는 상황에서 기억을 갱신하는 RMBench-Dynamic 과제 구성은 VLA의 memory 평가나 recovery 연구의 평가 환경으로 쓸 수 있음.

*대표 그림: 같은 블록 옮기기 과제에서 기존 memory WAM(위)과 EM-WAM(아래)을 비교한 그림임. 버튼을 누를 때 오른쪽 표시등이 켜진 경우 기존 모델은 attention이 팔에 머물러 왼쪽 mat에 잘못 놓고, EM-WAM은 attention이 표시등에 가고 오른쪽 mat에 놓는 모습을 heatmap과 함께 보임.*

---

### 4. SeGo-WAM: Does Action Need Appearance? Semantics and Geometry Suffice (78점)

[arXiv](https://arxiv.org/abs/2611.35609) · [PDF](https://arxiv.org/pdf/2611.35609) · [alphaXiv](https://www.alphaxiv.org/abs/2611.35609) · [프로젝트 페이지](https://rainyrobo.github.io/SeGo-WAM/)

- **저자**: Yu Liu, Jialiang Zhang, Haitao Lin, Ziyi Cai, Yanqi Bao, Zhitong Huang, He Zhang, Shuo Wang 외 2명
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 78점
- **읽은 원문**: PDF 전문

> world action model에서 action expert가 RGB 외관 latent를 읽지 못하게 막고 semantics(DINOv3 feature)와 depth만 읽게 함. RGB 예측은 학습 신호로만 씀. RoboTwin에서 깨끗한 장면으로만 학습하고 무작위 장면에서 평가한 성공률이 55.20%로 비교 방법 중 가장 높음.

**무슨 문제인가**

world action model(WAM)은 사전학습된 video generator와 action expert를 묶어 미래 장면과 action을 함께 예측함. 대부분의 WAM에서 action expert는 픽셀 복원용으로 학습된 RGB latent를 읽으므로, 조명·배경·texture 같은 외관이 바뀌면 action도 흔들림. 실제로 FastWAM은 RoboTwin 깨끗한 장면 성공률 77.80%가 무작위 장면에서 1.90%로 내려감. 외관은 action이 읽는 입력이면서 world model이 예측하는 target이기도 한데, 기존 방법은 두 역할을 분리하지 않아, action이 외관을 읽어야 하는지 예측만 하면 되는지 따로 확인하지 못했음.

**어떻게 푸나**

SeGo-WAM은 외관(RGB VAE latent), semantics(DINOv3 feature를 48채널로 압축한 latent), geometry(metric depth VAE latent)를 하나의 video DiT 안의 세 stream으로 다룸. 입력은 현재 RGB 관측, depth, 언어 지시, proprioception이고 출력은 미래 depth·semantic latent와 action chunk임. attention mask로 RGB token은 RGB끼리만 보게 하고, depth와 semantic은 서로 보며, 별도의 action DiT는 현재와 미래의 depth와 head camera semantic token만 봄. 세 stream은 transformer block을 공유하므로 RGB 예측 loss는 gradient로만 공유 block을 학습시키고 action에는 직접 들어가지 않음. 뒤쪽 block 3개의 FFN은 modality별 gate를 쓰는 mixture of experts로 바꿔 세 latent 분포를 나눠 맞춤. 두 DiT는 Wan2.2-5B에서 초기화해 embodied action pretraining 없이 한 단계로 함께 학습하고, 배포할 때는 RGB 예측 stream을 통째로 빼도 action이 바뀌지 않음.

**결과**

- RoboTwin-C2R(양팔 과제 50개를 깨끗한 장면 demonstration으로만 학습): 무작위 장면(Hard) 성공률이 55.20%임. embodied action pretraining을 쓴 OpenWAM-α는 48.70%, 다단계 학습을 쓴 PrismWAM은 53.16%임. baseline 수치는 각 논문의 발표값이고 같은 조건에서 다시 돌린 것이 아님.
- 같은 RoboTwin-C2R Hard ablation: action이 현재 RGB를 읽게 하면 55.20%에서 45.16%로, 미래 RGB까지 읽게 하면 40.38%로 내려감. RGB 예측 자체를 빼면 42.04%로 내려감.
- LIBERO-Plus(LIBERO에 카메라·조명·배경·노이즈 등 7종 교란을 넣은 10,030회 평가): trial 가중 성공률 79.70%로 π0.5의 84.76% 다음 2위임. 조명·배경·센서 노이즈 3종의 평균은 95.49%로 가장 높음.
- 실로봇 양팔 휴대폰 포장 과제(305개 demonstration, 조건당 20회): 과제를 3단계로 나눠 잰 진행률이 깨끗한 조건에서 78.3%로 같은 데이터로 fine-tuning한 π0.5의 58.3%보다 높음. 조명 변화와 방해 물체 조건 평균은 60.8% 대 45.8%임.

**한계**

SeGo-WAM 결과는 모두 평가를 한 번만 돌려 얻은 값이고, 시뮬레이션 depth는 simulator가 주는 정답 depth임. 실로봇 정량 평가는 과제 1개이고, action 32개짜리 chunk 하나를 내는 데 574.2ms가 걸려 OpenWAM-α보다 느림. semantic feature를 VAE로 압축해 세밀한 외관 차이가 필요한 과제에서는 정보가 빠질 수 있다고 저자가 밝힘.

**누리랩 연구와의 연결**

- world model이 예측하는 대상과 action이 읽는 대상을 attention mask로 나눈 설계는, world model 기반 VLA에서 어떤 표현을 policy 조건으로 쓸지 정할 때 비교 기준이 됨.
- 외관 교란에서 성공률이 덜 내려가는 이유를 feature 수준(cosine distance, t-SNE, state retrieval)으로 분석한 방식은 failure detection에서 장면 변화가 표현에 얼마나 들어가는지 재는 도구로 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림이 중심임. 위쪽은 RGB를 world model과 action expert에 그대로 넣는 기존 방식임. 아래쪽은 뇌의 시각 경로(dorsal은 위치, ventral은 물체 인식)에 대응시킨 geometry·semantics만 action expert로 가고 appearance는 학습에만 쓰는 SeGo-WAM 구조임. 오른쪽에는 π0.5와 비교한 benchmark별 성공률 radar chart와 RGB 역할별 무작위 장면 성공률(42.04, 45.16, 40.38, 55.20%) 막대가 있음.*

---

### 5. What Transfers from Judging Grasps? Graded Action Assessment as Pre-Training for Vision-Language-Action Models (78점)

[arXiv](https://arxiv.org/abs/2611.35161) · [PDF](https://arxiv.org/pdf/2611.35161) · [alphaXiv](https://www.alphaxiv.org/abs/2611.35161)

- **저자**: Jayaraman J. Thiagarajan, Rushil Anirudh, Bharathan Balaji
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 78점
- **읽은 원문**: PDF 전문

> VLM backbone에 grasp 후보 여러 개의 물리적 성공 가능성을 등급 점수로 매기는 학습을 먼저 시키고, 그 가중치로 VLA policy를 초기화하는 pre-training 방법임. 행동 추론 모듈을 더한 기존 VLA인 ACoT-VLA 구조에서 LIBERO-Plus zero-shot 성공률이 87.0%에서 88.8%로 오름.

**무슨 문제인가**

VLA policy는 사전학습된 vision-language backbone에서 장면 이해를 물려받으므로, action 학습 전에 backbone을 더 학습시키면 policy가 좋아질 것으로 기대됨. 그러나 embodied visual QA처럼 장면에 무엇이 있는지 답하게 하는 descriptive 목표로 추가 학습해도 downstream 이득이 거의 없었음. 미래 frame이나 다음 action을 만드는 predictive 목표도 서로 가까운 action 여러 개를 비교해 어느 것이 성공할지 판단하게 하지는 않음. 저자는 물체와 접촉할 때 mm나 도 단위의 차이를 가리는 능력이 조작 policy에 필요하다고 보고, 이 판단을 직접 학습시키는 evaluative 목표를 시험함.

**어떻게 푸나**

AAPT(Action Assessment Pre-Training)는 VLM에 장면 RGB(선택적으로 depth)와 텍스트로 적은 grasp 후보 하나(6-DoF pose와 gripper 폭)를 넣음. VLM은 접촉 기하를 서술한 짧은 trace를 먼저 쓰고, 이어서 0에서 1 사이의 성공 가능성 점수를 냄. 후보는 실제 장면 grasp 데이터셋인 HouseCat6D와 GraspNet-1Billion의 성공 grasp 주변에서 만들고, 정답 점수는 가장 가까운 성공 grasp까지의 회전·이동 거리로 매김. 그래서 아깝게 빗나간 후보와 물체를 완전히 놓친 후보가 서로 다른 점수를 받음. 1단계 SFT로 점수를 맞추고, 2단계 GRPO에서는 정답 점수가 서로 가까운 후보 4개를 묶고, 모델이 매긴 순서가 정답 순서와 맞으면 reward를 주어 순위를 다듬음. 학습이 끝나면 후보 입력과 trace·점수 출력 형식은 버리고 backbone 가중치만 VLA policy 초기화에 씀.

**결과**

- LIBERO-Plus(LIBERO로 학습한 policy를 카메라·조명·센서 noise 등 7가지 교란 아래서 추가 학습 없이 평가)에서 같은 후보·입력·seed로 맞춘 비교를 함. 성공률은 사전학습 없음 87.0%, 시뮬레이터 충돌·안정성 이진 결과 예측 87.5%, 등급 점수 SFT 88.1%, AAPT 88.8% 순으로 오름. 각 단계의 증가는 seed 3개에서 모두 양수임.
- 2단계 GRPO 대신 같은 GPU 시간만큼 SFT를 더 하면 88.2%, 순위 항을 뺀 GRPO는 88.3%에 그침. trace와 점수를 다른 후보의 것과 짝을 섞어 학습하면 82.6%로 사전학습 없을 때보다 낮아짐. embodied VQA 사전학습(Robo2VLM 86.4%, VQASynth 87.3%)은 이득이 거의 없음.
- CALVIN ABC→D(처음 보는 환경에서 연속 지시 5개 중 평균 몇 개를 완수하는지)에서 ACoT-VLA의 평균 길이가 4.36에서 4.54로 오름. MLP decoder만 붙인 VLM4VLA에서는 LIBERO 평균 성공률이 71.1%에서 78.2%로 오르고, LIBERO-Long은 44.4%에서 60.8%로 가장 많이 오름.
- LIBERO 데모를 10%만 쓰면 LIBERO-Plus 성공률이 기존 초기화 63.1%에서 AAPT 초기화 70.0%로 오름. 데모 절반으로 학습한 AAPT(87.2%)가 전체 데모로 학습한 기존 초기화(87.0%)보다 높음.

**한계**

실험은 모두 시뮬레이션이며 실로봇 결과와 코드 공개 주소는 본문에 없음. 평가 학습에는 parallel-jaw grasp, 물체 mesh, 주석된 성공 grasp가 필요하고, 주석에 빠진 성공 grasp는 낮은 점수를 받음. trace·점수 섞기와 추가 policy 학습 대조 실험은 seed 1개 결과이고, 평가 split은 장면만 분리하고 물체는 겹침.

**누리랩 연구와의 연결**

- VLA backbone 초기화만 바꾸는 방법이라 VLA 연구에서 바로 비교 대상이 됨. 성공 경계 근처의 grasp 후보를 등급으로 가리는 학습은 failure detection에서 아깝게 실패한 action을 가려내는 문제와 형태가 같음.
- 시뮬레이터 결과 대신 기하 거리로 만든 등급 target과 trace·점수 정렬 대조 실험 설계는 test-time action 검증기나 reward model을 학습할 때 참고할 수 있음.

*대표 그림: 측정 결과가 아니라 사전학습 목표 세 가지를 비교한 개념도임. Descriptive는 장면 서술 문장을, Predictive는 다음 관측이나 다음 action을 내고, Evaluative는 후보 action을 추가로 받아 물리적 성공 가능성 점수를 내는 구조로 그려져 있음.*

---

### 6. LEAF: Do Agent-as-Policy Robots Notice and Fix Their Own Failures? (78점)

[arXiv](https://arxiv.org/abs/2611.36670) · [PDF](https://arxiv.org/pdf/2611.36670) · [alphaXiv](https://www.alphaxiv.org/abs/2611.36670) · [프로젝트 페이지](https://peter-cuhk.github.io/LEAF/)

- **저자**: Yuxiang Xie, Chenyu Zhang, Ho-Jui Fang, Enqiao Lu, Yu-Chiao Huang, Xuanting Ding, Jiaxin Fang, Junqi Jing 외 4명
- **분야**: Embodied AI · robotics relevance 9/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> 범용 multimodal agent가 로봇을 직접 움직일 때 자기 실패를 알아채고 고치는지 재는 시뮬레이션 benchmark LEAF를 만듦. 실패의 숨은 원인을 알려 주면 Opus 5.5의 복구 성공률이 43%에서 93%로 올라, 원인 진단이 주된 병목임을 보임.

**무슨 문제인가**

범용 multimodal agent가 카메라 영상을 보고 도구 호출로 로봇을 직접 움직이는 agent-as-policy 방식이 늘고 있음. 기존 benchmark는 episode 성공률만 보고하므로, 실수 없이 성공한 경우와 중간에 실수를 고쳐 성공한 경우가 구분되지 않음. 복구 benchmark는 미리 기록한 실패 상태에서 시작하므로, policy가 스스로 실수하고 알아채고 원인을 찾는 단계를 건너뜀. 여러 번 시도한 성공률은 다시 뽑기만으로도 오를 수 있어서, 실패에서 배운 결과인지 시도 횟수 덕인지 가릴 수 없음.

**어떻게 푸나**

LEAF(Learning From Failure Benchmark)는 LIBERO 장면 위에 만든 Franka 조작 과제 40개로 이루어짐. 과제마다 겉모습만으로는 알기 어렵고 접촉해야 드러나는 숨은 원인(trap)을 넣어, 처음 전략을 그대로 반복하면 계속 실패하게 만듦. 34개 과제는 원인 하나씩을 다루며 실행 오프셋(L1), 흐트러진 상태 복원(L2), 불가능한 전략(L3), 형상 오판(L4), 물리 오판(L5)으로 나뉨. 나머지 6개(L6)는 trap 여러 개를 단계별로 이어 붙인 긴 과제임. agent는 MCP(Model Context Protocol) 도구로 RGB 영상 두 장과 로봇 상태를 받고, 말단 목표 위치와 gripper 명령을 내보냄. 평가기는 trap 발동과 subgoal 달성·되돌림을 기록해 각 실행을 실수 없는 성공, 시도 안 복구, 시도 간 복구, 실패로 나눔. 최대 세 번 시도하며, 대화 기록을 유지한 재시도를 새 agent로 시작한 memory-free 재시도와 짝지어 비교함.

**결과**

- 첫 시도 성공률(A1)은 GPT-6 Astra 50.0%, Opus 5.5 47.5%로 가장 높고, 세 번 안 성공률(A3)은 각각 86.7%, 82.5%임. 두 모델도 형상 오판(L4)에서는 A1이 20%임. 성공 trajectory로 fine-tuning한 VLA·WAM 4종(π0.5, DM0.5-MEM, FastWAM, OpenWAM-α)의 A1은 최대 16.1%임.
- 같은 실패한 첫 시도에서 새 agent를 다시 시작하며 주는 정보를 늘림. 숨은 원인을 알려 주면 복구 성공률이 Opus 5.5는 43%에서 93%로, GPT-6 Astra는 29%에서 71%로 오름. 원인만 알려 줘도, 고치는 방법까지 알려 준 경우에 오르는 성공률의 대부분을 얻음.
- 대화 기록을 유지한 재시도의 A3는 memory-free 재시도보다 GPT-6 Astra에서 24.5퍼센트포인트, Opus 5.5에서 21.6퍼센트포인트 높음. 투명 뚜껑처럼 눈에 덜 띄는 실패에서는 실패한 시도의 85%에서 agent가 성공했다고 잘못 보고함.
- LEAF-Lite(위 관찰을 prompt 규칙으로만 정리한 robot harness)는 GPT-6.1-Sol 모델 기준 A1 52.5%, A3 90.0%이고 run당 token은 3.5M임. harness 없는 baseline은 47.5%, 75.0%, 5.0M이고, 기존 robot agent harness 중 가장 나은 RPent의 A3는 84.2%임. RPent와의 A3 차이는 보정 전 McNemar p=0.0391이며 과제 안 상관은 반영하지 않음.

**한계**

모든 실험이 MuJoCo 시뮬레이션의 단일 팔·평행 gripper 탁상 조작이고 실로봇 결과는 없음. agent 방식은 episode당 수백만 token을 쓰고 지연이 커서, 빠른 반응이 필요한 과제에는 쓰기 어렵다고 저자가 밝힘. VLA·WAM은 성공 trajectory로만 fine-tuning함. 실패 trajectory를 결과 태그와 함께 넣으면 held-out A3가 오히려 내려가서, 실패 데이터로 policy를 학습하는 방법은 보이지 않음.

**누리랩 연구와의 연결**

- 실패 탐지, 원인 진단, 복구 실행을 나눠 재는 평가 틀과 실패·복구 replay 645만 step(agent 추론 기록 포함)을 공개함. failure detection·recovery 방법을 같은 도구와 memory-free 대조 조건에서 비교하는 데 쓸 수 있음.
- agent가 이상을 보고도 정상으로 해석해 성공을 주장한다는 결과는, 작은 되돌릴 수 있는 동작(probe)으로 가설을 확인하는 active perception·counterfactual reasoning 연구의 실험 대상이 됨.

*대표 그림: 측정 결과가 아니라 과제 예시를 그린 그림임. 열쇠를 90도 돌려 자물쇠를 여는 시뮬레이션 과제에서, 막힌 시계 방향 회전을 그대로 반복해 실패하는 경우와 반시계 방향으로 바꿔 빗장이 들어가는 경우를 가운데 줄과 아래 줄에 프레임 세 장씩 보여 줌. 맨 위 줄은 첫 시도에서 시계 방향 회전 뒤에도 빗장이 나와 있는 장면임.*

---

### 7. Reinforcement Learning for VLAs Requires Updating Only a Single Layer (78점)

[arXiv](https://arxiv.org/abs/2611.37735) · [PDF](https://arxiv.org/pdf/2611.37735) · [alphaXiv](https://www.alphaxiv.org/abs/2611.37735) (요약 있음)

- **저자**: Yueru Jia, Perry Dong, Dorsa Sadigh, Chelsea Finn, Shanghang Zhang
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> VLA를 online RL로 fine-tuning할 때 π0.5의 transformer block 하나만 학습하고 나머지를 고정해도 전체 fine-tuning과 비슷한 성능이 나옴을 보임. 학습하는 파라미터는 VLA의 약 0.98%이고, 실로봇 정밀 조작 과제 3개에서 전체 fine-tuning과 같이 과제마다 30회 중 30회 성공함.

**무슨 문제인가**

VLA를 supervised fine-tuning할 때 일부 layer만 학습해도 된다는 연구는 있었지만, online RL에서 VLA를 얼마나 열어 두어야 하는지는 알려지지 않았음. behavior cloning은 고정된 demonstration을 맞추는 반면, online RL에서는 policy가 바뀌면 다음에 모이는 데이터도 바뀜. 학습 대상 분포가 계속 움직이므로 supervised 설정의 결론을 그대로 가져올 수 없음. VLA 전체를 RL로 갱신하면 약 24억 개 파라미터에 대해 gradient와 optimizer state를 유지해야 함.

**어떻게 푸나**

실험 틀은 기존 online off-policy RL 방법인 EXPO-FT(VLA 출력을 edit policy가 고치고 critic이 고르는 방법)임. VLA는 카메라 이미지, 언어 지시, 로봇 상태를 받아 action chunk 후보를 냄. edit policy가 이 후보를 Q-value가 높은 쪽으로 고치고, critic이 원래 후보와 고친 후보 중 실행할 행동을 고름. 실행 결과는 replay buffer에 쌓이고, VLA는 여기서 뽑은 행동을 flow matching 목적함수로 따라 배우며 critic과 edit policy도 함께 학습됨. 저자들은 이 구조에서 π0.5의 Gemma backbone 18개 block과 action expert 18개 block 중 하나만 골라 run 내내 갱신하고, visual encoder·embedding·출력층을 포함한 나머지 VLA 파라미터는 모두 고정함. block 36개를 하나씩 바꿔 가며 비교하고, 고른 block 안에서도 attention, FFN, AdaRMS(timestep에 따라 값이 바뀌는 정규화층)만 따로 학습하는 ablation을 함.

**결과**

- LIBERO-90(시뮬레이션 조작 과제 90개 모음) 중 초기 성공률 40~60%인 과제 5개에서 demonstration 없이 online RL을 함. action expert의 L14 block(0부터 셈)만 학습해도 5개 과제 모두 최종 성공률이 전체 fine-tuning과 비슷했고, 과제 2, 28, 29에서는 더 높았음.
- 어느 block을 고르는지에 따라 차이가 남. 과제 79에서 action expert block별 최종 성공률은 88.00~95.33%에 모였지만, Gemma block별 최종 성공률은 48.67~92.89%로 넓게 퍼짐. action expert의 L13~L16 block이 모두 비슷한 성능을 냄.
- L14 block 안에서 일부만 학습해도 됨. 과제 28에서 attention만, FFN만, AdaRMS만 학습한 세 경우의 최종 성공률이 99.11~99.78%였고, 과제 60에서는 block 전체 학습과의 차이가 3.56퍼센트포인트 안에 들었음.
- Franka 로봇의 정밀 조작 과제 3개(가위 집어 상자에 넣기, 나사를 너트에 넣기, 칼로 상자 테이프 자르기)에서 과제당 30회 평가함. L14 block 학습과 전체 fine-tuning 모두 평균 성공률 100%로, 시작점인 SFT policy의 53.33%보다 높았음. VLA를 고정하고 입력 noise만 RL로 고르는 DSRL은 77.78%, RL Token은 82.22%였음.

**한계**

LIBERO에서 L14가 전체 fine-tuning과 비슷하다는 비교는 그림으로만 제시되어 과제별 정확한 수치는 본문에서 확인 불가이고, 저자들이 쟀다고 적은 학습 시간·메모리 수치도 본문에서 확인 불가임. 학습할 block은 시뮬레이션 결과를 보고 골랐고, 결과는 edit policy와 critic이 함께 학습되는 EXPO-FT 안에서만 확인됨. 실로봇 실험은 과제 3개이고 학습 중 사람이 교정 행동을 넣음.

**누리랩 연구와의 연결**

- online RL로 VLA를 적응시킬 때 학습 대상을 action expert 후반 block 하나로 줄여도 된다는 결과임. 실로봇 RL이나 test-time adaptation 실험에서 계산량을 줄이는 기본 설정으로 쓸 수 있음.
- block 하나만 바꿔도 뒤쪽 고정 layer에서 action query의 attention이 언어 token에서 action token 쪽으로 옮겨 간다는 분석이 있음. VLA 내부 attention 변화로 failure를 진단하려는 연구에서 비교 자료로 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림이고, 왼쪽은 VLA·edit policy·critic·replay buffer로 이루어진 online RL 흐름임. 가운데는 action expert의 Block k 하나만 학습하는 구조, 오른쪽은 그 block 안의 Attention·FFN·AdaRMS 구성임.*

---

### 8. Peeled Depth as a Unified Action Interface for Dexterous World Models (74점)

[arXiv](https://arxiv.org/abs/2611.36535) · [PDF](https://arxiv.org/pdf/2611.36535) · [alphaXiv](https://www.alphaxiv.org/abs/2611.36535)

- **저자**: Alara Dirik, Rolandos Alexandros Potamias, Stefanos Zafeiriou
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 76점
- **읽은 원문**: PDF 전문

> 손 궤적만 받던 dexterous world model을 손 궤적, 물체 6-DoF 궤적, 둘 다 중 무엇을 줘도 egocentric 영상을 만드는 모델 하나로 묶음. 물체 궤적만 줄 때 HOT3D 물체 자세 오차(ADD-S)가 Wan-Move의 25.00cm에서 2.66cm로 내림.

**무슨 문제인가**

기존 dexterous world model은 첫 프레임, 카메라 궤적, 양손의 프레임별 3D 자세를 받아 손-물체 상호작용(HOI) 영상을 만듦. 손 궤적은 매 프레임 모든 관절을 지정해야 하고 특정 손 모델에 묶여 있어 만들기 어려움. 계획 단계에서는 물체가 어떻게 움직여야 하는지를 명령하는 편이 자연스럽지만, 물체 궤적 조건 영상 생성기는 주로 외부 시점과 2D track을 쓰고 손에 가려지는 상황에서 실패함. 또 일반 depth로 행동을 렌더링하면 광선마다 가장 가까운 표면만 남아 가려진 손가락과 쥔 물체가 control에서 사라짐.

**어떻게 푸나**

HOIWorld는 장면, 카메라, 행동을 3채널 control video 하나로 렌더링해 사전학습된 depth-control 영상 모델(Wan2.2-Fun-A14B-Control)에 넣음. 먼저 첫 프레임 하나를 Pi3X로 3D point cloud로 올리고 손 부분을 지운 뒤, 목표 카메라 궤적을 따라 grayscale depth로 다시 렌더링함. 그래서 카메라 움직임은 장면의 겉보기 움직임으로 들어가고, 첫 프레임에서 안 보이던 영역은 빈칸으로 남음. 그 위에 조종 대상인 손 mesh(MANO)나 물체 mesh를 peeled depth로 겹침. peeled depth는 픽셀마다 카메라 광선이 mesh와 만나는 점을 최대 12개까지 기록해 색으로 합성한 것이라, 가려진 손가락과 쥔 물체의 뒷면이 control에 남음. 어떤 mesh를 peel하느냐만으로 손 조종, 물체 조종, 손과 물체 동시 조종이 정해지고 task identifier나 행동별 encoder는 없음. 구조 변경은 action-biased attention 하나임: 같은 raycast로 얻은 조종 대상 mask를 써서, 모델이 채워야 할 token이 조종 대상 token을 더 보도록 attention logit에 학습 가능한 bias를 더함. 출력은 832×480, 16fps, 49 frame 영상이고 HOT3D만으로 LoRA fine-tuning함.

**결과**

- 손 조종은 HOT3D(Aria 헤드셋으로 찍은 egocentric 손-물체 데이터셋)에서 저자가 직접 나눈 test split으로 평가함. 가장 강한 dexterous world model인 EgoSIM 대비 PSNR이 15.33에서 19.01dB로 오름. 카메라 회전 오차(RRE)는 81.6도에서 26.6도로 내림. 손 관절 오차(MPJPE)는 14.26mm로 EgoHOI의 16.24mm보다 낮음. zero-shot EgoDex(학습에 안 쓴 egocentric 손 조작 영상 데이터셋)에서도 모든 지표에서 가장 좋음.
- 물체 조종, HOT3D: ADD-S가 Wan-Move 25.00cm, 같은 backbone에 일반 depth만 준 Fun-Ctrl* 5.83cm, HOIWorld 2.66cm임. zero-shot OakInk2에서는 19.79cm, 5.46cm 대비 2.10cm임. 물체 자세는 자세 추정기 FoundationPose로 재므로, 실제 영상에서 잰 오차 2.10cm가 측정 하한임.
- HOT3D 구성 요소 ablation: 일반 depth control에 peeled layer를 더하면 MPJPE가 37.92에서 17.99mm로, ADD-S가 5.83에서 3.43cm로 내림. attention bias를 더하면 PSNR이 17.19에서 19.01dB로 오르고 ADD-S가 2.66cm로 내림.
- Do as I Do 파이프라인으로 22-DoF Sharpa Wave 손에 retargeting해 MuJoCo에서 실행함(OakInk2, zero-shot). 물체 조종 rollout에서 복원한 손 동작으로 실행한 성공률은 77%이고, 같은 조건에서 실제 영상을 쓰면 80%임. 손과 물체를 모두 영상에서 복원하면 68~72% 대 74%임.

**한계**

장면은 첫 프레임 하나로만 복원하므로, 모든 프레임으로 복원한 oracle보다 카메라 회전 오차가 큼(ablation 설정에서 26.2도 대 20.5도). 손과 물체 mesh를 알아야 하고 강체 물체만 다루며, 학습 데이터는 물체 종류가 적은 실험실 환경의 HOT3D뿐임. retargeting은 MuJoCo 실행 그림만 제시되고 실제 로봇 하드웨어 실행 결과와 코드 공개 여부는 본문에서 확인 불가임.

**누리랩 연구와의 연결**

- world model 행동 입력을 손 관절 대신 물체 6-DoF 궤적으로 줄 수 있어, 물체 궤적을 먼저 계획하고 그 결과를 영상 rollout으로 확인하는 test-time planning과 counterfactual 질의에 쓸 수 있음.
- 가려진 표면을 multi-hit raycast로 control에 남기는 방식은 dexterous manipulation용 world model에 3D 행동 정보를 조건으로 넣을 때 비교 기준으로 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 왼쪽 (a)는 첫 프레임을 Pi3X로 point cloud로 바꿔 카메라 궤적을 따라 depth layer로 렌더링하고, 그 위에 손이나 물체 mesh의 다층 hit map(peeled depth layer)을 겹치는 과정을 보여 줌. 오른쪽 (b)는 이 control video와 목표 영상을 VAE latent로 바꿔 채널로 이어 붙이고, LoRA로 학습하는 Video DiT 안에서 action mask로 scene token이 action token을 더 보게 하는 구조를 보여 줌.*

---

### 9. Simple Flow Gradient: Fine-Tuning Flow Policies with the Direct Q-Gradient (74점)

[arXiv](https://arxiv.org/abs/2611.37096) · [PDF](https://arxiv.org/pdf/2611.37096) · [alphaXiv](https://www.alphaxiv.org/abs/2611.37096) · [코드](https://github.com/hxzanyh/sfg)

- **저자**: Jiahong Tang, Jiaju He, Zhiyuan Yang, Ruyang Han, Jiahao Cui, Haiyue Zhu
- **분야**: RL · robotics relevance 8/10 · 1차 스크리닝 74점
- **읽은 원문**: PDF 전문

> pretrained flow policy를 critic의 Q-gradient로 anchor 없이 직접 fine-tuning하고, episode마다 생성 action의 변화량에만 상한을 둠. Robomimic과 Franka-Kitchen 7개 과제 평균 task completion score가 0.98로, 가장 높은 baseline(MVP)의 0.93보다 높음.

**무슨 문제인가**

imitation learning으로 학습한 diffusion·flow policy는 배포에 필요한 신뢰도에 못 미치는 경우가 많아 RL로 보완할 필요가 있음. off-policy actor-critic을 generative policy에 쓸 때는 두 가지 우려가 있었음. 하나는 sampling chain을 거쳐 critic gradient를 역전파하면 불안정할 수 있다는 것임. 다른 하나는 anchor(생성 action을 demonstration이나 pretrained policy 쪽으로 당기는 loss 항)가 없으면 policy가 critic 오차를 이용한다는 것임. 그래서 기존 방법은 frozen policy의 noise나 출력을 고치거나, one-step actor로 distillation하거나, behavior cloning 항 같은 anchor를 유지함. anchor 없이 critic gradient만 쓰는 가장 단순한 update가 왜 실패하는지는 따로 분석되지 않았음.

**어떻게 푸나**

저자는 먼저 sampling chain이 없는 one-step MeanFlow policy로 실패 원인을 분석함. MeanFlow policy는 state와 Gaussian noise를 받아 network 한 번 평가로 H개 action의 chunk를 내는 flow 모델임. tool hang(Robomimic의 긴 다단계 정밀 삽입 과제)에서 고정된 critic의 gradient 방향으로 parameter norm의 0.01%만 움직여도 성공률이 절반으로 내려감. 그래서 update 크기를 parameter 거리 대신 functional step으로 잼: 고정된 state·noise 묶음(probe bank)에서 생성 action chunk가 바뀐 양의 root-mean-square임. SFG(Simple Flow Gradient)는 actor 사본 두 개를 둠. episode 동안 proposal actor가 데이터를 모으며 매 step direct Q-gradient로 갱신되고, committed actor는 기준으로 고정됨. episode가 끝나면 누적 변화량에 0과 1 사이 배율을 곱해 committed actor 대비 functional step이 δ=0.01을 넘지 않게 줄인 뒤, 그 결과를 새 committed actor로 삼음. 기준이 episode마다 옮겨 가므로 pretrained policy 근처에 머물라는 제약은 없음. critic과 replay는 RLPD(배치 절반은 demonstration, 절반은 online 데이터로 채우는 off-policy RL 방법)를 그대로 쓰고, actor loss에는 anchor 항이 없음.

**결과**

- Robomimic(시뮬레이션 조작 과제 모음) 4개와 Franka-Kitchen(주방 하위 과제 4개를 차례로 하는 시뮬레이션 과제) 3개를 1.4M environment step 동안 학습함. 7개 과제 평균 task completion score가 SFG 0.98, one-step 생성기를 데이터 anchor와 함께 학습하는 MVP 0.93, policy 전체를 fine-tuning하는 OGPO+CA 0.91임. score 0.8에 처음 닿는 평균 step은 SFG 0.21M, 가장 빠른 baseline OGPO+CA 0.56M임.
- 시작 policy를 맞춘 비교에서도 차이가 유지됨. OGPO+CA와 같은 10-step flow policy를 one-step으로 distillation해 SFG를 돌리면 최종 score 0.94, 0.8 도달 0.47M임. OGPO+CA는 0.91, 0.56M임.
- tool hang에서 처음 0.3M step 평균 성공률이 상한을 둘 때 0.70, 상한이 없을 때 0.00임. 최종 성공률은 0.91과 0.90으로 비슷함. 상한의 효과는 학습 초반 성능 유지에서 주로 나타남.
- point cloud 입력의 dexterous manipulation 과제 4개(DexArt bucket, Adroit door·pen·relocate)에서 평균 성공률이 pretrained policy의 58%에서 78%로 오름. 모든 실험은 시뮬레이션이고, 평균은 4 seed임.

**한계**

실로봇 실험이 없음. 양팔 운반 과제 transport에서 one-step SFG는 시작 성공률 5%에서 끝까지 0%였고, 3-step flow policy로 바꾸면 54%에서 81%로 오르지만 OGPO+CA의 87%보다 낮음. ablation은 3개 과제뿐이고 δ=0.01은 조정을 거쳐 고른 고정값이며, 상한이 critic 오차 이용을 막는지는 실험으로 분리되지 않았음.

**누리랩 연구와의 연결**

- π0 같은 flow 기반 VLA의 action head를 RL로 fine-tuning할 때, anchor 대신 생성 action 변화량을 episode마다 제한하는 방식을 그대로 시험해 볼 수 있음. functional step은 forward pass만으로 재므로 density가 없는 policy에도 쓸 수 있음.
- fine-tuning 초반에 pretrained 성능이 0으로 내려가는 현상을 측정하고 막는 도구로 쓸 수 있음. 실로봇 RL에서 초반 실패 episode를 줄이는 문제와 직접 이어짐.

---

### 10. The Right Kind of Wrong: Counterfactual Data for Reward Learning in Manipulation (72점)

[arXiv](https://arxiv.org/abs/2611.36563) · [PDF](https://arxiv.org/pdf/2611.36563) · [alphaXiv](https://www.alphaxiv.org/abs/2611.36563) · [프로젝트 페이지](https://rightkindofwrong.github.io)

- **저자**: Gokul Kannan Thiruvenkadam, Vishal M. Patel, Homanga Bharadhwaj
- **분야**: RL · robotics relevance 9/10 · 1차 스크리닝 74점
- **읽은 원문**: PDF 전문

> 로봇 reward model을 보강할 실패 데이터를 어디서 모을지, 실패 데이터 출처 네 가지를 같은 조건에서 비교함. 실로봇 RL 3개 과제 평균 성공률이 기본 reward의 40%에서 출처에 따라 60~73.3%로 오르고, 사람이 로봇 팔을 끌어 시연한 가장 비싼 출처가 가장 높음.

**무슨 문제인가**

RL로 robot policy를 imitation learning 이상으로 개선하려면 진행 정도와 실패를 구분하는 reward가 필요함. 학습형 reward model은 주로 DROID 같은 대규모 데이터로 학습하는데, 이 데이터는 대부분 성공 시연이라 실패 예시가 거의 없음. 실제 로봇에서 실패를 모으는 일은 비싸고, 성공 영상을 거꾸로 돌리는 식의 합성 실패는 싸지만 로봇이 실제로 저지르는 실패와 차이가 있음. 그래서 수집 예산이 정해져 있을 때 어떤 출처의 실패 데이터(논문은 counterfactual data라고 부름)에 투자할지가 실제로 정해야 할 문제가 됨.

**어떻게 푸나**

새 방법을 제안하지 않고 과제와 reward model과 RL 설정을 고정한 채 실패 데이터의 출처와 양만 바꾸는 비교 실험을 설계함. Franka 팔 하나로 탁상 조작 과제 5개(숟가락 옮기기, 테이프 옮기기, 냄비 뚜껑 열기, 컵 내용물 붓기, 컵 쌓기)에서 네 출처의 실패를 모음. 출처는 사람이 로봇 팔을 손으로 끌어 실패를 시연한 KT(kinesthetic teaching), π0-DROID를 그대로 돌린 rollout, 사람이 손으로 실패를 연기한 영상, 실제 장면을 시뮬레이터로 옮겨 성공 궤적을 스크립트로 변형한 R2S(real2sim)임. 출처별 데이터로 Robometer-4B(영상 frame을 받아 0~1 진행도를 내는 reward model)를 LoRA로 adaptation하고, 영상 frame을 GPT-4o에 넣어 진행도를 매기게 하는 GVL에는 few-shot 예시로 넣음. adaptation한 reward로 DSRL(고정된 π0의 입력 noise만 RL로 학습하는 방법)을 돌려 실로봇 성공률을 잼. 따로 π0.5와 MolmoAct2 rollout 250개에 사람이 점수를 단 offline benchmark에서 궤적 순위 상관(Kendall τ)과 성공 판별 ROC-AUC도 잼.

**결과**

- 실로봇 3개 과제(뚜껑 열기, 붓기, 컵 쌓기)에서 조건마다 20회 평가한 평균 성공률이 기본 Robometer 40%에서 KT 73.3%, rollout 66.7%, 사람 영상 60%, R2S 60%로 오름. zero-shot π0는 35%임.
- 컵 쌓기에서 기본 Robometer는 컵이 움직이기 전부터 진행도를 0.5 근처로 예측함. 이 reward로 RL하면 성공률이 zero-shot의 45%에서 5%로 내려가고, KT로 adaptation한 reward는 70%임.
- offline benchmark에서 데이터를 늘리면 항상 좋아지지는 않음. rollout은 과제당 10개일 때 KT 5개와 비슷하지만 20개에서는 adaptation하지 않은 모델보다 나빠지고, R2S는 10개까지 오르다 25~30개에서 기본 모델 아래로 내려감.
- RL을 돌린 reward와 과제 조합 15개에서 offline 점수와 RL 성공률의 상관계수는 Kendall τ 점수와 0.40(p=0.139), ROC-AUC와 0.24(p=0.391)로 낮음. GVL은 어떤 출처를 few-shot으로 넣어도 offline 점수가 거의 바뀌지 않음.

**한계**

실로봇 1대와 탁상 과제 5개(RL은 3개)뿐이고 조건마다 20회 평가라, 출처 간 성공률 차이가 통계적으로 분명한지는 본문에서 확인 불가함. 학습형 reward model은 사전학습이 잘 된 Robometer 하나뿐이고, scaling 실험은 데이터가 늘면 학습 step도 함께 늘어 두 효과를 가르지 못함. RL에 쓴 checkpoint의 데이터 규모를 offline benchmark로 골랐으므로 benchmark가 선택 과정에서 완전히 분리되지는 않음.

**누리랩 연구와의 연결**

- 실패 데이터의 출처와 양이 reward의 실패 판별에 주는 영향을 실로봇 RL까지 이어 잰 결과라, failure detection 모델이나 progress reward를 학습할 때 어떤 실패 데이터를 모을지 정하는 근거로 쓸 수 있음.
- 성공 궤적 하나를 7가지 방식으로 변형해 시뮬레이터에서 실패를 자동 생성하는 R2S 절차는 counterfactual 실패 생성 파이프라인의 출발점으로 재사용할 수 있음.

*대표 그림: 측정 결과와 방법 구조를 함께 담은 개요 그림으로, 위에 실로봇 과제 5개(Spoon, Remove lid, Stack Cups, Tape, Pour) 장면이 있음. 왼쪽은 실패 데이터 출처 4개(Kinesthetic teaching, Rollout, Human, Real2Sim)의 예시 frame이고, 오른쪽 위는 RL 평균 성공률 막대그래프, 아래는 Robometer와 GVL의 출처별 reward quality τ 분포임.*

---

### 11. MXI-ReTac: When to Intervene and How to Correct in Contact-Rich Visuotactile Manipulation (72점)

[arXiv](https://arxiv.org/abs/2611.37034) · [PDF](https://arxiv.org/pdf/2611.37034) · [alphaXiv](https://www.alphaxiv.org/abs/2611.37034)

- **저자**: Wen Xiao, Shihao Zhou, Jian Qiao, Wenyuan Sheng, Feng Yan, Jialong Peng, Yuxin Liu, Haozheng Wang 외 2명
- **분야**: Manipulation · robotics relevance 9/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> action chunk를 실행하는 도중에 촉각으로 언제, 얼마나 고칠지를 정하는 visuotactile policy ReTac을 제안함. UniVTAC 6개 과제 평균 성공률이 고정 주기 보정을 쓰는 baseline의 80.2%에서 87.8%로 오름.

**무슨 문제인가**

VLA는 여러 step의 action chunk를 한 번에 만들고 chunk 안에서는 관측을 보지 않고 실행함. 그래서 접촉 시작, 미끄러짐, 걸림처럼 계획 호출 사이에 생기는 일이 진행 중인 행동에 바로 반영되지 않음. 기존 촉각 residual 보정은 정해진 주기와 고정 gain으로 고치거나, online RL 또는 사람이 따로 모은 recovery 데이터가 필요함. 저자 실험에서 보정 주기를 5 step에서 2 step으로 줄이면 열쇠 뽑기 성공률은 85.0%에서 100.0%로 오르지만 튜브 삽입은 90.0%에서 80.0%로 내려감. 즉 언제 고칠지가 과제와 단계마다 달라서 하나의 고정 설정으로는 맞출 수 없음.

**어떻게 푸나**

기반 policy는 π0.5의 flow-matching action chunk에 기존 visuotactile policy인 SimpleTouch의 고정 촉각 encoder와 촉각 history cross-attention을 붙인 것임. 어떻게 고칠지는 RD(Replanning-Disagreement Distillation)로 학습함. RD는 시점 t0의 계획과, 5 step 뒤 demonstration 관측에서 다시 만든 계획이 겹치는 5 step 구간의 action 차이를 정답 residual로 씀. 두 계획은 같은 초기 noise를 써서 sampling 차이를 없앰. 작은 보정 head는 현재 촉각, 촉각과 관절 상태의 변화량, 남은 계획을 입력으로 받아 다음 5 step의 action residual을 출력함. 언제 고칠지는 AVE(Action Validity Expert)가 두 단계에서 정함. Plan AVE는 시각과 촉각의 신뢰도를 추정해 action query의 attention에 log 가중치를 bias로 더함. Exec AVE는 5 step마다 촉각 예측 오차와 움직임 상태를 입력으로 받음. 출력은 KEEP, CORRECT, REPLAN 중 하나의 동작과 0에서 1.5 사이의 residual gain임. 기반 policy, 보정 head, AVE를 차례로 학습하며 모두 offline demonstration만 쓰고 reward나 recovery label은 쓰지 않음.

**결과**

- UniVTAC(시뮬레이션 visuotactile 조작 과제 6개: 구멍 삽입, 튜브 삽입, 병·캔 들기, 열쇠 뽑기, 병 선반에 놓기)에서 과제당 100회 평가함. TSB는 촉각 history와 PPO로 학습한 고정 주기 residual head를 단 baseline임. 평균 성공률이 TSB 80.2%, SimpleTouch 77.3%에서 ReTac 87.8%로 오름. TSB의 head를 RD로만 바꿔도 85.0%이고, AVE까지 더하면 87.8%임.
- 보정 주기와 gain을 고정한 TSB + RD의 모든 설정(주기 1~5 step, gain 0.5~1.5)이 평균 79.8%에서 85.2% 사이였고, 어느 것도 adaptive ReTac 87.8%보다 높지 않음.
- target 로봇에서 fine-tuning 없이 그대로 옮긴 zero-shot 실험임. Franka에서 UR5e로 옮길 때 평균 성공률이 TSB 51.0%, SimpleTouch 46.5%에서 ReTac 66.0%로 오름. Panda gripper에서 Allegro hand로 옮길 때는 평균 성공률이 TSB 73.5%, ReTac 77.7%임.
- UMI gripper를 단 양팔 로봇의 실제 과제 4개(원통 잡기, 감자칩을 부수지 않고 상자에 옮기기, 병뚜껑 돌리기, 약 봉투 담기)를 과제당 20회 평가함. 평균 성공률이 ReTac 63.8%, 실로봇 TSB 51.3%, vision-only π0.5 43.8%임.

**한계**

실로봇 평가는 과제당 20회이고, 시뮬레이션 보조 실험도 과제당 40회라 차이 몇 퍼센트포인트는 통계적으로 확정되지 않음을 저자도 인정함. RD 정답은 offline demonstration 관측에서 다시 계획한 결과라서 closed-loop에서 실제로 벗어난 상태의 복구는 배우지 않음. REPLAN은 100 step당 0.64회만 호출되어 사실상 KEEP과 CORRECT 선택과 gain 조절만 작동함. UniVTAC 60회 비교에서 ReTac은 85.0%로, 시각과 촉각을 API로 추론하는 VLM agent GPT-6 Astra의 95.0%보다 낮음. 코드 공개 여부는 본문에서 확인 불가함.

**누리랩 연구와의 연결**

- 실행 중 계속 둘지, 고칠지, 다시 계획할지를 고르는 Exec AVE는 failure detection과 recovery를 chunk 안의 개입 결정으로 다루는 사례임. VLA의 test-time 보정 연구에서 비교 대상으로 쓸 수 있음.
- 같은 policy의 겹치는 재계획 차이를 보정 정답으로 쓰는 RD는 recovery 데이터 없이 촉각 기반 manipulation 보정을 학습하는 방법이라, 우리 tactile 조작 실험에 그대로 붙여 볼 수 있음.

*대표 그림: 실제 로봇 과제 결과 그림임. 위쪽은 촉각 없이 감자칩을 잡다가 칩이 두 조각으로 부서지는 실패 장면과 양팔로 약을 봉투에 담고 봉하는 장면이고, 아래쪽은 과제 4개에서 FastWAM, Xiaomi, π0.5, Tactile Simple Baseline, ReTac의 성공률 막대그래프임.*

---

### 12. Fewer Steps, Better Plans: Sampling Variance in Flow-Matching Navigation World Models (72점)

[arXiv](https://arxiv.org/abs/2611.36153) · [PDF](https://arxiv.org/pdf/2611.36153) · [alphaXiv](https://www.alphaxiv.org/abs/2611.36153) (요약 있음)

- **저자**: Po-Heng Chen, Maks Ovsjanikov, Leonidas Guibas, Chi-Que Pan, Ming-Hsuan Yang
- **분야**: World Model · robotics relevance 8/10 · 1차 스크리닝 74점
- **읽은 원문**: PDF 전문

> flow-matching navigation world model로 후보 경로의 순위를 매길 때 frame당 Euler step을 49회에서 2회로 줄이고 두 번 평균하면, cost의 분산이 줄어 계획 정확도가 유지되거나 오름을 보임. 작은 sub-model까지 함께 쓰면 결정 한 번에 걸리는 시간이 52.1초에서 3.39초로 줄어 15.4배 빨라짐.

**무슨 문제인가**

NWM, RAE-NWM 같은 navigation world model은 미래 frame 생성과 후보 경로 순위 매기기에 같은 backbone과 같은 다단계 ODE sampler를 씀. 그래서 계획도 생성과 같은 비용을 치름. 후보 120개를 8 step씩 frame당 49 NFE(neural function evaluation, 신경망 호출 횟수)로 평가하면 A100에서 결정 한 번에 52.1초가 걸림. 계획은 후보 사이의 상대 순위만 쓰는데, 이 용도에도 생성만큼의 모델 크기와 적분 정밀도가 필요한지는 밝혀지지 않았음.

**어떻게 푸나**

MatNWM은 feed-forward layer의 hidden unit을 앞에서부터 잘라 쓰는 방식으로 크기가 다른 sub-model 4개(M1~M4, 연산량 0.65~1.0배)를 한 모델에 넣음. 학습 step마다 이 중 하나를 골라 conditional flow matching으로 학습하고, FFN 중첩만 뺀 Monolithic 모델을 같은 조건으로 학습해 비교 기준으로 씀. 입력은 최근 frame 4장의 DINOv2 token, 평면 이동 action, 예측 horizon이고 출력은 미래 frame의 DINOv2 token임. 계획은 CEM(후보를 뽑아 cost가 낮은 것만 남기는 cross-entropy method) 한 round로, 후보 120개를 8 step 굴린 뒤 마지막 token과 목표 token의 DINO 거리가 가장 작은 3개를 평균함. 저자는 후보마다 rollout 한 번으로 얻은 noisy cost에서 최솟값을 고르면 운 좋은 noise가 뽑힌다고 보고(optimizer's curse), Euler step 수를 줄여 출력 분산을 줄임. 1 step이면 출력이 조건부 평균으로 쏠리므로 2 step rollout 두 번을 평균하는 설정(2×2 NFE)을 쓰고, 생성은 같은 checkpoint의 M4로 49 NFE를 써서 함.

**결과**

- 계획 ATE는 2초 실제 경로와의 궤적 오차이고 단위는 dataset step 크기임. 같은 M1 모델에서 Euler step을 49회에서 4회로 줄이자 ATE가 RECON(야외 주행)에서 1.37에서 1.27로, SACSoN(사람이 다니는 실내)에서 2.84에서 2.75로 내림. 같은 변화에서 SACSoN 4초 생성 FID는 19.1에서 24.7로 오르고, 2회에서는 44.7까지 오름.
- A100에서 결정 한 번 시간은 Monolithic 49 NFE의 52.1초에서 M1 2×2 NFE의 3.39초로 줄어 15.4배 빨라짐. 이 중 11.6배는 sampler 변경만으로 얻음. 이때 ATE는 RECON 1.36에서 1.24로, SACSoN 2.84에서 2.63으로 내림.
- 원인 검증으로, SACSoN에서 고른 상위 3개 후보의 cost가 새 draw에서 얼마나 나빠지는지(selection optimism)를 잼. 이 값은 cost signal의 표준편차 단위로 49 NFE에서 1.22, 2 NFE에서 0.39로 내림. 같은 계산량의 Heun·midpoint solver는 24개 비교 중 어디서도 4 NFE Euler보다 유의하게 낫지 않았음.
- SACSoN에서 학습 데이터에 맞춘 일정 속도로 직진만 하는 baseline의 ATE는 2.24이고 M1 2×2 NFE는 2.09임. Holm 보정 뒤 직선보다 유의하게 낮은 것은 2×2 NFE 설정뿐이고 49 NFE 설정은 모두 유의하지 않음.

**한계**

모든 계획 결과는 기록된 2초·4초 경로와 비교한 open-loop 평가이고, closed-loop 주행·충돌과 실로봇 실험은 없음. SCAND(보도 사회적 주행)에서는 어떤 planner도 직선 baseline(0.83)보다 낫지 않았고, Monolithic 자체가 학습 seed에 따라 ATE가 최대 0.09 달라져 작은 차이는 seed 변동 안에 있음. 3.39초는 약 0.3 Hz라 실시간 제어와 거리가 멀고, 코드와 가중치는 공개 예정이라고만 적혀 있음.

**누리랩 연구와의 연결**

- world model rollout으로 후보 action을 고르는 test-time planning에서, 생성용 sampler를 그대로 쓰지 말고 분산이 작은 sampler를 따로 골라야 한다는 근거임. 조작 과제의 world model 기반 VLA 후보 선택이나 steering에 같은 실험을 해 볼 수 있음.
- optimizer's curse를 selection optimism으로 직접 재는 방법은 world model 점수로 실패를 판정할 때 점수의 noise가 판단을 흔드는지 확인하는 데 쓸 수 있음.

*대표 그림: RECON 야외 item 하나와 SACSoN 실내 item 하나에서 context frame 4장, 2초 뒤 목표 frame, CEM 후보 120개와 설정별 선택 경로를 위에서 본 평면에 그린 그림임. 두 item 모두 M1 49 NFE 경로(ATE 2.34, 6.17)보다 2 NFE 두 번 평균 경로(1.69, 4.14)가 GT 경로 방향에 더 가까움.*

---

### 13. CarryQ: Temporal Error Compensation for Robot Action Tokenization (72점)

[arXiv](https://arxiv.org/abs/2611.35389) · [PDF](https://arxiv.org/pdf/2611.35389) · [alphaXiv](https://www.alphaxiv.org/abs/2611.35389) · [프로젝트 페이지](https://nebulis-lab.com/CarryQ/)

- **저자**: Shuaijun Liu, Feiyang You, Chenglong Zhang, Shuyang Hao, Chengyu Wu, Ningxin Su
- **분야**: VLA · robotics relevance 8/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> VLA의 연속 action을 낮은 bit의 token으로 바꿀 때, 앞 step의 반올림 오차를 다음 token 선택에 더해 주는 encoder CarryQ를 제안함. codebook, decoder, token 수를 그대로 두고 4 bit 실로봇 충전 커넥터 삽입 완료율을 6%에서 36%로 올림.

**무슨 문제인가**

action tokenizer는 보통 각 action을 가장 가까운 codeword로 따로 바꾸고(memoryless encoding), 한 step의 재구성 오차(pointwise MSE)로 평가됨. USB-C 삽입처럼 작은 이동을 여러 번 이어 가는 과제에서는 같은 작은 이동이 매번 같은 codeword로 반올림되어 오차가 같은 부호로 쌓임. 저자가 LIBERO demonstration 120개를 조사한 결과, 4 bit에서 grid 간격보다 작은 같은 방향 이동이 4~8 step 이어진 run 중 49.74%가 끝까지 같은 부호의 오차를 가짐. 큰 이동의 run에서는 이 비율이 5.70%임. pointwise MSE는 이렇게 쌓이는 누적 이동 오차를 잡지 못함.

**어떻게 푸나**

CarryQ는 sigma-delta modulation과 gradient compression에서 쓰던 error feedback을 action token 선택에 옮긴 encoder임. 입력은 policy가 낸 연속 action chunk이고, 출력은 기존 tokenizer와 같은 vocabulary의 token 열임. 각 step에서 action에 앞 step의 잔차를 더한 값을 기존 quantizer로 encode하고, 더한 값과 decode된 값의 차이를 grid 간격의 절반 안으로 clip해 다음 step으로 넘김. 그래서 앞에서 적게 표현된 만큼 다음 선택이 더 크게 가고, 지금 action은 덜 정확해져도 prefix 누적 오차는 grid 간격 수준 안에 머묾. 잔차는 chunk나 policy query마다 0으로 초기화되고, action 차원 크기의 상태 하나와 O(D) 연산만 더함. 같은 규칙을 scalar grid, K-means vector codebook, Praxis(VLA 연구용 실험 도구)의 고유 tokenizer에 적용하고, 연속 출력 policy에는 예측이 끝난 뒤 제어 직전에 넣음. 저자는 누적 오차의 제곱 T를 step별 오차 에너지 L과 서로 다른 step 오차의 내적 합 X로 나눠(T=L+X), X가 음수가 되어 L 증가를 상쇄하는 것으로 설명함.

**결과**

- LIBERO-90(시뮬레이션 조작 과제 90개 모음) 중 6개 과제의 demonstration action을 encode해 그대로 재생함. 3~7 bit 평균 재생 성공률이 scalar grid에서 66.08%에서 96.04%로, Praxis tokenizer에서 64.34%에서 95.01%로 오름. vector codebook(4~7 bit)에서는 70.13%에서 78.97%로 오름.
- 같은 scalar 재생에서 step별 command MSE는 40.0% 늘었지만, chunk 단위 누적 오차 norm은 87.31% 줄었음. 12개 추가 과제에서는 X가 양수에서 음수로 바뀌어 T가 약 98% 줄었음.
- MuJoCo의 Franka Panda에서 OpenVLA-OFT로 USB-C와 충전기 삽입을 함(과제, 방법, bit마다 120 episode). 8 bit 평균 완전 삽입 성공률이 15.42%에서 43.33%로 오름. 6 bit에서는 8.33%에서 28.33%, 4 bit에서는 2.92%에서 10.83%로 오름.
- 실제 PiPER 로봇에서 π0.5로 충전 커넥터를 멀티탭에 꽂는 과제를 구성마다 50회 시행함. 계측기로 전기 연결까지 확인한 완료율이 4 bit에서 6%에서 36%로, 6 bit에서 16%에서 42%로 오름. 양자화 없는 연속 policy의 완료율은 18%였음.

**한계**

LIBERO에서 OpenVLA-OFT를 closed-loop로 돌린 이득은 1.25~5.00퍼센트포인트에 그치고, 3개 환경 중 2개에서 95% 신뢰구간이 0을 포함함. 잔차를 만들려면 기준이 되는 연속 action이 필요하므로, token을 직접 예측하는 BAR-Smol에는 학습 label 생성에만 적용됐고 성공률 1.33%에서 7.33%의 변화도 95% 신뢰구간이 0을 포함함. 실로봇 실험은 과제 1개이고, 양자화한 CarryQ가 연속 policy보다 높은 이유는 설명하지 않았으며, 코드 공개 여부는 본문에서 확인 불가임.

**누리랩 연구와의 연결**

- policy를 다시 학습하지 않고 action encoder만 바꿔 정밀 조작 성공률을 올리는 방법임. 누리랩에서 VLA를 token 기반으로 쓰거나 action을 저bit로 압축하는 manipulation 실험에서 기본 encoder로 넣어 비교해 볼 수 있음.
- T=L+X 분해는 누적 command 오차를 step별 오차와 분리해 보는 도구임. 삽입 같은 접촉 과제의 failure detection에서 실패 원인이 action 표현 오차인지 가리는 진단에 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 문제 상황을 그린 개념도임. 같은 작은 이동 δ를 8번 요청할 때 매번 같은 codeword c로 반올림하면, decode된 누적량은 4.00Δb, 요청한 누적량은 1.25Δb로 2.75Δb(Δb는 grid 간격)가 어긋나는 모습을 그리고, 왼쪽과 아래에 시뮬레이션 로봇의 미세 정렬 장면을 붙임.*

---

### 14. RoboTrack: Point Tracking for Real-World Robotic Manipulation (68점)

[arXiv](https://arxiv.org/abs/2611.35306) · [PDF](https://arxiv.org/pdf/2611.35306) · [alphaXiv](https://www.alphaxiv.org/abs/2611.35306) · [프로젝트 페이지](https://robotrack.allen.ai) · [코드](https://github.com/allenai/robotrack)

- **저자**: Vincent Shao, Max Argus, Winson Han, Eli VanderBilt, Carissa Schoenick, Ali Farhadi, Ranjay Krishna, Zhongzheng Ren 외 1명
- **분야**: Manipulation · robotics relevance 8/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> point tracker가 실제 조작 영상에서 얼마나 틀리는지 재는 benchmark와, 시뮬레이터로 만든 조작 영상 point track 1,500만 개를 함께 내놓음. 이 데이터로 fine-tuning한 tracker는 새 benchmark에서 AJ(위치 정확도와 가림 예측을 함께 보는 지표)를 63.9에서 66.0으로 올렸고, 실로봇 피펫 과제에서 20회 중 17회 성공함.

**무슨 문제인가**

point tracker는 영상 속 임의의 점이 프레임마다 어디 있는지와 가려졌는지를 예측함. 로봇 조작에서는 demonstration 학습과 실행 중 시각 피드백에 이 궤적을 씀. 그런데 조작 영상에서는 gripper나 손이 물체를 가리고, 물체가 로봇과 함께 돌고, 카메라도 로봇과 함께 움직임. 기존 로봇용 benchmark인 RGB-Stacking(합성 블록 쌓기 영상)과 RoboTAP(실제 탁상 조작 영상)은 통제된 탁상 장면 위주여서 이런 조건을 충분히 담지 못함.

**어떻게 푸나**

먼저 RoboTrack-Bench를 만듦. DROID, MolmoAct2, EgoVerse, Ego-Exo4D에서 고른 실제 조작 영상 307개에 사람이 point track 2,522개를 달았음. 로봇 4종과 사람 손, 외부 시점(exo)과 1인칭·손목 시점(ego)을 포함하고, 움직이는 점만 고르게 해서 정지한 점 비율이 2.2%임. 다음으로 MolmoSpaces 시뮬레이터에서 Franka 팔이 물체를 집는 장면을 손목 카메라와 외부 카메라로 렌더링함. 보이는 물체 픽셀을 depth로 3D에 올려 각 body 좌표계에 저장하고, 매 프레임 다시 투영해 궤적을 얻으며 가림은 depth 비교로 정함. 배경 점을 빼고 고정된 로봇 base의 점을 움직이는 팔로 옮겨, 점 이동 거리 분포를 실제 영상과 맞춤. 이렇게 만든 RoboTrack-15M(집 300개, 영상 3,000개, track 1,500만 개)을 기존 합성 tracking 데이터인 Kubric과 반씩 섞어 10k step fine-tuning함. AllTracker에 적용한 모델이 RoboTracker, CoWTracker에 적용한 모델이 RoboTracker-Warp임.

**결과**

- 기존 tracker는 RoboTrack-Bench에서 점수가 낮아짐. 가장 강한 CoWTracker의 AJ(Average Jaccard: 위치 정확도와 가림 예측을 함께 보는 지표)는 RoboTAP 70.5, RGB-Stacking 85.5, RoboTrack-Bench 63.9임.
- RoboTrack-Bench AJ가 CoWTracker 63.9에서 RoboTracker-Warp 66.0으로 오름. 같은 recipe로 Kubric만 더 학습한 대조군은 64.8이라, RoboTrack-15M의 몫은 1.2 AJ임. DAVIS AJ는 66.1에서 65.9로 비슷하게 유지됨.
- AllTracker의 Kubric checkpoint에서 시작한 ablation에서 RoboTrack-15M을 섞으면 Kubric만 쓴 대조군보다 AJ가 5개 benchmark 모두에서 오름(RoboTrack-Bench 61.5에서 63.0). 점을 장면 전체에서 뽑은 첫 버전은 개선이 없었음.
- 실로봇(YAM 팔)에서 demonstration 1개를 보고 피펫으로 액체를 옮기는 과제를 물체 배치 20가지에서 평가함. RoboTracker 기반 정렬은 17회 성공했고, optical flow(RAFT) 기반은 5회, SAM3 마스크 중심 기반은 8회 성공함. 가림이 있는 배치 10가지에서는 각각 7회, 2회, 1회임.

**한계**

benchmark 향상폭은 1~2 AJ 수준이고, 시뮬레이션 데이터는 Franka 팔의 집기 과제 하나에서만 나옴. 사람 손 영상(EgoVerse human)에서는 RoboTracker가 fine-tuning 전 원래 모델보다 0.5 AJ 낮음. 실로봇 실험은 과제 1개, 방법당 20회이고, 대상이 완전히 오래 가려지면 정렬이 실패함.

**누리랩 연구와의 연결**

- point track을 policy 입력이나 visual servoing 신호로 쓰는 manipulation 연구에서, tracker 선택과 평가에 RoboTrack-Bench를 쓸 수 있음. RoboTAP 점수만으로 tracker를 고르면 실제 조작 영상 성능을 과대평가할 수 있음.
- 가려진 점도 위치를 계속 추정하는 track은 실행 중 대상을 잃었는지 판단하는 failure detection 신호로 이어질 수 있음. 다만 논문은 가림 예측을 실패 감지에 쓰지는 않았음.

*대표 그림: 측정 결과가 아니라 논문 구성을 그린 개요도로, 위쪽에 시뮬레이션 학습 데이터와 실제 영상 benchmark 예시를 놓음. 아래쪽은 피펫 카메라에서 추적한 점을 demonstration의 목표 위치로 맞춰 액체를 옮기는 단계와 20회 중 17회 성공을 보여 줌.*

---

### 15. TEEM: Task-Guided Event Evidence Memory for Long-Horizon Manipulation (60점)

[arXiv](https://arxiv.org/abs/2611.37109) · [PDF](https://arxiv.org/pdf/2611.37109) · [alphaXiv](https://www.alphaxiv.org/abs/2611.37109)

- **저자**: Bang Hu, Jiacheng Liu, Ping Chen, Fan Zhang, Wei Cao
- **분야**: Manipulation · robotics relevance 10/10 · 1차 스크리닝 84점
- **학회**: ICLR 양식 (추정) · 근거: 제목 전체 대문자, 1단 구성
- **읽은 원문**: PDF 전문

> VLA policy의 memory에 어떤 과거 RGB 장면을 넣을지를, 과제 시작 때 세운 subtask별 target 영역과 로봇 움직임 신호로 고르는 외부 모듈 TEEM을 제안함. policy 재학습 없이 EventVLA의 RoboTwin-MeM 평균 성공률을 77.1%에서 86.0%로 올림.

**무슨 문제인가**

긴 조작 과제에서는 나중 행동에 필요한 정보가 그 전에 화면에서 사라지는 경우가 많음. 덮개 밑에서 잠깐 보인 블록 색이나 버튼을 누를 횟수가 그 예이고, 이때 지금 관측만으로는 다음 행동이 정해지지 않음. 기존 memory VLA는 과거 이력을 feature로 압축하거나, policy 내부 head로 keyframe을 예측하거나, 상위 VLM이 후보 장면마다 판단해 과거 장면을 고름. 압축하면 과제에 필요한 장면이 흐려지고, 후보마다 VLM을 부르면 계산이 많이 듦.

**어떻게 푸나**

TEEM(Task-Guided Event Evidence Memory)은 policy 밖에서 memory에 넣을 RGB 장면만 고르는 모듈임. 과제 시작 때 VLM planner가 지시문과 첫 RGB 이미지를 보고 순서가 정해진 subtask 목록을 만듦. 이 목록은 사람이 쓴 과제군 명세로 한 번 더 다듬음. 각 subtask에는 남길 장면에 대한 설명과 관련 물체 영역(target)이 붙고, 텍스트로 물체를 찾는 detector인 GroundingDINO가 첫 이미지에서 target 영역을 찾음. 실행 중에는 그리퍼 개폐, 큰 움직임 변화, 화면 전체 변화가 생기면 후보 구간(event window)을 엶. 그 안에서 세 점수로 장면 하나를 고름: P는 움직이다 멈추는 시점을, Q는 target 영역이 첫 이미지 대비 얼마나 바뀌었는지를, S는 그 뒤 몇 frame 동안 장면이 안정적인지를 잼. subtask마다 memory 칸이 하나씩 있고, 다른 target의 구간이 열리거나 100 step 동안 Q 최고값이 갱신되지 않으면 그 칸을 잠그고 다음 subtask로 넘어감. 고른 장면은 policy 내부 head로 keyframe을 예측하는 EventVLA에는 원래 keyframe 칸 대신 들어감. 과거 이력을 feature로 압축하는 MemoryVLA에는 압축되지 않는 별도 칸으로 들어가고, policy 가중치는 바꾸지 않음.

**결과**

- RoboTwin-MeM(앞서 본 정보를 기억해야 하는 시뮬레이션 조작 과제 8개)에서 EventVLA 평균 성공률이 77.1%에서 86.0%로 오름. 두 조건은 같은 checkpoint를 씀. reproduce_route와 cover_blocks_hard는 각각 84%, 89%에서 100%가 됨.
- 같은 벤치마크 ablation에서 target 영역 점수 Q를 화면 전체 점수로 바꾸면 평균 성공률이 11.3%로 내려가고, 8개 중 7개 과제가 0%가 됨. P를 빼면 10.8%, S를 빼면 58.3%임. 앞의 두 값은 TEEM 없는 EventVLA의 77.1%보다도 낮음.
- LIBERO-Long(여러 단계로 된 시뮬레이션 탁상 조작 과제 모음)에서 MemoryVLA의 평균 성공률이 Long-10은 90.0%에서 91.8%로, 고른 Long-90 과제 10개는 93.4%에서 94.2%로 오름. 성공률이 내려간 과제는 없음.
- 실제 DOBOT CR5V 로봇의 과제 3개에서, 정답 keyframe을 memory로 넣어 fine-tuning한 π0.5에 TEEM을 붙인 평균 성공률은 93.3%임. π0.5로 fine-tuning한 EventVLA는 78.3%, memory 없는 π0.5는 0%임.

**한계**

RoboTwin-MeM에서는 과제마다 subtask 경계와 target을 사람이 다시 정해 주었고, 임계값도 과제별로 맞춘 뒤 고정함. 실로봇 π0.5는 정답 keyframe을 memory로 넣어 fine-tuning한 것이라 이 설정은 training-free가 아니며, 과제당 시행 횟수는 본문에서 확인 불가임. 코드 공개 여부도 본문에서 확인 불가임.

**누리랩 연구와의 연결**

- robot memory에서 무엇을 저장할지를 subtask와 target 영역으로 정하는 방식이라, memory VLA 연구에서 keyframe 선택 baseline으로 쓸 수 있음.
- 실패 사례 분석에서 필요한 장면을 memory에 넣었는데도 policy가 잘못된 물체를 반복해 잡는 경우가 나옴. memory 선택 실패와 policy 실행 실패를 나누어 보는 failure diagnosis 연구의 예시로 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 문제 설정과 방법 구조를 그린 그림임. (a)는 덮개 C1 밑의 빨간 블록을 본 뒤 덮개를 다시 덮으면, 같은 현재 화면에서도 행동에 따라 성공과 실패가 갈리는 예를 보임. (c)는 Planning에서 Task를 SubTask와 Target으로 나누고, Sampling에서 event cue로 고른 sparse RGB 장면을 기존 memory 경로로 넣는 흐름을 보임. policy backbone은 그대로 두는 것으로 표시됨.*

---

## 오늘의 흐름

- **사전학습된 VLA·world action model에 기억 붙이기**: 화면에서 사라진 정보를 나중에 써야 하는 조작 과제를 위해, policy 밖에 기억 모듈을 붙인 논문이 셋임. 과거 시점을 복원하도록 학습한 fast-weight 기억(실행 중에 갱신되는 작은 가중치에 정보를 담는 기억), 다음 장면 예측 오차로 frame을 고르는 기억, subtask별 대상 물체 영역으로 keyframe을 고르는 기억이 나옴. [Mem-TTT](https://arxiv.org/abs/2611.35793), [Endogenous and Exogenous Memory](https://arxiv.org/abs/2611.35690), [TEEM](https://arxiv.org/abs/2611.37109)
- **실행 중에 action을 검사하고 고치기**: policy를 다시 학습하지 않고 실행 시점에 action chunk를 VLM이 만든 potential field로 검사하거나, 촉각으로 언제 얼마나 고칠지 정하는 방법이 나옴. 범용 agent가 자기 실패를 알아채는지 재는 benchmark는 원인 진단이 복구의 주된 병목임을 보임. [COMPASS](https://arxiv.org/abs/2611.37941), [MXI-ReTac](https://arxiv.org/abs/2611.37034), [LEAF](https://arxiv.org/abs/2611.36670)
- **VLA를 RL로 고칠 때 바꿀 부분 줄이기**: online RL에서 π0.5의 block 하나만 학습해도 전체 fine-tuning과 성능이 비슷하고, flow policy를 Q-gradient로 고치며 action 변화량만 제한하는 방법도 나옴. reward 쪽에서는 실패 데이터 출처 네 가지를 같은 조건에서 비교해, 값싼 출처로도 실로봇 RL 성공률이 오름을 보임. [Single Layer RL](https://arxiv.org/abs/2611.37735), [Simple Flow Gradient](https://arxiv.org/abs/2611.37096), [The Right Kind of Wrong](https://arxiv.org/abs/2611.36563)
- **world model과 policy가 주고받는 표현 고르기**: world action model(미래 장면과 action을 함께 예측하는 모델)의 action이 semantics와 depth만 읽게 해 외관이 바뀐 장면의 성공률을 올림. 손 궤적과 물체 6-DoF 궤적을 depth로 함께 받는 dexterous world model과, 계획 때 world model 생성의 Euler step 수를 줄여 cost 분산을 낮추자는 분석도 나옴. [SeGo-WAM](https://arxiv.org/abs/2611.35609), [Peeled Depth](https://arxiv.org/abs/2611.36535), [Fewer Steps, Better Plans](https://arxiv.org/abs/2611.36153)
- **action과 관측의 표현 다듬기**: action을 낮은 bit token으로 바꿀 때 앞 step의 반올림 오차를 다음 token에 넘겨 누적 오차를 줄인 encoder가 나옴. 조작 영상 전용 point tracking benchmark와 시뮬레이션 track 데이터를 만든 연구, grasp 성공 가능성 등급을 학습해 VLA backbone을 초기화하는 연구도 있음. [CarryQ](https://arxiv.org/abs/2611.35389), [RoboTrack](https://arxiv.org/abs/2611.35306), [What Transfers from Judging Grasps?](https://arxiv.org/abs/2611.35161)

## 해볼 만한 연구

### 예측 오차로 고른 시점만 fast-weight 기억에 쓰기
- 질문: fast-weight 기억에 모든 시점을 쓰지 않고 world model 예측 오차가 큰 시점만 쓰면, 사람이 장면을 바꾸는 과제의 성공률이 오르는지 밝힘.
- 첫 실험: RMBench-Dynamic(사람이 장면을 바꾸는 양팔 과제 8개)에서 Mem-TTT 기억을 세 조건으로 비교함. 모든 시점을 쓰는 조건, 일정 간격으로 쓰는 조건, 예측 오차 상위 시점만 쓰는 조건임.
- 가장 가까운 연구: [Endogenous and Exogenous Memory](https://arxiv.org/abs/2611.35690)는 예측 오차로 frame을 골라 그대로 남김. [Mem-TTT](https://arxiv.org/abs/2611.35793)는 쓰는 시점을 고르지 않고 학습된 fast weight에 요약함. 두 방식을 합친 것이 차이임.

### 원인을 확인하는 작은 행동으로 실패 진단하기
- 질문: 실패한 뒤 바로 다시 시도하지 않고, 되돌릴 수 있는 작은 행동(probe)으로 숨은 원인을 먼저 확인하게 하면 복구 성공률이 오르는지 밝힘.
- 첫 실험: LEAF의 형상 오판(L4)과 물리 오판(L5) 과제에서 agent를 세 조건으로 비교함. probe 없는 재시도, probe를 허용한 재시도, 숨은 원인을 알려 준 재시도임. 숨은 원인을 알려 준 조건을 상한으로 둠.
- 가장 가까운 연구: [LEAF](https://arxiv.org/abs/2611.36670)는 원인을 사람이 알려 주는 상한만 쟀음. 이 연구는 agent가 행동으로 원인을 스스로 확인하게 만듦.

### 값싼 실패 데이터로 만든 reward로 block 하나만 RL하기
- 질문: 시뮬레이터로 만든 실패 데이터로 adaptation한 reward model이, block 하나만 학습하는 VLA online RL에서도 실로봇 성공률을 올리는지 밝힘.
- 첫 실험: 실로봇 조작 과제 3개에서 π0.5의 action expert block 하나만 RL로 학습함. reward는 기본 Robometer(영상 frame을 받아 0~1 진행도를 내는 reward model)와 real2sim 실패로 adaptation한 Robometer 두 가지로 바꿔 최종 성공률을 비교함.
- 가장 가까운 연구: [The Right Kind of Wrong](https://arxiv.org/abs/2611.36563)은 입력 noise만 학습하는 DSRL에서 reward를 비교했음. [Single Layer RL](https://arxiv.org/abs/2611.37735)은 reward를 바꾸지 않고 학습할 block만 비교했음.

## 꼭 읽을 논문

- [Mem-TTT](https://arxiv.org/abs/2611.35793): 사전학습된 VLA에 기억을 붙이는 방법 중 기억을 과거 시점을 복원하도록 따로 학습한 설계라 robot memory 연구의 비교 대상임.
- [COMPASS](https://arxiv.org/abs/2611.37941): 고정된 policy의 action chunk를 실행 시점에 검사하고 고쳐 실로봇 양팔 과제 4개의 평균 성공률을 6.7%에서 76.7%로 올린 test-time steering 사례임.
- [Endogenous and Exogenous Memory](https://arxiv.org/abs/2611.35690): world model 예측 오차를 기억 선택에 쓴 연구라 failure detection 신호와 robot memory를 잇는 출발점이 됨.
- [LEAF](https://arxiv.org/abs/2611.36670): 실패 탐지·진단·복구를 나눠 재는 benchmark라 failure recovery 방법을 비교할 평가 환경으로 쓸 수 있음.
- [Single Layer RL](https://arxiv.org/abs/2611.37735): VLA online RL의 학습 대상을 block 하나로 줄여도 된다는 결과라 실로봇 RL 실험의 기본 설정을 바꿀 수 있음.

---

<details>
<summary><strong>전체 1차 스크리닝 결과 (998편, 점수순)</strong></summary>

<table><thead><tr><th>#</th><th>제목</th><th>점수</th><th>Robotics</th><th>분야</th><th>한 줄 근거</th></tr></thead><tbody>
<tr><td>1</td><td><a href='https://arxiv.org/abs/2611.37109'>TEEM: Task-Guided Event Evidence Memory for Long-Horizon Manipulation</a></td><td>84</td><td>10</td><td>VLA</td><td>장기 조작 VLA의 시각 정보 소실 문제를 task-guided 이벤트 증거 memory로 해결함. robot memory 핵심 주제와 직접 연결됨</td></tr>
<tr><td>2</td><td><a href='https://arxiv.org/abs/2611.35609'>SeGo-WAM: Does Action Need Appearance? Semantics and Geometry Suffice</a></td><td>78</td><td>9</td><td>World Model</td><td>world action model에서 행동에 appearance 대신 semantics·geometry만 써도 충분한지 묻는 새 질문임. 로봇 policy 표현 설계에 직접 연결됨</td></tr>
<tr><td>3</td><td><a href='https://arxiv.org/abs/2611.35161'>What Transfers from Judging Grasps? Graded Action Assessment as Pre-Training for Vision-Language-Action Models</a></td><td>78</td><td>9</td><td>VLA</td><td>6-DoF grasp 후보의 물리적 타당성을 추론 trace와 단계 점수로 평가하는 pre-training(AAPT)으로 VLA backbone을 초기화함. 충돌 결과 예측 control보다 모든 seed에서 낫고 LIBERO-Plus zero-shot 88.8%, demo 절반으로 전량 학습 base를 넘김. 서술형 pre-training의 한계를 평가형 목표로 푼 점이 신선함.</td></tr>
<tr><td>4</td><td><a href='https://arxiv.org/abs/2611.36535'>Peeled Depth as a Unified Action Interface for Dexterous World Models</a></td><td>76</td><td>9</td><td>World Model</td><td>peeled depth를 dexterous world model 통합 행동 인터페이스로 제안함. 손 궤적 한계를 넘는 새 표현임</td></tr>
<tr><td>5</td><td><a href='https://arxiv.org/abs/2611.37941'>COMPASS: Bridging Agentic Reasoning and Dexterous Policies via Compiled Task Fields</a></td><td>76</td><td>9</td><td>VLA/Dexterous Manipulation</td><td>VLM agent의 판단을 실행 전에 상태가 있는 potential field로 컴파일해 frozen visuomotor policy가 낸 action chunk를 평가·교정하는 구조임. 제어 루프에서 agent 호출이 없고 실제 양팔 과제 4개 평균 성공률이 6.7%에서 76.7%로 오름. 추론과 숙련 제어를 잇는 방식이 새로움.</td></tr>
<tr><td>6</td><td><a href='https://arxiv.org/abs/2611.36563'>The Right Kind of Wrong: Counterfactual Data for Reward Learning in Manipulation</a></td><td>74</td><td>9</td><td>RL</td><td>counterfactual 데이터로 manipulation reward를 학습하는 접근으로 priority 주제에 부합함</td></tr>
<tr><td>7</td><td><a href='https://arxiv.org/abs/2611.37096'>Simple Flow Gradient: Fine-Tuning Flow Policies with the Direct Q-Gradient</a></td><td>74</td><td>8</td><td>RL</td><td>사전학습 flow policy를 anchor 없이 direct Q-gradient로 fine-tuning하되 update당 action 변화량만 projection으로 제한하는 단순한 방법임. Robomimic·Franka-Kitchen 7개 조작 과제에서 점수 0.98에 도달하고 가장 빠른 baseline보다 2배 넘게 빠름.</td></tr>
<tr><td>8</td><td><a href='https://arxiv.org/abs/2611.36153'>Fewer Steps, Better Plans: Sampling Variance in Flow-Matching Navigation World Models</a></td><td>74</td><td>8</td><td>World Model</td><td>navigation world model에서 생성과 planning의 요구가 다르다는 점을 optimizer&#x27;s curse로 설명하고 적은 NFE로 plan 순위 매김. inference-time planning 관점의 통찰이 좋음</td></tr>
<tr><td>9</td><td><a href='https://arxiv.org/abs/2611.35690'>Endogenous and Exogenous Memory for World Action Models</a></td><td>72</td><td>9</td><td>World Model</td><td>WAM에 내생·외생 memory를 도입해 long-horizon을 다룸, robot memory 주제에 직결됨</td></tr>
<tr><td>10</td><td><a href='https://arxiv.org/abs/2611.35793'>Mem-TTT: Plug-in Memory for Pretrained VLAs via Recall-Supervised Test-Time Training</a></td><td>72</td><td>9</td><td>VLA</td><td>사전학습 VLA에 recall 지도 test-time training memory를 plug-in으로 붙임, memory와 TTT 결합임</td></tr>
<tr><td>11</td><td><a href='https://arxiv.org/abs/2611.36670'>LEAF: Do Agent-as-Policy Robots Notice and Fix Their Own Failures?</a></td><td>72</td><td>9</td><td>Failure Detection</td><td>agent-as-policy 로봇이 자기 실패를 인지·수정하는지 평가해 failure 주제에 직결됨</td></tr>
<tr><td>12</td><td><a href='https://arxiv.org/abs/2611.37034'>MXI-ReTac: When to Intervene and How to Correct in Contact-Rich Visuotactile Manipulation</a></td><td>72</td><td>9</td><td>Tactile</td><td>언제 개입하고 어떻게 교정할지 visuotactile VLA에서 다루어 failure recovery에 부합함</td></tr>
<tr><td>13</td><td><a href='https://arxiv.org/abs/2611.37735'>Reinforcement Learning for VLAs Requires Updating Only a Single Layer</a></td><td>72</td><td>9</td><td>VLA</td><td>VLA 온라인 RL이 단일 layer 업데이트만으로 충분함을 보이는 의외의 발견임</td></tr>
<tr><td>14</td><td><a href='https://arxiv.org/abs/2611.35306'>RoboTrack: Point Tracking for Real-World Robotic Manipulation</a></td><td>72</td><td>8</td><td>Manipulation</td><td>실로봇 조작 환경에서 point tracker가 실패함을 보이고 이를 개선함. 조작용 tracking으로 직접 연결됨</td></tr>
<tr><td>15</td><td><a href='https://arxiv.org/abs/2611.35389'>CarryQ: Temporal Error Compensation for Robot Action Tokenization</a></td><td>72</td><td>8</td><td>VLA/Action Tokenization</td><td>action tokenization에서 양자화 오차가 시간에 따라 누적된다는 점을 짚고 이전 반올림 오차를 다음 token 선택에서 보상하는 residual-feedback encoder CarryQ를 제안함. codebook·decoder 변경 없이 8비트 시뮬레이션 USB-C 삽입 성공률이 15.4%에서 43.3%로, 실로봇 충전기 연결이 6%에서 36%로 오름. 단순하고 일반화 가능한 원리임.</td></tr>
<tr><td>16</td><td><a href='https://arxiv.org/abs/2611.35954'>DexHLM: An Egocentric Dexterous Human Loco-Manipulation Dataset for Humanoids with Tactile Prediction</a></td><td>70</td><td>9</td><td>Manipulation</td><td>humanoid loco-manipulation egocentric 데이터셋과 촉각 예측 제공함. dexterous·tactile 주제와 직접 연결됨</td></tr>
<tr><td>17</td><td><a href='https://arxiv.org/abs/2611.36715'>MotionMEM: Self-Supervised Motion Tokens as Memory for Vision-Language-Action Policies</a></td><td>70</td><td>9</td><td>VLA</td><td>self-supervised motion token을 VLA memory로 쓰는 robot memory 접근임</td></tr>
<tr><td>18</td><td><a href='https://arxiv.org/abs/2611.37955'>Grounded in Imagination: Belief-Guided Embodied Task Planning in Uncertain, Dynamic Environments</a></td><td>70</td><td>8</td><td>Embodied Planning</td><td>가정용 로봇이 미지 물체 위치와 사람 습관 등 불확실성을 free-form 질문과 확률 답변의 belief로 표현하고 갱신하는 BeliefAct임. 상상 기반 계획과 belief 갱신이 embodied planning에 직접 관련됨</td></tr>
<tr><td>19</td><td><a href='https://arxiv.org/abs/2611.36328'>Ternary Vision Encoders Without the Straight-Through Estimator: Toward Onboard Robot Perception</a></td><td>68</td><td>9</td><td>VLA</td><td>BitVLA류 ternary VLA의 vision encoder를 STE 없이 ternary화함. 온보드 VLA 효율에 직접 연결됨</td></tr>
<tr><td>20</td><td><a href='https://arxiv.org/abs/2611.37434'>What to Reinforce: Long-Horizon Value-Guided Preference Optimization for Test-Time Adaptation in Vision-Language Navigation</a></td><td>68</td><td>9</td><td>VLN</td><td>VLN test-time adaptation에서 장기 value 기반 preference optimization으로 무엇을 강화할지 정함. TTA와 navigation 주제에 부합함</td></tr>
<tr><td>21</td><td><a href='https://arxiv.org/abs/2611.35328'>VIRGO: A Visuomotor Generalist for Whole-Body Humanoid Interaction</a></td><td>68</td><td>8</td><td>Humanoid/Whole-body</td><td>MoCap에서 학습한 state 기반 RL expert를 BC와 DAgger로 하나의 reference 조건 visuomotor diffusion policy에 증류함. 텔레옵 데이터 없이 egocentric 시각으로 객체 상호작용·등반·앉기를 수행하고 Unitree G1에 zero-shot 전이함. 궤적 완료율 0.828이며 과제 범위 확인이 더 필요함.</td></tr>
<tr><td>22</td><td><a href='https://arxiv.org/abs/2611.35507'>SteerUMI: Robot-Free Human-in-the-Loop Post-Training on Distributed UMI Devices</a></td><td>68</td><td>8</td><td>VLA/Imitation Learning</td><td>정책과 사람의 불일치를 OOD 영역의 proxy로 삼고 AR 안내로 보정 시연을 모아 로봇 없이 DAgger식 VLA 후학습을 하는 UMI 분산 수집임. 5개 실로봇 양팔 과제에서 TPS가 28.6% 상대 향상되고 수집 시간이 33.3% 줄었으나 실로봇 HG-DAgger와는 격차가 남음.</td></tr>
<tr><td>23</td><td><a href='https://arxiv.org/abs/2611.37053'>EmbodiedMonitor: Can Embodied Agents Reliably Assess Their Own Performance?</a></td><td>68</td><td>8</td><td>Embodied AI</td><td>embodied agent의 실행 전·중·후 자기 성능 평가를 4단계 benchmark로 측정하며 action failure 섭동을 포함함. failure detection과 uncertainty 관점에서 직접 관련됨</td></tr>
<tr><td>24</td><td><a href='https://arxiv.org/abs/2611.36916'>Aligning Physical Reasoning and Video Generation via Coupled Reinforcement Learning</a></td><td>68</td><td>6</td><td>World Model</td><td>물리 추론과 비디오 생성을 coupled RL로 정렬함. 물리적 일관성은 downstream 로봇 활용에 중요함</td></tr>
<tr><td>25</td><td><a href='https://arxiv.org/abs/2611.35684'>Boundary Fragility in Chunked Robot Manipulation and Post-Training</a></td><td>66</td><td>9</td><td>VLA</td><td>chunked action 경계의 취약성을 분석하고 post-training 영향을 보임, 실질적 문제 제기임</td></tr>
<tr><td>26</td><td><a href='https://arxiv.org/abs/2611.37173'>Imagination Needs the Right History: World-Action Models versus VLAs for Long-Horizon Dexterous Bimanual Manipulation</a></td><td>66</td><td>9</td><td>World Model</td><td>WAM과 VLA를 long-horizon dexterous 양손 과제에서 비교하며 history 역할을 분석함</td></tr>
<tr><td>27</td><td><a href='https://arxiv.org/abs/2611.37830'>Metric-VLA: Closing the Loop Between 3D Object Pose and Action</a></td><td>66</td><td>9</td><td>VLA</td><td>3D 물체 pose와 action을 잇는 Metric-VLA로 공간 정밀도를 보강함</td></tr>
<tr><td>28</td><td><a href='https://arxiv.org/abs/2611.37948'>CogACT2: Pretraining Simple Vision-Language-Action Models for Strong and Generalizable Robotic Manipulation</a></td><td>66</td><td>9</td><td>VLA</td><td>2.4B의 단순한 VLM+action transformer 구조에 camera space 정렬된 이질 데이터와 정지 이미지를 로봇 동작 타깃으로 바꾸는 ImageAct로 supervision을 늘림. 시뮬레이션과 3종 실로봇에서 강한 성능을 내나 구조 신규성보다 데이터·학습 레시피 기여임.</td></tr>
<tr><td>29</td><td><a href='https://arxiv.org/abs/2611.35950'>RevolveVLN: Evolving Egocentric Memory towards Spatial Intelligence in Vision-Language Navigation</a></td><td>66</td><td>8</td><td>Navigation</td><td>VLN에서 진화하는 egocentric 공간 memory 제안함. 공간 지능과 navigation에 직접 연결됨</td></tr>
<tr><td>30</td><td><a href='https://arxiv.org/abs/2611.36203'>StereoHand: Geometry-Aware Hand Motion Reconstruction from Egocentric Stereo Videos</a></td><td>66</td><td>8</td><td>Manipulation</td><td>egocentric 스테레오로 metric 손 모션을 복원함. 인간 시연에서 로봇 학습 데이터로 연결됨</td></tr>
<tr><td>31</td><td><a href='https://arxiv.org/abs/2611.36957'>FReSH: Feed-Forward Joint Reconstruction of Scene-Hand from Uncalibrated Sparse Videos</a></td><td>66</td><td>8</td><td>Manipulation</td><td>보정 없는 sparse 영상에서 손과 장면을 공유 좌표로 feed-forward 복원함. 조작 시연 데이터화에 연결됨</td></tr>
<tr><td>32</td><td><a href='https://arxiv.org/abs/2611.37268'>VimRobo: Empowering Spatio-Temporal Reasoning over Long-Horizon Embodied Experience via In-Context Scene Relation Reconstruction</a></td><td>66</td><td>8</td><td>Embodied AI</td><td>장기 embodied 경험을 in-context scene relation으로 시공간 추론하는 방식임. memory와 scene graph 주제에 부합함</td></tr>
<tr><td>33</td><td><a href='https://arxiv.org/abs/2611.37403'>Episode-Calibrated Action Prefixes from Robot-Object Graph Forecasts</a></td><td>66</td><td>8</td><td>Manipulation/Safe Control</td><td>action chunk를 얼마나 길게 commit할지를 에피소드 단위 conformal 보정으로 정해 로봇-객체 landmark 예측 오차가 허용치 안에 들도록 함. Push-T에서 pooling 대비 위반이 29회에서 4회로 줄고 실물 푸시로도 검증했으나 task 성공과의 격차는 남음.</td></tr>
<tr><td>34</td><td><a href='https://arxiv.org/abs/2611.36009'>Speculative Action Generation for World Action Models</a></td><td>66</td><td>8</td><td>World Model</td><td>WAM에 speculative action generation을 적용해 inference 효율을 높임</td></tr>
<tr><td>35</td><td><a href='https://arxiv.org/abs/2611.36798'>SReWAM: JEPA-Written TTT-Memory for One-Step World-Action Models</a></td><td>66</td><td>8</td><td>World Model</td><td>JEPA가 쓰는 TTT-memory를 one-step WAM에 결합해 memory와 효율을 함께 다룸</td></tr>
<tr><td>36</td><td><a href='https://arxiv.org/abs/2611.36923'>Learning Decomposed Visibility for Efficient Active Exploration of Cluttered Scenes</a></td><td>66</td><td>8</td><td>Active Perception</td><td>분해된 visibility를 학습해 clutter 능동 탐색과 가려진 3D 재구성을 효율화함</td></tr>
<tr><td>37</td><td><a href='https://arxiv.org/abs/2611.36926'>GroundedDream: Aligning Physical Dynamics in World Models for Policy Optimization</a></td><td>66</td><td>8</td><td>World Model</td><td>물리 동역학을 정렬한 world model로 policy 최적화를 하는 imagined RL 구조임</td></tr>
<tr><td>38</td><td><a href='https://arxiv.org/abs/2611.37674'>M-WAM: Motion-Centric World Action Model</a></td><td>66</td><td>8</td><td>World Model</td><td>외형이 아닌 motion 중심 WAM으로 예측 목표를 바꾸는 관점이 새로움</td></tr>
<tr><td>39</td><td><a href='https://arxiv.org/abs/2611.37870'>Parvulus: A 10M-Scale World Action Model for Robot Manipulation</a></td><td>66</td><td>8</td><td>World Model</td><td>10M 규모 소형 WAM으로 조작을 수행해 scale 가정에 반하는 효율 접근임</td></tr>
<tr><td>40</td><td><a href='https://arxiv.org/abs/2611.35352'>GeArt: Global Explanation-Based Articulated Object Reconstruction</a></td><td>66</td><td>7</td><td>3D Vision</td><td>articulated 객체 재구성을 전역 설명 기반으로 수행함. 로봇 조작용 digital twin과 연결됨</td></tr>
<tr><td>41</td><td><a href='https://arxiv.org/abs/2611.37003'>World-R0: A Unified Representation for World Modeling</a></td><td>66</td><td>7</td><td>World Model</td><td>비디오·행동·3D 장면 생성을 통합하는 world model 표현 World-R0임. 표현 통합 시도로 유용함</td></tr>
<tr><td>42</td><td><a href='https://arxiv.org/abs/2611.36588'>Planning with Expected Free Energy in Learned World Models</a></td><td>66</td><td>7</td><td>World Model</td><td>학습된 neural world model에서 expected free energy를 gradient descent로 최적화해 탐색 planning을 함. 희소 보상 탐색과 world model planning 관점에서 흥미로움</td></tr>
<tr><td>43</td><td><a href='https://arxiv.org/abs/2611.35226'>Counterfactual Debugging the World Model Transfer Gap</a></td><td>65</td><td>8</td><td>World Model</td><td>world model에서 실환경 전이 gap을 counterfactual로 디버깅함. failure 진단과 counterfactual 주제에 직접 부합함</td></tr>
<tr><td>44</td><td><a href='https://arxiv.org/abs/2611.36088'>LongWM-Bench: Benchmarking Persistent and Navigable Worlds over Long-Horizon Interaction</a></td><td>65</td><td>6</td><td>World Model</td><td>장기 상호작용에서 지속성·탐색 가능성을 평가하는 world model 벤치마크임. world model 평가 관점에서 유용함</td></tr>
<tr><td>45</td><td><a href='https://arxiv.org/abs/2611.35981'>Stage by Stage: Coordinating Vision-Language-Action Policy and Code-as-Policy for Long-Horizon Manipulation</a></td><td>64</td><td>9</td><td>VLA</td><td>VLA policy와 code-as-policy를 단계별로 조율하는 long-horizon 계층 구조임</td></tr>
<tr><td>46</td><td><a href='https://arxiv.org/abs/2611.35934'>EgoMirror: Generating Multi-View Robot Demonstrations from Egocentric Data</a></td><td>64</td><td>8</td><td>Manipulation</td><td>egocentric 사람 영상에서 다시점 로봇 demonstration을 생성해 데이터 문제를 풀음</td></tr>
<tr><td>47</td><td><a href='https://arxiv.org/abs/2611.36219'>Looped-WAM: Efficient Robotic Manipulation via Looped World Action Modeling</a></td><td>64</td><td>8</td><td>World Model</td><td>looped WAM으로 효율적 조작을 시도하며 recurrence 활용이 새로움</td></tr>
<tr><td>48</td><td><a href='https://arxiv.org/abs/2611.36361'>SAVE-WAM: Speculative Action Verification with Environment Feedback for Asynchronous World-Action Models</a></td><td>64</td><td>8</td><td>World Model</td><td>비동기 WAM에서 환경 피드백으로 action을 speculative 검증함, inference-time 관점임</td></tr>
<tr><td>49</td><td><a href='https://arxiv.org/abs/2611.36594'>Tool Pose Estimation and Tracking Needs a Helping Hand</a></td><td>64</td><td>7</td><td>Manipulation</td><td>손에 든 도구 6D pose 추정·추적에 손 정보 활용함. 도구 사용 조작에 직접 연결됨</td></tr>
<tr><td>50</td><td><a href='https://arxiv.org/abs/2611.35119'>Metric 4D Modeling for Embodied Perception</a></td><td>64</td><td>6</td><td>3D Vision</td><td>보정된 다중 뷰를 활용하는 metric 4D feedforward 모델 SCALE4D임. embodied perception에 유용함</td></tr>
<tr><td>51</td><td><a href='https://arxiv.org/abs/2611.35694'>Focus and Follow: Action-Guided Patch Allocation with Temporal Priors for Vision-Language-Action Models</a></td><td>62</td><td>8</td><td>VLA</td><td>VLA patch 할당을 행동 안내와 시간 prior로 적응시킴. 효율적 VLA이나 module 추가 성격임</td></tr>
<tr><td>52</td><td><a href='https://arxiv.org/abs/2611.37282'>ZEGO: Large-Scale Egocentric Human Manipulation Video Curation from Unconstrained Web Videos</a></td><td>62</td><td>8</td><td>Manipulation Data</td><td>웹 영상에서 egocentric 조작 영상을 대규모 선별해 VLA 사전학습에 쓰는 데이터 큐레이션임. 실용성 높으나 데이터 위주임</td></tr>
<tr><td>53</td><td><a href='https://arxiv.org/abs/2611.36051'>GazeSplat: Binding Instantaneous Gaze to Persistent Object Instances for Out-of-View Mobile Manipulation</a></td><td>62</td><td>8</td><td>Embodied AI</td><td>시선을 지속 객체 인스턴스에 결속해 시야 밖 모바일 조작 지시를 해소함</td></tr>
<tr><td>54</td><td><a href='https://arxiv.org/abs/2611.36684'>Latent Safety Filtering for Humanoid Locomotion Using Hamilton-Jacobi Reachability</a></td><td>62</td><td>8</td><td>Humanoid</td><td>latent 공간 HJ reachability 안전 필터로 humanoid 보행 안전을 다룸</td></tr>
<tr><td>55</td><td><a href='https://arxiv.org/abs/2611.36808'>Predictive Code Worlds: Write the World First, Then Predict It, for Robot Code Agents</a></td><td>62</td><td>8</td><td>Code-as-Policy</td><td>세계를 먼저 코드로 쓰고 예측하는 code agent 설계로 world model 관점을 접목함</td></tr>
<tr><td>56</td><td><a href='https://arxiv.org/abs/2611.36825'>GROW: Grounding with Long-Term Awareness for Skill-Incremental Robotic Manipulation</a></td><td>62</td><td>8</td><td>VLA</td><td>skill-incremental manipulation에서 grounding으로 망각을 줄이는 continual 설정임</td></tr>
<tr><td>57</td><td><a href='https://arxiv.org/abs/2611.36868'>Gated Recursive Self-Improvement for Robot Policies: From Self-Practice to Program Adaptation</a></td><td>62</td><td>8</td><td>RL</td><td>시뮬레이터 피드백으로 반복 개선하는 gated recursive self-improvement를 로봇 policy에 적용함</td></tr>
<tr><td>58</td><td><a href='https://arxiv.org/abs/2611.37396'>CoDex: Coordinated Decentralized Diffusion Policies with Semantic-Kinematic Affordances for Bimanual Manipulation</a></td><td>62</td><td>8</td><td>Manipulation</td><td>분산 diffusion policy와 의미-운동 affordance로 양손 협응을 구성함</td></tr>
<tr><td>59</td><td><a href='https://arxiv.org/abs/2611.37450'>CMC-WAM: Causal Mechanism Coupling for World Action Models</a></td><td>62</td><td>8</td><td>World Model</td><td>인과 메커니즘 결합으로 WAM의 행동-예측 구조를 정리함</td></tr>
<tr><td>60</td><td><a href='https://arxiv.org/abs/2611.37509'>How Much Has Embodied AI Progressed? A Meta-Analysis on Robot Manipulation Benchmarks vs. VLA, WAM, and LLM Agents</a></td><td>62</td><td>8</td><td>Meta-analysis</td><td>manipulation 벤치마크 대비 VLA·WAM 진전을 메타 분석한 평가 연구임</td></tr>
<tr><td>61</td><td><a href='https://arxiv.org/abs/2611.37845'>DPMPC: Learning Diffusion Priors for Model Predictive Control</a></td><td>62</td><td>8</td><td>RL</td><td>diffusion prior를 MPC 후보 제안에 학습하는 방식으로 planning에 접목함</td></tr>
<tr><td>62</td><td><a href='https://arxiv.org/abs/2611.36394'>ArtReveal: Articulated Object Generation with Progressive Updates to Newly Revealed Structure</a></td><td>62</td><td>7</td><td>3D Vision</td><td>새로 드러나는 구조를 점진 갱신하는 articulated 객체 생성임. 조작용 asset·real-to-sim에 연결됨</td></tr>
<tr><td>63</td><td><a href='https://arxiv.org/abs/2611.37932'>Mundo: Towards Customizable World Models</a></td><td>62</td><td>7</td><td>World Model</td><td>조건 맞춤형 world model을 목표로 함. 물리 조건과 action 제어에 world model 주제와 맞음</td></tr>
<tr><td>64</td><td><a href='https://arxiv.org/abs/2611.37954'>TrackCast: Forecasting Object Motion as Full-Surface 3D Point Tracks</a></td><td>62</td><td>7</td><td>Prediction</td><td>물체 전체 표면 3D point track으로 움직임을 예측함. 조작과 world model 주제와 이어짐</td></tr>
<tr><td>65</td><td><a href='https://arxiv.org/abs/2611.35007'>The Content-Geometry Tradeoff in World Models: When JEPA Learns Latent Maps</a></td><td>62</td><td>7</td><td>World Model</td><td>JEPA latent world model에서 content와 geometry 간 tradeoff를 planning 관점으로 분석함. world model 주제와 맞음</td></tr>
<tr><td>66</td><td><a href='https://arxiv.org/abs/2611.36099'>Reconsolidatable Streaming 3D Reconstruction</a></td><td>62</td><td>6</td><td>3D Vision</td><td>스트리밍 3D 재구성에 reconsolidation 기제를 넣은 LingBot-Map 2.0임. 로봇 mapping에 연결됨</td></tr>
<tr><td>67</td><td><a href='https://arxiv.org/abs/2611.36849'>SpatialToM: Modeling Multi-Agent Theory of Mind for Embodied Spatial Intelligence</a></td><td>62</td><td>6</td><td>Embodied AI</td><td>다중 에이전트 theory of mind로 embodied 공간 지능을 모델링함. 타인 시점 추론이라는 새 문제 설정임</td></tr>
<tr><td>68</td><td><a href='https://arxiv.org/abs/2611.37844'>AMBI: Anytime Model-Based $π$-Improvement</a></td><td>62</td><td>6</td><td>Model-based RL</td><td>결정 시점마다 현재 상태에서 imagined experience로 local actor-critic을 갱신해 행동을 고르는 test-time policy improvement 방식 AMBI임. 궤적 최적화 대신 model-free RL로 계획해 TD-MPC2와 대등하고 compute에 따라 부드럽게 향상되나 baseline 우위는 아님.</td></tr>
<tr><td>69</td><td><a href='https://arxiv.org/abs/2611.36430'>Hierarchical Distance Decomposition for Minimum-Action-Distance Estimation</a></td><td>62</td><td>6</td><td>Planning</td><td>학습된 거리 모델에 landmark 그래프로 장거리 minimum action distance를 재구성하는 post-hoc 방법이며 오차 bound를 증명함. goal-conditioned planning에 쓸 만함</td></tr>
<tr><td>70</td><td><a href='https://arxiv.org/abs/2611.36436'>Learning to Persist in Visual Search</a></td><td>62</td><td>5</td><td>RL</td><td>VLM 시각 탐색에서 어려운 문제를 끝까지 지속하도록 RL 학습함. active search와 연결됨</td></tr>
<tr><td>71</td><td><a href='https://arxiv.org/abs/2611.35702'>From Watching to Playing: Auto-Playing Video Games with a Self-Constructed Code World Model</a></td><td>62</td><td>4</td><td>World Model/Agent</td><td>VLM 게임 플레이에서 Observer 등으로 코드 world model을 자가 구성해 호출 비용을 상각함. code world model이라는 표현이 흥미롭고 모델 기반 계획과 연결되나 게임 환경 한정</td></tr>
<tr><td>72</td><td><a href='https://arxiv.org/abs/2611.35721'>AngularFM: Flow Matching on Joint Circles for Robot Manipulation</a></td><td>60</td><td>8</td><td>Manipulation</td><td>관절 원(circle) 위 flow matching으로 action 생성의 기하 구조를 반영함</td></tr>
<tr><td>73</td><td><a href='https://arxiv.org/abs/2611.35840'>Anchoring Attention in Clutter: Mask-Guided Latent Distillation for Vision-Language-Action Towards Dexterous Grasping</a></td><td>60</td><td>8</td><td>VLA</td><td>mask 유도 latent distillation으로 밀집 clutter dexterous grasp VLA를 개선함</td></tr>
<tr><td>74</td><td><a href='https://arxiv.org/abs/2611.35914'>Scene-aware Navigation with Spatial Memory</a></td><td>60</td><td>8</td><td>Navigation</td><td>spatial memory 기반 scene-aware 내비게이션으로 반복 방문 memory를 활용함</td></tr>
<tr><td>75</td><td><a href='https://arxiv.org/abs/2611.36064'>TrailBlazer-R: Speculative Decoding for Autoregressive Vision-Language-Action Models in Robotics</a></td><td>60</td><td>8</td><td>VLA</td><td>autoregressive VLA에 speculative decoding을 적용하는 efficient inference임</td></tr>
<tr><td>76</td><td><a href='https://arxiv.org/abs/2611.36143'>Grasping in the Dark with In-Hand Proximity: Integrating and Verifying a New Modality in VLAs</a></td><td>60</td><td>8</td><td>VLA</td><td>손 내 근접 센서를 VLA의 새 modality로 통합하고 어둠 속 grasp를 검증함</td></tr>
<tr><td>77</td><td><a href='https://arxiv.org/abs/2611.36195'>DexGO: Dexterous Grasp Transition with Object Relocation</a></td><td>60</td><td>8</td><td>Dexterous Manipulation</td><td>물체 재배치 중 grasp 전환을 다루는 dexterous 문제 설정임</td></tr>
<tr><td>78</td><td><a href='https://arxiv.org/abs/2611.36201'>DiNBV-Grasp: Real-Time, Distance-Aware Two-Stage Next-Best-View Planning for Robotic Grasping</a></td><td>60</td><td>8</td><td>Active Perception</td><td>거리 인지 2단계 NBV로 grasping을 위한 active perception을 실시간으로 수행함</td></tr>
<tr><td>79</td><td><a href='https://arxiv.org/abs/2611.36260'>HuScale: Scalable Task-Level Data Generation for Humanoid Loco-Manipulation with KeypointVLA</a></td><td>60</td><td>8</td><td>Humanoid</td><td>task 수준 데이터 생성과 KeypointVLA로 humanoid loco-manipulation을 확장함</td></tr>
<tr><td>80</td><td><a href='https://arxiv.org/abs/2611.36356'>ChangeWAM: Bidirectional Change Guidance for World-Action Models</a></td><td>60</td><td>8</td><td>World Model</td><td>양방향 변화 guidance로 WAM의 비디오-행동 구성을 개선함</td></tr>
<tr><td>81</td><td><a href='https://arxiv.org/abs/2611.36413'>POINT: Robust Humanoid Tennis on Real-World Courts with Single-View Perception</a></td><td>60</td><td>8</td><td>Humanoid</td><td>단일 시점 인지로 실제 코트에서 humanoid 테니스를 수행함, 특수 과제임</td></tr>
<tr><td>82</td><td><a href='https://arxiv.org/abs/2611.36418'>RoboExpand: A Real2Sim2Real Data Engine with Agentic Reconstruction and Multi-View Video Generation</a></td><td>60</td><td>8</td><td>Sim2Real</td><td>agentic 재구성과 다시점 영상 생성으로 Real2Sim2Real 데이터 엔진을 만듦</td></tr>
<tr><td>83</td><td><a href='https://arxiv.org/abs/2611.36834'>HoloNav-0: Specialist Foundation Models as Tools for Generalist Navigation</a></td><td>60</td><td>8</td><td>Navigation</td><td>전문 foundation model을 tool로 묶어 generalist navigation을 구성함</td></tr>
<tr><td>84</td><td><a href='https://arxiv.org/abs/2611.37013'>Beyond Global Instructions: Stage-Aware Coordination for Long-Horizon VLA Manipulation</a></td><td>60</td><td>8</td><td>VLA</td><td>stage 인지 조율로 long-horizon VLA의 전역 지시 한계를 보완함</td></tr>
<tr><td>85</td><td><a href='https://arxiv.org/abs/2611.37301'>What Transfers in Navigation? Scaling Across Embodiments with Shared and Corrective Experience</a></td><td>60</td><td>8</td><td>Navigation</td><td>embodiment 간 navigation 전이와 교정 경험의 역할을 분석함</td></tr>
<tr><td>86</td><td><a href='https://arxiv.org/abs/2611.37632'>LaGarNet: Latent World Models for Quasi-Static Pick-and-Place Garment Flattening</a></td><td>60</td><td>8</td><td>World Model</td><td>latent world model로 의류 flattening pick-and-place를 학습함</td></tr>
<tr><td>87</td><td><a href='https://arxiv.org/abs/2611.37799'>Beyond Decoupled Control: Rethinking Whole-Body Navigation for Humanoid Robots</a></td><td>60</td><td>8</td><td>Humanoid</td><td>분리 제어를 넘는 whole-body humanoid navigation을 재고함</td></tr>
<tr><td>88</td><td><a href='https://arxiv.org/abs/2611.37854'>ALV: Advancing Whole-Body Intelligence in Reverse, from Action to Language to Vision</a></td><td>60</td><td>8</td><td>VLA</td><td>행동에서 언어, 비전으로 역방향으로 whole-body 지능을 키우는 관점임</td></tr>
<tr><td>89</td><td><a href='https://arxiv.org/abs/2611.36124'>Origami as a Real-Image Benchmark for Procedural State-Transition Reasoning</a></td><td>60</td><td>7</td><td>Embodied AI</td><td>종이접기로 절차적 상태 전이 추론을 실영상 벤치마크화함. 조작 단계 추론 평가에 유용함</td></tr>
<tr><td>90</td><td><a href='https://arxiv.org/abs/2611.37686'>PREP: Predictive Polymorphic Memory for Long-form Egocentric Videos</a></td><td>60</td><td>7</td><td>Video Memory</td><td>long-form egocentric video를 위한 예측형 polymorphic memory임. robot memory 주제와 맞음</td></tr>
<tr><td>91</td><td><a href='https://arxiv.org/abs/2611.35929'>Models Matter: Physical Interaction Effects Reveal the Necessary Model Structure for Reliable Contact-Rich Manipulation Learning</a></td><td>60</td><td>7</td><td>Manipulation</td><td>접촉 skill 습득에 필요한 물리 모델 구조를 분석하는 질문이 흥미로움</td></tr>
<tr><td>92</td><td><a href='https://arxiv.org/abs/2611.36564'>LEAP: Lean as Policy for Verifiable Robot Control</a></td><td>60</td><td>7</td><td>Manipulation</td><td>Lean 증명으로 검증 가능한 로봇 제어 policy를 시도하는 새 formulation이나 실용성 불확실함</td></tr>
<tr><td>93</td><td><a href='https://arxiv.org/abs/2611.37297'>FIDO the Robot Dog: Learning Dynamics Models via In-the-Wild Fetch</a></td><td>60</td><td>7</td><td>World Model</td><td>야외 fetch 상호작용으로 dynamics model을 학습하는 데이터 설정이 참신함</td></tr>
<tr><td>94</td><td><a href='https://arxiv.org/abs/2611.35688'>MemJev: Training Jev for Hierarchical Action Policy with Recurrent Visual Memory</a></td><td>60</td><td>7</td><td>Embodied/Memory</td><td>history 의존 embodied 과제에서 시각 이력을 고정 크기 recurrent state로 유지해 하위 목표 후보를 점수화하는 고수준 memory 시스템. robot memory와 hierarchical policy에 직접 연결됨</td></tr>
<tr><td>95</td><td><a href='https://arxiv.org/abs/2611.35452'>SplatTether: Tightly Coupled Visual-Inertial Localization with 3D Gaussian Splatting Maps via Learned Correspondence Uncertainty</a></td><td>60</td><td>6</td><td>3D Vision</td><td>3DGS 지도 기반 시각-관성 localization을 학습 correspondence로 결합함. 로봇 위치추정에 직접 연결됨</td></tr>
<tr><td>96</td><td><a href='https://arxiv.org/abs/2611.35909'>Entity3R: An End-to-End Entity-Aware Geometric Foundation Model</a></td><td>60</td><td>5</td><td>3D Vision</td><td>엔티티 인지 기하 foundation model Entity3R임. 객체 중심 3D 표현과 연결됨</td></tr>
<tr><td>97</td><td><a href='https://arxiv.org/abs/2611.35768'>Fine-MFA: Towards Fine-grained Failure Attribution for Multimodal Agents</a></td><td>60</td><td>5</td><td>Failure Attribution</td><td>멀티모달 agent 실패의 시각 근거와 오류 전파까지 귀속하는 Fine-MFA 평가 틀. failure diagnosis와 recovery에 직접 관련되나 벤치마크 성격</td></tr>
<tr><td>98</td><td><a href='https://arxiv.org/abs/2611.35402'>Bio-Skin-Palm: An Open-Source Multimodal Tactile Sensor for the Palm of Dexterous Robotic Hands</a></td><td>58</td><td>8</td><td>Tactile</td><td>Hall 센서, ToF, 열 센서를 5.1mm 층에 통합한 30달러 미만 오픈소스 손바닥 촉각 센서임. permalloy 차폐와 FSR 보상으로 오차를 줄이고 LEAP Hand로 불투명 가방 탐색 성공률 88% 이상을 보임. 하드웨어 기여이며 학습 측면 신규성은 낮음.</td></tr>
<tr><td>99</td><td><a href='https://arxiv.org/abs/2611.35591'>SGMR: Learning Sparse Geometric Motion Representations for Robust Robotic Manipulation</a></td><td>58</td><td>8</td><td>VLA</td><td>sparse geometric motion 표현으로 VLA의 distribution shift 강건성을 높임</td></tr>
<tr><td>100</td><td><a href='https://arxiv.org/abs/2611.35867'>GeoAlign: Distilling Geometric Priors for Real-Time Robot Manipulation</a></td><td>58</td><td>8</td><td>Manipulation</td><td>3D foundation model 기하 prior를 distillation해 실시간 조작 policy에 쓰는 방식임</td></tr>
<tr><td>101</td><td><a href='https://arxiv.org/abs/2611.36256'>PACE-Bench: Physical-interaction Attribution and Capability Evaluation for Vision-Language-Action Policies</a></td><td>58</td><td>8</td><td>VLA</td><td>VLA를 물리 상호작용 능력별로 귀속 평가하는 진단용 벤치마크임</td></tr>
<tr><td>102</td><td><a href='https://arxiv.org/abs/2611.36267'>Do Inference Optimisations Survive the Closed Loop? A Cross-Layer Time-Budget Analysis of SmolVLA with Jetson Orin Nano Inference</a></td><td>58</td><td>8</td><td>VLA</td><td>추론 최적화가 closed loop에서 유지되는지 SmolVLA로 분석한 유용한 실증임</td></tr>
<tr><td>103</td><td><a href='https://arxiv.org/abs/2611.36815'>SAGE-3D: Semantic-Aware 3D Representations for Generalizable Vision-Language-Action Models</a></td><td>58</td><td>8</td><td>VLA</td><td>의미 인지 3D 표현을 VLA에 넣어 일반화를 노림, 3D VLA 계열임</td></tr>
<tr><td>104</td><td><a href='https://arxiv.org/abs/2611.36906'>PIVOT: Learning Cooperative Humanoid Loco-Manipulation in Confined Spaces</a></td><td>58</td><td>8</td><td>Humanoid</td><td>협소 공간 협동 humanoid loco-manipulation을 학습함</td></tr>
<tr><td>105</td><td><a href='https://arxiv.org/abs/2611.37700'>RoboHome: Whole-Home Simulation Scene and Data Generation for Embodied Long-Horizon Loco-Manipulation</a></td><td>58</td><td>8</td><td>Simulation</td><td>전체 가정 규모 시뮬레이션 장면과 데이터 생성으로 loco-manipulation 사전학습을 지원함</td></tr>
<tr><td>106</td><td><a href='https://arxiv.org/abs/2611.35392'>Benchmarking Without Teaching: Unlearnable Robotic Demonstrations for Vision-Language-Action Models</a></td><td>58</td><td>7</td><td>VLA</td><td>VLA 시연 데이터를 학습 불가능하게 만드는 unlearnable example 제안함. 새 문제 설정이나 응용 범위 좁음</td></tr>
<tr><td>107</td><td><a href='https://arxiv.org/abs/2611.37946'>Jojo4D: Bundle Adjustment Strikes Back in Dynamic Scenes</a></td><td>58</td><td>7</td><td>4D Reconstruction</td><td>few camera 동적 장면 4D 복원에 bundle adjustment를 되살림. 로봇 상호작용 측정에 연결됨</td></tr>
<tr><td>108</td><td><a href='https://arxiv.org/abs/2611.35908'>Subgoals as Compass: Temporal Vision-Language Reward Modeling for Complex Tasks</a></td><td>58</td><td>7</td><td>Reward Modeling</td><td>subgoal 기반 temporal vision-language reward 모델임. 복잡 과제 reward 지정 문제를 다뤄 RL과 long-horizon에 연결됨</td></tr>
<tr><td>109</td><td><a href='https://arxiv.org/abs/2611.35752'>Perceptive SONIC: Terrain-Aware Residual Adaptation of a Frozen Behavior Foundation Model</a></td><td>58</td><td>7</td><td>Humanoid</td><td>frozen behavior foundation model에 지형 인지 residual을 붙임, 적응 구조는 실용적임</td></tr>
<tr><td>110</td><td><a href='https://arxiv.org/abs/2611.35860'>Color Equivariant Representations Enable Illumination Robust Diffusion Policies</a></td><td>58</td><td>7</td><td>Imitation Learning</td><td>color equivariant 표현으로 조명 강건 diffusion policy를 만듦, 표현 관점 신선함</td></tr>
<tr><td>111</td><td><a href='https://arxiv.org/abs/2611.36128'>Interactive Diffusion Policy: Safe Reactive Avoidance through Proximity Sensing in Human-Robot Shared Environments</a></td><td>58</td><td>7</td><td>Manipulation</td><td>근접 센싱 기반 diffusion policy 반응형 회피로 인간 공유 작업공간에 적합함</td></tr>
<tr><td>112</td><td><a href='https://arxiv.org/abs/2611.36369'>HandQuery: Dense Vertex Queries for Multi-View 4D Hand Reconstruction</a></td><td>58</td><td>6</td><td>Manipulation</td><td>다중 뷰 4D 손 재구성 dense vertex query임. imitation learning 시연 수집에 유용함</td></tr>
<tr><td>113</td><td><a href='https://arxiv.org/abs/2611.37520'>RICOLA: Rigid Component Discovery without Labels from 3D Trajectories</a></td><td>58</td><td>6</td><td>4D Representation</td><td>3D trajectory에서 label 없이 rigid component를 발견함. object-centric 4D 표현과 articulated 물체 이해에 연결됨</td></tr>
<tr><td>114</td><td><a href='https://arxiv.org/abs/2611.37579'>Predicting Sight and Sound for Audio-Visual Perception, World Modeling and Intuitive Physics</a></td><td>58</td><td>6</td><td>World Model</td><td>audio와 visual을 함께 예측하는 self-supervised world modeling임. intuitive physics 연결로 흥미로움</td></tr>
<tr><td>115</td><td><a href='https://arxiv.org/abs/2611.37375'>LightDecision-1: An Open-Vocabulary Probabilistic Multimodal Decision Model</a></td><td>58</td><td>6</td><td>Multimodal/Embodied</td><td>옵션별 branch와 permutation-equivariant head로 가변 개수의 자연어 선택지에 대한 확률분포를 한 번에 내는 System-1 결정 모델임. EmbodiedBench-Habitat 성공률 48.67%로 baseline보다 1.3점 높아 개선 폭이 작고 이산 선택지 설정에 한정됨.</td></tr>
<tr><td>116</td><td><a href='https://arxiv.org/abs/2611.35251'>A World Model for Assembly Sequence Planning</a></td><td>58</td><td>6</td><td>World Model/Planning</td><td>LEGO 조립 순서 계획에서 latent 공간 look-ahead로 배치 타당성을 예측해 simulator 호출 없이 이후 단계의 조립 가능성을 판단하는 world model임. exact-oracle 호출을 최소화하며 near-oracle 해를 내나 LEGO 시뮬레이션에 한정됨.</td></tr>
<tr><td>117</td><td><a href='https://arxiv.org/abs/2611.35682'>CrashDojo: Accident-Grounded World Models as Closed-Loop Safety Examiners for Autonomous Driving Planners</a></td><td>58</td><td>6</td><td>World Model</td><td>사고 기반 world model로 자율주행 planner 안전성 평가함</td></tr>
<tr><td>118</td><td><a href='https://arxiv.org/abs/2611.37909'>Pisco Sour: Blending Distillation and Demonstrations for End-to-End Driving</a></td><td>58</td><td>6</td><td>Autonomous Driving</td><td>distillation과 demonstration 혼합 end-to-end 주행 학습임</td></tr>
<tr><td>119</td><td><a href='https://arxiv.org/abs/2611.36517'>ZETA: Towards Real-time AGI in the Frontier AAA Game with Zeroth Embodied Task Agent</a></td><td>58</td><td>6</td><td>Embodied Agent</td><td>AAA 게임에서 System 1/2 이중 구조의 실시간 generalist embodied agent를 학습한 VLM으로 구현함. 장기 계획과 반응 제어 분리는 로봇 VLA와 유사하나 게임 한정임</td></tr>
<tr><td>120</td><td><a href='https://arxiv.org/abs/2611.35081'>EponaX: Recipes for Training and Deploying World-Action Models in the Real World</a></td><td>58</td><td>5</td><td>Embodied AI</td><td>실차 배포용 world-action model 학습·배포 레시피임. 온보드 제약 다룸, 방법 신규성은 제한적임</td></tr>
<tr><td>121</td><td><a href='https://arxiv.org/abs/2611.36315'>ProxyVerse-15K: Scaling Editable 3D Proxies for Real Video through Harness Distillation</a></td><td>58</td><td>5</td><td>3D Vision</td><td>실영상 14,923 클립에 편집 가능한 3D proxy 정렬 데이터셋임. 로봇 시뮬레이션·학습 데이터로 연결됨</td></tr>
<tr><td>122</td><td><a href='https://arxiv.org/abs/2611.36476'>CamCanvas: Absolute Camera Placement in Video World Models</a></td><td>58</td><td>5</td><td>World Model</td><td>비디오 world model에서 절대 카메라 pose 배치 제안함. 재방문 일관성에 의미 있음</td></tr>
<tr><td>123</td><td><a href='https://arxiv.org/abs/2611.37026'>Revisit with Evidence: Agentic Video Generation with Spatial Memory</a></td><td>58</td><td>5</td><td>World Model</td><td>재방문 증거를 이용한 공간 memory 기반 agentic 비디오 생성임. 공간 memory 관점 연관됨</td></tr>
<tr><td>124</td><td><a href='https://arxiv.org/abs/2611.37049'>FANE: Function-Aligned Neural Engine for Rule-Consistent Video Game Simulation</a></td><td>58</td><td>5</td><td>World Model</td><td>규칙 일관 게임 시뮬레이션용 function-aligned world model임. 규칙 준수 world model 관점 흥미로움</td></tr>
<tr><td>125</td><td><a href='https://arxiv.org/abs/2611.35411'>Bayesian Language Decision: Looking Back and Planning Ahead</a></td><td>58</td><td>5</td><td>Decision Making/Planning</td><td>frozen actor를 관측·최근 이력·planner 목표 세 문맥으로 질의해 하나의 가중치로 결합하는 training-free Bayesian 결정 프레임워크 BLaDe임. 평균 성공률이 14.76%에서 40.38%로 오르고 ALFWorld 행동 수가 최대 52.5% 줄어 fast actor와 planner 결합에 시사점이 있음. 텍스트 환경 평가에 한정됨.</td></tr>
<tr><td>126</td><td><a href='https://arxiv.org/abs/2611.37264'>SocialDreamer: Imagining Social Futures for Individual Decision-Making</a></td><td>58</td><td>5</td><td>World Model</td><td>타인의 반응을 숨은 사회 상태의 증거로 보고 후보 행동의 결과를 상상하는 ego-centric world model임. 반응 기반 가설 갱신이 흥미로우나 사회 시뮬레이션 한정임</td></tr>
<tr><td>127</td><td><a href='https://arxiv.org/abs/2611.35456'>Memryoshka: Adaptive-Fidelity Video Memory for Streaming VLMs</a></td><td>58</td><td>4</td><td>Video</td><td>스트리밍 VLM 메모리를 fidelity 적응형으로 압축함. memory 관점에서 흥미로움</td></tr>
<tr><td>128</td><td><a href='https://arxiv.org/abs/2611.37090'>FantasyEvo: Self-Evolving Harnesses for Physically Faithful Video Generation</a></td><td>58</td><td>4</td><td>Video</td><td>물리적으로 충실한 비디오 생성용 자기 진화 harness임. 물리 일관성 문제로 world model과 연관됨</td></tr>
<tr><td>129</td><td><a href='https://arxiv.org/abs/2611.35062'>Toward Social World Models: Emergent Stories and Playable Cinematic Worlds</a></td><td>58</td><td>4</td><td>World Model</td><td>장기 사회 진화·명시적 상태 제어·다중 에이전트를 갖춘 social world model Zoooo-WM 비전 제시. world model 범주이나 서사 생성 중심이고 로봇 연결은 약함</td></tr>
<tr><td>130</td><td><a href='https://arxiv.org/abs/2611.35727'>The Cost of Failure: Quantifying the Downstream Impact of Error Histories in LLM Agents</a></td><td>58</td><td>4</td><td>Failure Analysis</td><td>ALFWorld에서 실패 이력 토큰 비율이 성공률을 40.1%에서 6.7%로 낮추고 통제 실험으로 인과 효과를 분리함. 실패 컨텍스트의 영향이 failure recovery와 직결됨</td></tr>
<tr><td>131</td><td><a href='https://arxiv.org/abs/2611.36101'>MoMa-MO: LLM-Guided Mobile Manipulation Among Movable Obstacles with Attribute-Grounded Obstacle Memory</a></td><td>56</td><td>8</td><td>Mobile Manipulation</td><td>LLM과 장애물 속성 memory로 움직일 수 있는 장애물 사이 조작을 다룸</td></tr>
<tr><td>132</td><td><a href='https://arxiv.org/abs/2611.36786'>How Force Enters Matters: FiLM Conditioning for Behavior-Cloned VLA Policies</a></td><td>56</td><td>8</td><td>VLA</td><td>힘 신호를 FiLM으로 넣는 방식을 비교하는 분석이며 효과는 국소적임</td></tr>
<tr><td>133</td><td><a href='https://arxiv.org/abs/2611.37025'>Predicting Body-Part Engagement for Humanoid Loco-Manipulation</a></td><td>56</td><td>8</td><td>Humanoid</td><td>humanoid loco-manipulation의 신체 부위 참여를 예측하는 구성임</td></tr>
<tr><td>134</td><td><a href='https://arxiv.org/abs/2611.37041'>RoboMite: Benchmarking Agentic Robots in Multi-Turn Manipulation with Cross-Task Dependencies</a></td><td>56</td><td>8</td><td>Benchmark</td><td>agentic 로봇의 multi-turn 조작 벤치마크로 새 평가 설정이나 벤치마크 기여임</td></tr>
<tr><td>135</td><td><a href='https://arxiv.org/abs/2611.37091'>Benchmarking Bimanual Occluded Grasping through State-Grounded Progress and Interaction Precision</a></td><td>56</td><td>8</td><td>Benchmark</td><td>양손 가려진 grasp 벤치마크로 진행도 평가가 유용하나 벤치마크 기여임</td></tr>
<tr><td>136</td><td><a href='https://arxiv.org/abs/2611.37211'>Long-horizon Compositional Manipulation via Meta-Network Dynamic Adaptation</a></td><td>56</td><td>8</td><td>VLA</td><td>meta-network 동적 적응으로 long-horizon compositional 조작을 다룸</td></tr>
<tr><td>137</td><td><a href='https://arxiv.org/abs/2611.37247'>Less Fusion, Same Action: Revisiting Redundant Connectivity in Mixture-of-Transformer based Robot Policy Models</a></td><td>56</td><td>8</td><td>VLA</td><td>MoT 로봇 policy의 중복 연결을 줄이는 효율화 분석임</td></tr>
<tr><td>138</td><td><a href='https://arxiv.org/abs/2611.35808'>COACT: Learning Human-Humanoid Collaborative Carrying via Contact-Guided Motion Tracking</a></td><td>56</td><td>7</td><td>Humanoid</td><td>접촉 유도 모션 트래킹으로 사람-휴머노이드 협동 운반을 학습함</td></tr>
<tr><td>139</td><td><a href='https://arxiv.org/abs/2611.36423'>Do Navigation VLA Models Ground What They Are Told? An Empirical Audit of Landmark-Vision Alignment in VLN</a></td><td>56</td><td>7</td><td>Navigation</td><td>navigation VLA의 landmark-비전 grounding을 감사하는 분석 연구임</td></tr>
<tr><td>140</td><td><a href='https://arxiv.org/abs/2611.36860'>FlashRFCL: Demonstration-Efficient Sparse Reward RL via Reverse-Forward Curriculum Learning in High-Throughput GPU Simulation</a></td><td>56</td><td>7</td><td>RL</td><td>역-순방향 curriculum으로 sparse reward RL의 demonstration 효율을 높임</td></tr>
<tr><td>141</td><td><a href='https://arxiv.org/abs/2611.37300'>Contact-Agnostic Action Strategy for Two-Fingered Reorientation with External Forces</a></td><td>56</td><td>7</td><td>Dexterous Manipulation</td><td>외력 하에 두 손가락 in-hand 재배향 전략으로 dexterous 적응을 다룸</td></tr>
<tr><td>142</td><td><a href='https://arxiv.org/abs/2611.37359'>MemoRenderer: Code-Driven Generative World Rendering with Geometry-Aligned Memory</a></td><td>56</td><td>6</td><td>World Model</td><td>code 기반 world model에 geometry 정렬 memory를 붙여 일관된 렌더링을 하는 방식임. world model과 memory 주제임</td></tr>
<tr><td>143</td><td><a href='https://arxiv.org/abs/2611.36464'>EmbodiedExploreGym: Completing Embodied Tasks through Exploration, Interaction, and Memory</a></td><td>55</td><td>7</td><td>Embodied AI</td><td>UnrealZoo 기반 탐색·상호작용·memory 평가용 embodied benchmark로 MLLM 12종을 평가함. benchmark 기여이나 embodied 관련성은 높음</td></tr>
<tr><td>144</td><td><a href='https://arxiv.org/abs/2611.37891'>InstanceRecon: Instance-Decomposed Scene Reconstruction from Sparse Views</a></td><td>55</td><td>6</td><td>3D Scene</td><td>sparse view에서 instance 분해 scene 복원임. object-centric 3D 표현에 연결됨</td></tr>
<tr><td>145</td><td><a href='https://arxiv.org/abs/2611.35174'>$S^3$: Semantic Scale Synthesis for Training-Free Metric Depth from Complementary Foundation Models in Monocular 3DGS SLAM</a></td><td>55</td><td>6</td><td>3DGS SLAM</td><td>UniDepthV2의 metric depth와 VGGT의 다시점 일관 geometry를 주파수 대역별로 융합하고 semantic landmark로 drift를 보정하는 training-free 단안 3DGS SLAM임. 두 모델의 오차가 상보적이라는 관찰이 근거이며 VGGT degeneracy 실패 모드를 짚었으나 실내 벤치마크에 한정됨.</td></tr>
<tr><td>146</td><td><a href='https://arxiv.org/abs/2611.36327'>EnRealWorld: 4D World Creation as Agentic Engineering</a></td><td>55</td><td>6</td><td>World Model</td><td>Physical AI용 실행 가능한 4D world 생성을 agentic engineering으로 정식화하고 숨은 실패를 탐색하는 Researcher를 둠. 시뮬레이션 환경 생성 관점은 흥미로우나 검증 강도는 불확실함</td></tr>
<tr><td>147</td><td><a href='https://arxiv.org/abs/2611.37699'>From Space to Math: Teaching MLLMs to Abstract Spatial Reasoning as Mathematics</a></td><td>55</td><td>5</td><td>Spatial Reasoning</td><td>공간 추론을 수학 문제로 추상화해 MLLM에 가르치는 방식임. embodied spatial reasoning과 연결됨</td></tr>
<tr><td>148</td><td><a href='https://arxiv.org/abs/2611.36881'>WorldOcc: A Real-Time Occupancy Simulator Towards Closed-Loop Evaluation with Diverse and Learnable Traffic Behaviors</a></td><td>55</td><td>5</td><td>World Model</td><td>학습된 world model 없이 scene transition과 actor policy를 분리한 실시간 occupancy 시뮬레이터임. closed-loop 평가 관점은 좋으나 자율주행 한정임</td></tr>
<tr><td>149</td><td><a href='https://arxiv.org/abs/2611.35610'>IndoorMem: Floorplan as Spatial Scaffold for Consistent Indoor Video Worlds</a></td><td>55</td><td>4</td><td>World Model</td><td>floorplan을 공간 scaffold로 써서 실내 비디오 월드 일관성 유지함. 공간 memory 관점 유용함</td></tr>
<tr><td>150</td><td><a href='https://arxiv.org/abs/2611.36056'>CORE: Cayley-Parameterized Rotating Embeddings for Object Discovery</a></td><td>55</td><td>4</td><td>Representation</td><td>Cayley 회전 임베딩으로 synchrony 기반 object-centric 학습 개선함. object discovery 원리 측면 흥미로움</td></tr>
<tr><td>151</td><td><a href='https://arxiv.org/abs/2611.36475'>Remembering with Foresight: Pseudo-Query Guided Memory for Streaming Video Understanding</a></td><td>55</td><td>4</td><td>Video</td><td>pseudo-query로 스트리밍 영상 memory 유도함. robot memory와 유사 문제임</td></tr>
<tr><td>152</td><td><a href='https://arxiv.org/abs/2611.37432'>Native Scalable Memory Models with Transformers</a></td><td>55</td><td>4</td><td>Representation</td><td>vision transformer에 계층적 recurrent memory를 넣는 native visual memory 모델임. 새 scaling 축 주장은 근거 확인 필요함</td></tr>
<tr><td>153</td><td><a href='https://arxiv.org/abs/2611.35375'>VideoCoS: When Do Executable World States Help Video Reasoning and Generation?</a></td><td>55</td><td>3</td><td>Video</td><td>실행 가능한 프로그램형 world state가 영상 추론·생성에 도움 되는 시점을 분석함. world state 표현 관점이 흥미로움</td></tr>
<tr><td>154</td><td><a href='https://arxiv.org/abs/2611.35465'>VideoNPC: Agentic Navigation with Multimodal Memory and Predictive Control for Long-Video Understanding</a></td><td>55</td><td>3</td><td>Video</td><td>멀티모달 메모리와 예측 제어로 장기 영상 agentic 탐색함. memory 구조가 로봇 memory와 유사함</td></tr>
<tr><td>155</td><td><a href='https://arxiv.org/abs/2611.36350'>Camera and Scene Motion Interfere with Each Other in Video Representations</a></td><td>55</td><td>3</td><td>Video</td><td>카메라 움직임과 장면 움직임이 비디오 표현에서 서로 간섭함을 분석함. 표현 분석 기여임</td></tr>
<tr><td>156</td><td><a href='https://arxiv.org/abs/2611.36766'>Beyond Majority Vote: Judge-Guided Test-Time Reinforcement Learning for Vision-Language Models</a></td><td>55</td><td>2</td><td>RL</td><td>VLM test-time RL에서 다수결 대신 judge 안내 보상 사용함. test-time 관점이나 로봇 연관 약함</td></tr>
<tr><td>157</td><td><a href='https://arxiv.org/abs/2611.37018'>A Mutual Information Perspective on Combining Sample-Wise and Feature-Wise Contrastive Learning</a></td><td>55</td><td>2</td><td>Representation Learning</td><td>sample-wise와 feature-wise contrastive를 상호정보 관점으로 통합하고 feature 표준화를 도출함. 일반화 가능한 이론 분석이나 로봇 직접 연결은 약함</td></tr>
<tr><td>158</td><td><a href='https://arxiv.org/abs/2611.35605'>What Transfers in Robot Learning? Taxonomy and Evidence from Domain Randomization to VLA Models</a></td><td>54</td><td>8</td><td>Survey</td><td>로봇 학습 전이 232편 survey로 정리 가치는 있으나 새 방법은 없음</td></tr>
<tr><td>159</td><td><a href='https://arxiv.org/abs/2611.36161'>RoboField: Unstructured Scene Generation and Task-Adaptive Simulation</a></td><td>54</td><td>7</td><td>Simulation</td><td>비정형 장면 생성과 과제 적응 시뮬레이션 파이프라인임</td></tr>
<tr><td>160</td><td><a href='https://arxiv.org/abs/2611.37083'>TouchAtlas: World-Registered Tactile Maps with a Wearable Glove</a></td><td>54</td><td>7</td><td>Tactile</td><td>촉각 장갑 접촉을 장면 좌표에 등록하는 tactile map 시스템임</td></tr>
<tr><td>161</td><td><a href='https://arxiv.org/abs/2611.37232'>Tactile-Based Jamming-Preventive Precision Peg-in-Hole Assembly</a></td><td>54</td><td>7</td><td>Tactile</td><td>촉각 기반 jamming 방지 정밀 peg-in-hole 조립이나 incremental함</td></tr>
<tr><td>162</td><td><a href='https://arxiv.org/abs/2611.37622'>PDM: Improved Adversarial Imitation Learning for Legged Robots via Parallel-Policy Distribution Matching</a></td><td>54</td><td>7</td><td>Imitation Learning</td><td>병렬 policy 분포 매칭으로 legged 적대적 IL을 개선하나 incremental함</td></tr>
<tr><td>163</td><td><a href='https://arxiv.org/abs/2611.37676'>Structuring Robotic Harnesses Through Adversarial and Collaborative Play</a></td><td>54</td><td>7</td><td>Code-as-Policy</td><td>적대·협력 play로 robotic harness를 구조화하는 code policy 개선임</td></tr>
<tr><td>164</td><td><a href='https://arxiv.org/abs/2611.36777'>Seeing Through the Feet: Vision-Supervised Proprioceptive Terrain Physics Under Occlusion</a></td><td>54</td><td>6</td><td>Legged Robot</td><td>비전 지도로 접촉 지형 물성을 proprioception에서 추정함</td></tr>
<tr><td>165</td><td><a href='https://arxiv.org/abs/2611.37278'>Contact Is Not Capture: Benchmarking and Learning Stable Acquisition of Free-Floating Objects in Space</a></td><td>54</td><td>6</td><td>Manipulation</td><td>자유 부유 물체 안정 포착 벤치마크와 학습으로 우주 응용임</td></tr>
<tr><td>166</td><td><a href='https://arxiv.org/abs/2611.37479'>Particle Forcing: Guiding Spatio-Temporal Layouts, Learning Physics-Aware Generation</a></td><td>54</td><td>5</td><td>Video Gen</td><td>입자 기반 시공간 layout으로 물리 인지 영상을 생성함. action 조건 생성이라 world model과 접점 있음</td></tr>
<tr><td>167</td><td><a href='https://arxiv.org/abs/2611.35777'>Bayesian Evidence Fusion for Uncertainty Quantification of AI Agents</a></td><td>54</td><td>3</td><td>Agent UQ</td><td>에이전트 궤적의 불확실성을 생성과 tool 결과의 Bayesian belief tracking으로 전파함. 불확실성 기반 failure detection에 유용한 정식화</td></tr>
<tr><td>168</td><td><a href='https://arxiv.org/abs/2611.35578'>Beyond Success: Quantifying Demonstration Quality in Learning from Demonstration</a></td><td>52</td><td>7</td><td>Imitation Learning</td><td>성공 여부를 넘어 demonstration 품질을 정량화하는 문제 설정이 유용함</td></tr>
<tr><td>169</td><td><a href='https://arxiv.org/abs/2611.36978'>Hand2Robot: An End-user Friendly Demonstration Collection Framework to Facilitate Home Deployment of Imitation Learning</a></td><td>52</td><td>7</td><td>Imitation Learning</td><td>맨손 시연 기반 demonstration 수집 파이프라인으로 실용성 위주임</td></tr>
<tr><td>170</td><td><a href='https://arxiv.org/abs/2611.37143'>EddyTac: A 6-Axis Inductive Tactile Sensor Using Coplanar PCB Coils and a Passive Conductive Plate</a></td><td>52</td><td>7</td><td>Tactile</td><td>6축 유도식 촉각 센서로 저가 하드웨어 기여임</td></tr>
<tr><td>171</td><td><a href='https://arxiv.org/abs/2611.37322'>DR2-MPPI: Distributionally Robust Risk-Aware Model Predictive Path Integral Control</a></td><td>52</td><td>7</td><td>Control</td><td>분포 강건 위험 인지 MPPI로 제어 쪽 incremental 개선임</td></tr>
<tr><td>172</td><td><a href='https://arxiv.org/abs/2611.37182'>Zero to Hero: 6DoF Pose Estimation Through Cross-Domain Hard Ensemble Distillation</a></td><td>52</td><td>6</td><td>3D Vision</td><td>6DoF pose 앙상블 증류로 zero-shot과 supervised 장점 결합함. 조작용 pose 추정에 유용하나 증류 위주임</td></tr>
<tr><td>173</td><td><a href='https://arxiv.org/abs/2611.37348'>What Remains and What Is Missing? Learning Point Cloud Semantic Representations for Partial Observations</a></td><td>52</td><td>6</td><td>3D Representation</td><td>부분 관측 point cloud SSL 표현 학습임. 로봇의 부분 관측 문제를 다뤄 관련성 있음</td></tr>
<tr><td>174</td><td><a href='https://arxiv.org/abs/2611.37876'>Argus: From Rasterized-Camera Self-Play to Real-Camera Driving</a></td><td>52</td><td>6</td><td>RL</td><td>rasterized camera self-play에서 real camera 주행으로 옮기는 RL 방식임. 주행 중심이나 sim-to-real 관점 관련됨</td></tr>
<tr><td>175</td><td><a href='https://arxiv.org/abs/2611.37657'>Exposure-Window Online Occupancy Calibration and Learned Backups for Safe Navigation Among Moving Obstacles</a></td><td>52</td><td>6</td><td>Safe Navigation</td><td>온라인 occupancy 보정과 학습 backup으로 이동 장애물 안전 내비게이션을 다룸</td></tr>
<tr><td>176</td><td><a href='https://arxiv.org/abs/2611.37673'>Where Do You Mean? Relational Belief Communication for Functional Robot Cooperation</a></td><td>52</td><td>6</td><td>Multi-Robot</td><td>관계적 belief 통신으로 로봇 팀 협력을 다룸</td></tr>
<tr><td>177</td><td><a href='https://arxiv.org/abs/2611.36151'>VGGT-$μ$: Lightweight Relative Pose Regression at Scale</a></td><td>52</td><td>5</td><td>3D Vision</td><td>VGGT 경량 상대 pose 회귀임. 로봇 SLAM에 연결되나 효율 개선 위주임</td></tr>
<tr><td>178</td><td><a href='https://arxiv.org/abs/2611.37062'>AETHER: An Autonomous-driving Evaluation Testbed with High-fidelity Environment Reconstruction</a></td><td>52</td><td>5</td><td>Driving</td><td>재구성 환경 기반 주행 closed-loop 평가 테스트베드임. 주행 평가 중심임</td></tr>
<tr><td>179</td><td><a href='https://arxiv.org/abs/2611.37459'>PseudoWorld: 3D Pseudo-Supervision for Semantic Occupancy World Models</a></td><td>52</td><td>5</td><td>World Model</td><td>semantic occupancy world model을 3D pseudo-label로 학습함. 주행 중심이나 annotation 비용 절감 의의 있음</td></tr>
<tr><td>180</td><td><a href='https://arxiv.org/abs/2611.37849'>ADEPT: Expert-Guided Policy Learning for Visual Game Agents via Action-Focused Step-Level Supervision</a></td><td>52</td><td>5</td><td>Imitation/RL</td><td>프로그램 expert가 시연 생성과 step 단위 판정을 모두 맡아 시각 게임 agent를 IL과 RL로 학습함. step-level supervision 설계는 로봇 IL/RL에도 통하나 게임 한정임</td></tr>
<tr><td>181</td><td><a href='https://arxiv.org/abs/2611.36445'>Apollo World: Building Driveable Worlds at Scale</a></td><td>52</td><td>4</td><td>World Model</td><td>대규모 driveable world 구축임. 주행 도메인 world model임</td></tr>
<tr><td>182</td><td><a href='https://arxiv.org/abs/2611.36982'>Which World-Model Errors Matter for Training Language Agents?</a></td><td>52</td><td>4</td><td>World Model</td><td>언어 agent를 world model 안에서 GRPO로 학습할 때 어떤 시뮬레이터 오류가 advantage를 왜곡하는지 분석함. 선택적 실행 검증 아이디어가 world model 학습에 시사점 있음</td></tr>
<tr><td>183</td><td><a href='https://arxiv.org/abs/2611.35287'>Geometrically Accurate Feed-Forward Gaussian Splatting for Unbounded Scenes</a></td><td>52</td><td>3</td><td>3D Vision</td><td>unbounded 장면 feed-forward 3DGS의 기하 정확도 개선임. 3D 표현 연관 있으나 incremental임</td></tr>
<tr><td>184</td><td><a href='https://arxiv.org/abs/2611.35551'>Four Tokens to Find Waldo: Steering Deterministic Visual Search in Frozen VLMs</a></td><td>52</td><td>3</td><td>Multimodal</td><td>frozen VLM에서 4개 토큰으로 deterministic 시각 탐색 유도함. active perception과 약하게 연결됨</td></tr>
<tr><td>185</td><td><a href='https://arxiv.org/abs/2611.35782'>MaLiang: Painting Playable Game Worlds from Numbers</a></td><td>52</td><td>3</td><td>World Model</td><td>수치 상태로부터 플레이 가능한 게임 월드 생성함. simulator+video model 구조가 world model과 연관됨</td></tr>
<tr><td>186</td><td><a href='https://arxiv.org/abs/2611.37019'>Quantitative Motion Memory: Enabling Vision-Language Models to Measure Motion Across Videos and Time</a></td><td>52</td><td>3</td><td>Video</td><td>VLM이 영상 간 모션 크기를 측정하도록 하는 motion memory임. 정량 지각 개선임</td></tr>
<tr><td>187</td><td><a href='https://arxiv.org/abs/2611.35765'>Agent Learning from Single-Feedback Deployment Experience</a></td><td>52</td><td>3</td><td>LLM Agents/Online Learning</td><td>배포 후 과제당 피드백이 1회뿐일 때 단일 rollout RL의 탐색 병목을 짚고 snapshot에서 궤적을 늘려 live 피드백을 anchor로 self-reward를 주는 SRE를 제안함. 지속 적응 문제 설정이 로봇 배포 후 학습과 닮았으나 텍스트 agent 실험임.</td></tr>
<tr><td>188</td><td><a href='https://arxiv.org/abs/2611.37497'>Solver-as-Teacher: Solver-Guided On-Policy Post-Training Framework for PDE Foundation Models</a></td><td>52</td><td>2</td><td>Scientific ML/Post-training</td><td>PDE foundation model이 자기 rollout에서 방문한 상태마다 수치 solver가 다단계 교정 타깃을 주는 on-policy 후학습임. imitation의 covariate shift 문제를 푸는 DAgger식 아이디어이며 6개 모델 중 23/24 조합에서 RMSE 최저임. 로봇 world model rollout 오차 누적에 시사점이 있음.</td></tr>
<tr><td>189</td><td><a href='https://arxiv.org/abs/2611.36942'>Are All Models Multimodal? Linear Bridges Connect Frozen Models Within, Not Outside, Their Training Subspaces</a></td><td>52</td><td>2</td><td>Multimodal/Representation</td><td>frozen 모델 사이 임베딩 공간이 선형 관계라 닫힌 형태 connector가 가능함을 보이나 학습 부분공간 밖에서는 실패함. 모달리티 연결 원리에 대한 근거 제공</td></tr>
<tr><td>190</td><td><a href='https://arxiv.org/abs/2611.35455'>FINDER: Studying and Repairing What Test-Time Learning Changes in Deep-Research Agents</a></td><td>52</td><td>2</td><td>LLM Agent/TTL</td><td>test-time learning이 deep-research agent의 어떤 실패 유형을 바꾸는지 분석하고 수리함. test-time learning과 실패 진단 관점이 유관</td></tr>
<tr><td>191</td><td><a href='https://arxiv.org/abs/2611.37814'>Rectifying Latent Dynamics inside Looped Transformers</a></td><td>52</td><td>1</td><td>LG/Latent Reasoning</td><td>looped transformer의 첫 루프 과대 갱신과 후반 drift를 교정해 test-time scaling의 overthinking을 줄임. 잠재 추론 동역학 분석이 설득력 있으나 로봇 직접성 낮음</td></tr>
<tr><td>192</td><td><a href='https://arxiv.org/abs/2611.36016'>AbstentionOPSD: One Example Is Enough to Change When a Reasoning Model Abstains</a></td><td>52</td><td>1</td><td>NLP</td><td>단일 비정답 예제로 on-policy self-distillation을 해 추론 모델의 abstention을 교정함. 아이디어는 간결하나 로보틱스와 거리 있음</td></tr>
<tr><td>193</td><td><a href='https://arxiv.org/abs/2611.37380'>Reusing Scene-Graph Readouts Across Asynchronous Robot Updates</a></td><td>50</td><td>7</td><td>Scene Graph/Robot Systems</td><td>비동기 로봇 update에서 지연된 scene graph readout을 최신 snapshot과 동일하다고 보증하는 재사용 조건을 증명함. 객체 2-8개 조작 과제에선 전체 재계산이 더 빨라 실효성이 제한적임.</td></tr>
<tr><td>194</td><td><a href='https://arxiv.org/abs/2611.36861'>UltimateFlow: Frame-Guided Event Optical Flow with Depth Foundation Priors</a></td><td>50</td><td>5</td><td>Perception</td><td>프레임 안내 이벤트 optical flow에 depth foundation prior 사용함. 민첩 로봇 지각과 연결됨</td></tr>
<tr><td>195</td><td><a href='https://arxiv.org/abs/2611.36896'>PlantWeaver: Growing Simulation-Ready Plant Populations with Botanically Grounded Agents</a></td><td>50</td><td>5</td><td>Simulation</td><td>식물 군집 시뮬레이션 자산 생성 에이전트임. 농업 로봇 sim용이나 적용 범위 좁음</td></tr>
<tr><td>196</td><td><a href='https://arxiv.org/abs/2611.37560'>MGOE: Mask-Guided Object Exclusion for Feed-Forward 3D Reconstruction</a></td><td>50</td><td>5</td><td>3D Reconstruction</td><td>feed-forward 3D 복원에서 지정 객체를 제외하고 배경을 복원함. 동적 객체 처리에 유용함</td></tr>
<tr><td>197</td><td><a href='https://arxiv.org/abs/2611.36163'>Constella:Learning What Goes Where through Configurational Binding in Vision-Language Models</a></td><td>50</td><td>4</td><td>Multimodal</td><td>VLM 공간 관계를 configurational binding으로 학습함. spatial reasoning과 연결됨</td></tr>
<tr><td>198</td><td><a href='https://arxiv.org/abs/2611.36206'>ReWorldBench: Evaluating Code-Based Reconstruction and Editing of Realistic 3D Scenes</a></td><td>50</td><td>4</td><td>3D Vision</td><td>코드 기반 3D 장면 재구성·편집 벤치마크임. embodied simulation 용도임</td></tr>
<tr><td>199</td><td><a href='https://arxiv.org/abs/2611.36334'>BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving</a></td><td>50</td><td>4</td><td>World Model</td><td>다중 카메라 주행 world model임. 로봇 일반보다 주행 특화임</td></tr>
<tr><td>200</td><td><a href='https://arxiv.org/abs/2611.36484'>MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds</a></td><td>50</td><td>4</td><td>3D Vision</td><td>에이전트가 코드로 다루는 프로그램형 3D 자산 스택임. 시뮬레이션 자산 생성에 유용함</td></tr>
<tr><td>201</td><td><a href='https://arxiv.org/abs/2611.35165'>J3PA: A Predictive Approach to Self-Supervised 3D Representation Learning on Point Clouds</a></td><td>50</td><td>3</td><td>3D Vision</td><td>LiDAR point cloud용 JEPA식 자기지도 표현 학습임. 로봇 지각에 일부 연결됨</td></tr>
<tr><td>202</td><td><a href='https://arxiv.org/abs/2611.35268'>Hierarchy in Motion: Continuous Control of Discrete Autoregressive Video</a></td><td>50</td><td>3</td><td>World Model</td><td>이산 autoregressive 비디오에서 카메라 제어 토큰 계층 분석임. 제어 가능한 world model 관점에서 의미 있음</td></tr>
<tr><td>203</td><td><a href='https://arxiv.org/abs/2611.35833'>StreamWeave: Curating Multi-Timescale Visual Evidence for Streaming Video Understanding</a></td><td>50</td><td>3</td><td>Video</td><td>스트리밍 영상 이해용 다중 시간척도 증거 선별임. memory 관점 일부 연결됨</td></tr>
<tr><td>204</td><td><a href='https://arxiv.org/abs/2611.37241'>Scene-Graph Steering for Video Diffusion Models</a></td><td>50</td><td>3</td><td>Video Gen</td><td>scene graph로 video diffusion 관계 제어함. scene graph 활용은 흥미로우나 생성 목적임</td></tr>
<tr><td>205</td><td><a href='https://arxiv.org/abs/2611.37387'>TESLA: Native 4D Gaussian Splatting Generation with Temporally Structured Latents</a></td><td>50</td><td>3</td><td>4D Gen</td><td>native 4D Gaussian 생성에 시간 구조 latent를 씀. 3DGS 계열이나 생성 중심임</td></tr>
<tr><td>206</td><td><a href='https://arxiv.org/abs/2611.37452'>When Does Temporal Grounding Help Video Reasoning?</a></td><td>50</td><td>3</td><td>Video Reasoning</td><td>temporal grounding이 video reasoning에 도움되는 조건을 분석함. 분석 기여가 있으나 로봇 연결 약함</td></tr>
<tr><td>207</td><td><a href='https://arxiv.org/abs/2611.37956'>4EVER: Efficient and Exact Rendering for Volumetric Video with 4D Ellipsoids</a></td><td>50</td><td>3</td><td>4D Rendering</td><td>4D ellipsoid로 정확한 volumetric video 렌더링을 함. 3DGS 계열 개선임</td></tr>
<tr><td>208</td><td><a href='https://arxiv.org/abs/2611.37528'>Coding Agents Are Zero-Shot Coordinators</a></td><td>50</td><td>3</td><td>LLM Agents/Multi-agent</td><td>coding agent가 정책을 코드로 생성하고 self-play만으로 고쳐 Overcooked V2·Yokai의 zero-shot coordination SOTA를 냄. Hanabi에서 자연어 convention을 주는 확장도 제안하나 알고리즘 신규성은 낮고 LLM 능력에 기댐.</td></tr>
<tr><td>209</td><td><a href='https://arxiv.org/abs/2611.36644'>MMPact: Autonomous Multimodal Context Compaction for LLM Agents</a></td><td>50</td><td>3</td><td>Multimodal Agent</td><td>멀티모달 agent가 토큰 예산 안에서 어떤 이미지를 남길지 스스로 정하는 context compaction. 장기 embodied agent memory와 연결 가능</td></tr>
<tr><td>210</td><td><a href='https://arxiv.org/abs/2611.37670'>SkillACE: Fine-Grained Agent Skill Evolution via an Adaptive Error Taxonomy</a></td><td>50</td><td>3</td><td>LLM Agent/Skill</td><td>오류 범주를 단위로 skill을 세분화해 진화시키는 SkillACE. 실패 원인별 skill 수정은 failure diagnosis와 recovery 아이디어와 통함</td></tr>
<tr><td>211</td><td><a href='https://arxiv.org/abs/2611.35443'>When Does a Memory Descendant Need Repair? Structural Lineage vs. Stale State in Persistent Agent Memory</a></td><td>50</td><td>3</td><td>Agent Memory</td><td>원천 사실이 고쳐질 때 저장된 중간 결론이 낡는 문제에서 구조적 계보 기록이 필요한지 비교함. robot memory 일관성 갱신과 연결됨</td></tr>
<tr><td>212</td><td><a href='https://arxiv.org/abs/2611.35707'>TIMA: Test-Time Internalization for Agentic Memory</a></td><td>50</td><td>3</td><td>Agent Memory/TTL</td><td>실행 경험으로 잠재 메모리를 test time에 계속 정제하는 TIMA. test-time 내재화와 memory 결합은 흥미로우나 LLM agent 한정</td></tr>
<tr><td>213</td><td><a href='https://arxiv.org/abs/2611.36935'>G-Skill: Graph-Grounded Skill Evolution for Agentic Reinforcement Learning</a></td><td>50</td><td>3</td><td>RL</td><td>agentic RL에서 경험을 상태 전이 그래프로 쌓아 Task/Step skill을 도출하고 갱신함. 그래프 기반 skill 표현이 흥미로우나 LLM agent 한정임</td></tr>
<tr><td>214</td><td><a href='https://arxiv.org/abs/2611.35368'>VideoDispatch: Global Planning and Local Searching for Long Video Understanding</a></td><td>50</td><td>2</td><td>Video</td><td>장기 영상 이해 multi-agent 파이프라인임. 구조는 합리적이나 incremental임</td></tr>
<tr><td>215</td><td><a href='https://arxiv.org/abs/2611.35913'>Video MLLMs Are Implicitly Early In-Fusion: Architectural Lessons for Native Video Training</a></td><td>50</td><td>2</td><td>Multimodal</td><td>video MLLM이 암묵적 early in-fusion임을 보이고 설계 교훈 제시함. 분석적 기여임</td></tr>
<tr><td>216</td><td><a href='https://arxiv.org/abs/2611.35160'>ForecastBench-Sim: Forecasting Simulated Worlds</a></td><td>50</td><td>2</td><td>World Model/Eval</td><td>시뮬레이션 세계의 희귀 사건·조건부·개입 반응을 예측하게 하는 벤치마크. 반사실·개입 예측 평가라는 점에서 world model과 통하나 LLM 예측 평가</td></tr>
<tr><td>217</td><td><a href='https://arxiv.org/abs/2611.37158'>Beyond Sharpening: Proper Scoring Policy Optimization for Online LLM Reasoning</a></td><td>50</td><td>1</td><td>RL</td><td>GRPO의 sharpening이 pass@1 목적에서 나옴을 오류율 분해로 보이고 proper scoring 기반 최적화를 제안함. 분석이 명확하나 LLM 추론 한정임</td></tr>
<tr><td>218</td><td><a href='https://arxiv.org/abs/2611.35521'>FloatGate: Contact-Risk-Aware Visual Updates for Free-Floating Capture in Simulated Spacecraft Cabins</a></td><td>48</td><td>6</td><td>Manipulation</td><td>우주선 내 부유 물체 포착에서 접촉 위험 기반 시각 갱신을 다룸, 시뮬레이션 한정임</td></tr>
<tr><td>219</td><td><a href='https://arxiv.org/abs/2611.36784'>SciGenesis: Building Executable Scientific Worlds for Embodied Intelligence</a></td><td>48</td><td>6</td><td>Embodied AI</td><td>AI scientist용 실행 가능한 과학 세계 구축으로 비전형적 embodied 설정임</td></tr>
<tr><td>220</td><td><a href='https://arxiv.org/abs/2611.35248'>Post-Hoc Critic Comparison and Adaptive Routing via Split-Point Analysis for Offline Reinforcement Learning</a></td><td>48</td><td>5</td><td>Offline RL</td><td>offline RL critic 비교와 routing 방식임. RL 주제이나 incremental함</td></tr>
<tr><td>221</td><td><a href='https://arxiv.org/abs/2611.36455'>Groups Shape Futures, Futures Define Groups: Hypothesis-Conditioned Hypergraph Flow Matching for Collective Motion Forecasting</a></td><td>48</td><td>4</td><td>Prediction</td><td>hypergraph flow matching 집단 모션 예측임. 사회 navigation에 일부 연결됨</td></tr>
<tr><td>222</td><td><a href='https://arxiv.org/abs/2611.37331'>MoVelo: World-Grounded Human Motion Recovery with Feedback from Conditional Velocity Field</a></td><td>48</td><td>4</td><td>Human Motion</td><td>world 좌표 온라인 인체 모션 복원임. 로봇 모방 데이터에 간접 연결됨</td></tr>
<tr><td>223</td><td><a href='https://arxiv.org/abs/2611.36945'>Evolving Pixel-Based Game Agent: Generalizable Strategy Learning from Open-World Exploration</a></td><td>48</td><td>4</td><td>Embodied Agent</td><td>raw pixel만으로 전략 게임의 상호작용 요소를 발견하며 학습하는 EPGA임. 사전 지식 없는 탐색 학습은 좋으나 게임 한정임</td></tr>
<tr><td>224</td><td><a href='https://arxiv.org/abs/2611.35460'>Game408: Deep Reasoning from Clues to Actions in Long-Horizon Narrative Game Worlds</a></td><td>48</td><td>3</td><td>Embodied AI</td><td>서사 게임 장기 추론·행동 벤치마크임. 에이전트 평가 위주임</td></tr>
<tr><td>225</td><td><a href='https://arxiv.org/abs/2611.35686'>Neural strategy of cognitive map representation informs position encoding in visual transformer</a></td><td>48</td><td>3</td><td>Representation</td><td>cognitive map의 grid/band cell을 ViT position encoding에 적용함. navigation 연결 약하게 있음</td></tr>
<tr><td>226</td><td><a href='https://arxiv.org/abs/2611.36473'>The Cost of Conversation: How Self-Generated History Impairs Video Understanding</a></td><td>48</td><td>3</td><td>Video</td><td>자기 생성 대화 이력이 영상 이해를 해침을 분석함. 진단형 연구임</td></tr>
<tr><td>227</td><td><a href='https://arxiv.org/abs/2611.37882'>Spatial But Not Temporal Reward Sparsity Drives Slow Policy Learning</a></td><td>48</td><td>3</td><td>RL Theory</td><td>이동 표적 추적 최소 모델을 해석적으로 풀어 spatial reward sparsity는 지수적 학습 지연을, temporal sparsity는 짧은 추가 단계만 유발함을 보임. 보상 설계에 직관을 주는 이론이나 단순화된 모델임.</td></tr>
<tr><td>228</td><td><a href='https://arxiv.org/abs/2611.35600'>DATUM: A System of Syntactic Kernel and Semantic Wrapper for Trustworthy LLM Spatial Reasoning</a></td><td>48</td><td>3</td><td>Spatial Reasoning</td><td>LLM 공간 추론을 typed graph와 규칙 kernel로 형식 검증하는 DATUM. 공간 추론 검증이라는 방향은 흥미로우나 GIS 언어 서술 한정</td></tr>
<tr><td>229</td><td><a href='https://arxiv.org/abs/2611.37136'>Recall or Recheck? Evaluating Memory-Augmented Agents in Evolving Mobile Environments</a></td><td>48</td><td>3</td><td>Memory</td><td>변화하는 모바일 환경에서 memory를 recall할지 recheck할지 가르는 benchmark로 둘의 상보성을 보임. robot memory의 현재 상태 재확인 문제와 개념적으로 통함</td></tr>
<tr><td>230</td><td><a href='https://arxiv.org/abs/2611.37624'>ProCAP: Decomposing Credit Assignment for Long-Horizon Agentic Reinforcement Learning</a></td><td>48</td><td>3</td><td>RL</td><td>장기 agent RL에서 turn 단위 credit을 다차원 행동 평가와 규칙 기반으로 분해함. long-horizon credit assignment 관점이나 LLM agent 한정임</td></tr>
<tr><td>231</td><td><a href='https://arxiv.org/abs/2611.37526'>Platonic Representations under Lossy Observations: Reliability-Corrected Estimation of Cross-Modal Alignment</a></td><td>48</td><td>2</td><td>Representation Analysis</td><td>이미지-캡션 CKA 정렬 측정이 캡션 1개의 관측 잡음 때문에 낮게 나온다고 보고 반복 관측으로 reliability를 보정하는 측정 모델임. 22M 문장 encoder가 보정 후 순위가 바뀌는 결과로 platonic representation 주장의 검증 방식을 바로잡음.</td></tr>
<tr><td>232</td><td><a href='https://arxiv.org/abs/2611.35936'>On-Policy Self-Distillation Does Not Require Verified Privileged Information</a></td><td>48</td><td>2</td><td>LLM Post-training</td><td>on-policy self-distillation에서 privileged 궤적이 틀려도 효과가 거의 같고 SFT에서는 크게 나빠지는 비대칭을 보임. 토큰별 업데이트 방향이 정답 토큰 외에 거의 같다는 설명이 있으나 수학 추론 한정임.</td></tr>
<tr><td>233</td><td><a href='https://arxiv.org/abs/2611.36390'>Representational Inertia: Activation Stitching Reverses Fine-Tuned Behavior in Large Language Models</a></td><td>48</td><td>1</td><td>NLP/Interpretability</td><td>fine-tuned 모델이 이전 checkpoint 활성값과 호환되는 representational inertia를 activation stitching으로 보임. 표현 분석으로 흥미롭지만 로봇과 거리 있음</td></tr>
<tr><td>234</td><td><a href='https://arxiv.org/abs/2611.37191'>SPRM: From Cooperative Games to Marginal-Contribution Process Reward Modeling</a></td><td>48</td><td>1</td><td>RL</td><td>결과 보상만으로 협력 게임 Aumann-Shapley 기여도를 단계별 process reward로 분배함. credit assignment 아이디어는 일반적이나 LLM 추론 한정임</td></tr>
<tr><td>235</td><td><a href='https://arxiv.org/abs/2611.35273'>Creativity and Hallucinations Share Mechanisms in LLMs</a></td><td>48</td><td>0</td><td>LLM Interpretability</td><td>창의성과 hallucination이 같은 구성요소를 공유함을 개입 실험으로 보임. 인과적 증거가 있으나 LLM 한정</td></tr>
<tr><td>236</td><td><a href='https://arxiv.org/abs/2611.36706'>MemRSI: Learning Self-Improving Memory Agents via Recursive Policy-Harness Evolution</a></td><td>47</td><td>2</td><td>Agent Memory/RL</td><td>정책과 harness를 재귀적으로 함께 진화시켜 개인 메모리 에이전트를 학습함. memory management RL 아이디어가 robot memory와 일부 통함</td></tr>
<tr><td>237</td><td><a href='https://arxiv.org/abs/2611.35623'>LocoSusp: Learning Virtual Suspension for Stable Wheeled-Legged Mobile Platforms</a></td><td>46</td><td>6</td><td>Legged Robot</td><td>wheeled-legged 플랫폼 가상 서스펜션 학습으로 응용 성격임</td></tr>
<tr><td>238</td><td><a href='https://arxiv.org/abs/2611.36620'>Multi-Robot Coordination via Stochastic Dynamic Games with Strategic Decentralized Sparse Estimation</a></td><td>46</td><td>6</td><td>Multi-Robot</td><td>확률 동적 게임 기반 다중 로봇 조율로 이론 위주임</td></tr>
<tr><td>239</td><td><a href='https://arxiv.org/abs/2611.37444'>Geometry-Aware Keyframe Selection for Efficient Gaussian Splatting SLAM</a></td><td>46</td><td>6</td><td>SLAM</td><td>기하 인지 keyframe 선택으로 GS-SLAM 효율을 높이나 incremental함</td></tr>
<tr><td>240</td><td><a href='https://arxiv.org/abs/2611.37555'>Integrated planning and control for obstacle-aware spill-free liquid transport</a></td><td>46</td><td>6</td><td>Manipulation</td><td>장애물 인지 spill-free 액체 운반 통합 플래닝과 제어임</td></tr>
<tr><td>241</td><td><a href='https://arxiv.org/abs/2611.35907'>Synchronize or Reveal: Planning for Ambiguous LiDAR Localization</a></td><td>46</td><td>5</td><td>Localization</td><td>모호한 LiDAR 위치추정을 해소하는 행동 계획이며 active perception 성격임</td></tr>
<tr><td>242</td><td><a href='https://arxiv.org/abs/2611.37012'>Who and Where Am I? Embodied Cognition-Aware Humanoid Agents</a></td><td>46</td><td>5</td><td>Embodied AI</td><td>체화 인지 humanoid agent 시뮬레이션이며 로봇 직접성 낮음</td></tr>
<tr><td>243</td><td><a href='https://arxiv.org/abs/2611.37831'>Safe Physical Human-Robot Rolling Technique on Realistic Human Models using Reinforcement Learning</a></td><td>46</td><td>5</td><td>RL</td><td>환자 굴리기 인간-로봇 안전 RL이며 응용 중심임</td></tr>
<tr><td>244</td><td><a href='https://arxiv.org/abs/2611.36917'>Which State Should Prediction Read? A Mechanistic Analysis of State-Prediction Separation</a></td><td>46</td><td>1</td><td>LG/Architecture</td><td>hidden state의 저장 역할과 예측 역할을 별도 tower로 분리해 기계적으로 분석함. 구조 분석이 흥미롭지만 소규모</td></tr>
<tr><td>245</td><td><a href='https://arxiv.org/abs/2611.37385'>Reconciling Conflicting Signals in LLM Post-Training</a></td><td>46</td><td>1</td><td>LG/RL post-training</td><td>검증 결과·token 차이·teacher 적응 신호 3개를 이익이 양일 확률로 맞춰 Bayesian 융합하는 MOPA. 신호 충돌 해결 아이디어는 있으나 LLM 후학습 한정</td></tr>
<tr><td>246</td><td><a href='https://arxiv.org/abs/2611.35282'>Prompt Optimization Makes Reward Hacking Legible</a></td><td>46</td><td>1</td><td>RL/LLM</td><td>prompt optimization으로 reward hacking 전략을 읽을 수 있는 언어로 드러냄. RL 보상 해킹 감시 아이디어가 흥미로우나 LLM 환경 한정</td></tr>
<tr><td>247</td><td><a href='https://arxiv.org/abs/2611.37277'>Multimodal Spatio-Temporal Summarization of Localized Image Sequences</a></td><td>45</td><td>5</td><td>Embodied AI</td><td>위치 기반 이미지 시퀀스 요약으로 로봇 탐색 데이터 처리에 쓰이나 규모가 작아 보임</td></tr>
<tr><td>248</td><td><a href='https://arxiv.org/abs/2611.35520'>Pessimistic-Behavior / Greedy-Target Q-Learning against Adversarial State Perturbations</a></td><td>45</td><td>5</td><td>RL</td><td>관측 적대 섭동에 강한 pessimistic Q-learning임. 로봇 RL robustness와 연결됨</td></tr>
<tr><td>249</td><td><a href='https://arxiv.org/abs/2611.35487'>APLaW-V2X: Asynchronous Persistent Latent Worlds for Cooperative Generative Planning</a></td><td>45</td><td>5</td><td>Autonomous Driving/World Model</td><td>지연된 노변 관측을 원래 촬영 시점에 재삽입하는 Source-Time Replay와 계획용 latent token 통신을 결합한 협력 계획임. DAIR-V2X-Seq에서 1,057바이트 메시지로 PDMS 90.91을 얻으나 자율주행 벤치마크 한정임.</td></tr>
<tr><td>250</td><td><a href='https://arxiv.org/abs/2611.36854'>HandContextLLM: Task-Aware Evidence Selection for Continuous Hand-Task Understanding and Forecasting</a></td><td>45</td><td>5</td><td>Multimodal</td><td>IMU/sEMG 센서-언어 모델로 손 동작 이해와 다음 동작 예측을 하며 query별 근거를 선택함. 인간 행동 예측 측면에서 일부 관련됨</td></tr>
<tr><td>251</td><td><a href='https://arxiv.org/abs/2611.35978'>NibbleFlow: Sign-Exponent-Mantissa Refinement for 4-Bit Optical Flow</a></td><td>45</td><td>4</td><td>Efficient</td><td>소형 로봇용 4-bit optical flow 양자화임. 엣지 배포에 유용하나 엔지니어링 성격임</td></tr>
<tr><td>252</td><td><a href='https://arxiv.org/abs/2611.37461'>FlowSurf4D: Dynamic Surface Reconstruction with Dense Correspondences from Multi-View Video</a></td><td>45</td><td>3</td><td>4D Reconstruction</td><td>다시점 영상의 dense 대응 동적 표면 복원임. 로봇 직접 연결 약함</td></tr>
<tr><td>253</td><td><a href='https://arxiv.org/abs/2611.36164'>Framing Goal-Directed Reasoning with Critique-Centric Refinement for LLM-Symbolic Planning</a></td><td>45</td><td>3</td><td>Planning</td><td>LLM-symbolic planning에 비평 기반 refinement로 인과 의존성을 구조화함. 계획 관련이나 로봇 실험은 없음</td></tr>
<tr><td>254</td><td><a href='https://arxiv.org/abs/2611.37442'>MemTab: An Efficient Memory Chunking and Indexing Method Based on Position-Space Combinatorial Optimization</a></td><td>45</td><td>3</td><td>Memory</td><td>LLM 호출 없이 154M pointer network로 장기 memory를 의미 단위로 분할하고 색인함. 원문을 보존하는 memory 구조가 robot memory에 참고됨</td></tr>
<tr><td>255</td><td><a href='https://arxiv.org/abs/2611.37601'>Situated Memory for Future Agent Decisions: Roles, Value, and Feedback</a></td><td>45</td><td>3</td><td>Memory</td><td>미래 손실 기대값으로 무엇을 기억할지 정하고 행동 결과로 보존을 수정하는 situated memory 모델임. memory 선택 원리는 흥미로우나 시뮬레이션 위주임</td></tr>
<tr><td>256</td><td><a href='https://arxiv.org/abs/2611.35568'>TaRo: Temporal Reuse of Top-Ranked KV Cache Entries for Efficient Streaming Video-Language Models</a></td><td>45</td><td>2</td><td>Efficient</td><td>스트리밍 video-LM KV cache 재사용임. 효율 엔지니어링임</td></tr>
<tr><td>257</td><td><a href='https://arxiv.org/abs/2611.35723'>GestaltBench: Can Vision-Language Models Integrate Local Cues into Global Percepts?</a></td><td>45</td><td>2</td><td>Multimodal</td><td>VLM의 local cue를 global percept로 통합하는 능력 벤치마크임. 진단형 평가임</td></tr>
<tr><td>258</td><td><a href='https://arxiv.org/abs/2611.37419'>Generic, Not Wrong: Behavioural Drift under Visual KV-Cache Pruning</a></td><td>45</td><td>2</td><td>Video-LLM</td><td>Video-LLM visual KV pruning이 행동 drift를 일으킴을 분석함. 분석은 좋으나 로봇 직접 연결 약함</td></tr>
<tr><td>259</td><td><a href='https://arxiv.org/abs/2611.37695'>Wait, Which Look Should Multimodal Reasoning Models Believe?</a></td><td>45</td><td>2</td><td>Multimodal</td><td>multimodal reasoning 모델의 재관찰 신뢰도 문제를 다룸. 분석적이나 로봇 연결 약함</td></tr>
<tr><td>260</td><td><a href='https://arxiv.org/abs/2611.37323'>INFCLIP: Unified Data Valuation for CLIP Pretraining via Influence-Inspired Scoring</a></td><td>45</td><td>2</td><td>Multimodal/Data</td><td>influence에서 착안해 CLIP 사전학습 데이터 선택을 정렬·고유성·타깃 관련성으로 통일한 점수화임. ImageNet 등에서 기존 선택법을 앞서며 noise 탐지에도 쓰임. 로보틱스와는 간접적임.</td></tr>
<tr><td>261</td><td><a href='https://arxiv.org/abs/2611.37368'>Not All Tokens Should Be Treated Equally: Context Credits Reassignment</a></td><td>45</td><td>2</td><td>Multimodal RL</td><td>멀티모달 RLVR의 균일 token credit이 시각 근거 활용을 약화함을 보이고 credit을 재배분함. 분석은 설득력 있으나 LLM RL 한정임</td></tr>
<tr><td>262</td><td><a href='https://arxiv.org/abs/2611.35314'>ZenAttention: 4-bit Attention Directly on a Quantized KV Cache for Streaming Video Diffusion</a></td><td>45</td><td>1</td><td>Efficient</td><td>스트리밍 비디오 diffusion 4-bit attention 최적화임. 효율 엔지니어링 위주임</td></tr>
<tr><td>263</td><td><a href='https://arxiv.org/abs/2611.35321'>Verifying Visual Claims Step by Step for On-Policy Distillation</a></td><td>45</td><td>1</td><td>Multimodal</td><td>VLM on-policy distillation의 시각 오류 전이를 단계별 검증으로 줄임. 로봇 연관 약함</td></tr>
<tr><td>264</td><td><a href='https://arxiv.org/abs/2611.37471'>Scaling Laws for LLM Memory Sparsity</a></td><td>45</td><td>1</td><td>LLM Architecture</td><td>Product Key Memory·MoE·dense를 421개 학습 끝점으로 비교해 용량 대비 compute 영역별 우위 구간을 scaling law로 제시함. 모바일 추론에서 MoE 대비 7.6배 처리량은 roofline 추정치임.</td></tr>
<tr><td>265</td><td><a href='https://arxiv.org/abs/2611.37573'>A Boltzmann Kernel for Discrete Diffusion: How Locality and Equivariance Explain Creativity</a></td><td>45</td><td>1</td><td>Generative Theory</td><td>locality와 translation equivariance 하에서 discrete diffusion 최적 denoiser가 학습 patch에 대한 Boltzmann kernel임을 유도해 일반화·창의성을 설명함. MNIST·CIFAR-10 검증에 그침.</td></tr>
<tr><td>266</td><td><a href='https://arxiv.org/abs/2611.37751'>RTAQ: Reasoning Termination Aware Quantization for Mixture of Experts Architectures</a></td><td>45</td><td>1</td><td>Efficient Inference</td><td>2비트 양자화된 MoE 추론 모델의 실패 원인이 지식 손실이 아니라 종료 토큰 미생성이며 약 2% expert가 이를 담당함을 규명해 해당 expert만 높은 정밀도로 둠. 발견은 흥미로우나 LLM 서빙에 한정됨.</td></tr>
<tr><td>267</td><td><a href='https://arxiv.org/abs/2611.36630'>LoRU: Uncertainty Is Relative in LLM Hallucination Detection</a></td><td>45</td><td>1</td><td>NLP/Uncertainty</td><td>추론 단계별 불확실성을 문맥 상대적으로 집계하는 LoRU로 hallucination 탐지함. failure detection과 개념 유사하나 LLM 한정</td></tr>
<tr><td>268</td><td><a href='https://arxiv.org/abs/2611.37031'>ICL-R: Reconstructing the Computational Effects of Demonstrations for Implicit Multimodal In-Context Learning</a></td><td>45</td><td>1</td><td>Multimodal</td><td>demonstration의 attention 효과를 분해해 암묵적 multimodal ICL로 재구성함. 추론 비용 절감 아이디어이나 로봇과 거리 있음</td></tr>
<tr><td>269</td><td><a href='https://arxiv.org/abs/2611.36212'>Training Humans to Teach Robots: Upskilling, Transfer and Retention of Visuomotor Demonstration Skills</a></td><td>44</td><td>5</td><td>Imitation Learning</td><td>사람의 demonstration 기술 훈련 효과를 보는 HRI 사용자 연구임</td></tr>
<tr><td>270</td><td><a href='https://arxiv.org/abs/2611.36447'>Transformer-Guided Short-Horizon Predictive Control for Multirotor Landing on Moving Offshore Decks: Computation and Terminal Feasibility</a></td><td>44</td><td>5</td><td>Aerial Robot</td><td>이동 데크 착륙 Transformer 예측 제어로 응용 중심임</td></tr>
<tr><td>271</td><td><a href='https://arxiv.org/abs/2611.37888'>Localization Is Sufficient for GPS-Denied Aerial Navigation</a></td><td>44</td><td>5</td><td>Navigation</td><td>GPS 없는 항공 위치 추정은 VPR로 충분하다는 주장이나 응용 위주임</td></tr>
<tr><td>272</td><td><a href='https://arxiv.org/abs/2611.36453'>Mind the Domain Gap: Post-Training Robustness Is Geometrically Selective</a></td><td>44</td><td>1</td><td>LG/Continual</td><td>SFT와 GRPO의 망각 차이가 후속 학습 분포와 기하학적으로 연동됨을 보이는 Retention Probe. continual adaptation 관점에서 참고 가능하나 LLM 수학 추론 한정</td></tr>
<tr><td>273</td><td><a href='https://arxiv.org/abs/2611.37377'>SILICA: Certified Counterfactual Evaluation of Identifiability in Unseen-Language Induction</a></td><td>44</td><td>1</td><td>NLP/Benchmark</td><td>증거가 답을 결정하는지 인증하는 반사실 식별가능성 벤치마크 SILICA. counterfactual 평가라는 관점은 신선하나 합성 언어 한정</td></tr>
<tr><td>274</td><td><a href='https://arxiv.org/abs/2611.37705'>REE-BoN: Efficient Best-of-N Scoring via Depth-wise Retrieve-Rerank</a></td><td>44</td><td>1</td><td>LG/Efficiency</td><td>reward model 얕은 층으로 후보를 거르고 깊은 층으로 재순위하는 Best-of-N. 추론 시 효율화 아이디어이나 LLM 한정</td></tr>
<tr><td>275</td><td><a href='https://arxiv.org/abs/2611.37660'>Spontaneous reasoning reorders language models&#x27; gains from chain-of-thought</a></td><td>44</td><td>0</td><td>LLM Reasoning</td><td>모델이 지시와 무관하게 자발적으로 추론을 써서 CoT 이득이 과소측정됨을 강제 응답과 비교해 보임. 평가 방법론 지적이 날카로움</td></tr>
<tr><td>276</td><td><a href='https://arxiv.org/abs/2611.36826'>More Informed Teachers, Less Reliable Supervision: An Empirical Analysis of Privileged On-Policy Distillation for Retrieval-Augmented Generation</a></td><td>43</td><td>1</td><td>LG/Distillation</td><td>정답 증거를 준 teacher가 오히려 on-policy distillation 감독을 나쁘게 만드는 현상 분석. 설명이 있으나 RAG QA 한정</td></tr>
<tr><td>277</td><td><a href='https://arxiv.org/abs/2611.35232'>Combining Admissible Velocity Propagation with Atlas-RRT for Kinodynamic Motion Planning on Constraint Manifolds</a></td><td>42</td><td>6</td><td>Motion Planning</td><td>admissible velocity propagation을 atlas-RRT에 결합해 제약 다양체 위에서 동역학적으로 가능한 경로와 시간 최적 속도를 함께 얻음. 이중 팔 중량물 조작으로 하드웨어 검증했으나 고전 planning 확장임.</td></tr>
<tr><td>278</td><td><a href='https://arxiv.org/abs/2611.35750'>LAPSE: An Egocentric Indoor Benchmark for Continual Visual Place Recognition across Scenes and Illumination</a></td><td>42</td><td>5</td><td>Navigation</td><td>실내 continual VPR 벤치마크로 데이터셋 기여임</td></tr>
<tr><td>279</td><td><a href='https://arxiv.org/abs/2611.35484'>Gap2Co: Learning Residual Collaboration Demand for Temporal 3D Semantic Occupancy Prediction</a></td><td>42</td><td>3</td><td>3D Vision</td><td>협업 3D occupancy 예측에 잔차 수요 학습 적용함. 주행 중심임</td></tr>
<tr><td>280</td><td><a href='https://arxiv.org/abs/2611.35925'>HDBox3D: Box-Guided High-Resolution Processing for Efficient Interactive 3D Segmentation</a></td><td>42</td><td>3</td><td>3D Vision</td><td>박스 안내 고해상도 interactive 3D 분할 효율화임. incremental임</td></tr>
<tr><td>281</td><td><a href='https://arxiv.org/abs/2611.36276'>ReHaSP: Relocating and harvesting structural priors for unsupervised semantic segmentation of 3D point clouds</a></td><td>42</td><td>3</td><td>3D Vision</td><td>비지도 3D point cloud 의미 분할 구조 prior임. 일부 3D 지각 연관임</td></tr>
<tr><td>282</td><td><a href='https://arxiv.org/abs/2611.36291'>LiteCalib: Fast, Model-Agnostic Single-View Camera Calibration</a></td><td>42</td><td>3</td><td>3D Vision</td><td>빠른 단일 뷰 카메라 calibration임. 유용하나 incremental임</td></tr>
<tr><td>283</td><td><a href='https://arxiv.org/abs/2611.36381'>Foveation: Past, Present, and Future</a></td><td>42</td><td>3</td><td>Perception</td><td>foveation 리뷰임. active perception과 약하게 연결됨</td></tr>
<tr><td>284</td><td><a href='https://arxiv.org/abs/2611.36561'>Fresh, Not Full: Closed-Loop Latent Prediction for Cooperative Perception over Real C-V2X Links</a></td><td>42</td><td>3</td><td>Perception</td><td>C-V2X 협력 인식 latent 예측으로 지연 보상함. 주행 특화임</td></tr>
<tr><td>285</td><td><a href='https://arxiv.org/abs/2611.36731'>W$^3$Gaze VQA: Do Vision Large Language Models Know Who Looks at What, and When?</a></td><td>42</td><td>3</td><td>Multimodal</td><td>누가 무엇을 언제 보는지 social gaze VQA 벤치마크임. HRI에 약하게 연결됨</td></tr>
<tr><td>286</td><td><a href='https://arxiv.org/abs/2611.36925'>When 3DGS Meets Narrow Baselines</a></td><td>42</td><td>3</td><td>3D Vision</td><td>좁은 baseline에서 3DGS 한계를 다룸. 특수 조건 개선임</td></tr>
<tr><td>287</td><td><a href='https://arxiv.org/abs/2611.37118'>HABI-12K: A Synthetic Indoor World Dataset</a></td><td>42</td><td>3</td><td>3D Vision</td><td>합성 실내 장면 12,081개 데이터셋임. 데이터셋 기여 위주임</td></tr>
<tr><td>288</td><td><a href='https://arxiv.org/abs/2611.37512'>GLANCE-LT: Human Planning-Aware Modelling for Long-Term Pedestrian Crossing Prediction</a></td><td>42</td><td>3</td><td>Prediction</td><td>보행자 횡단 장기 예측으로 주행 중심이며 incremental함</td></tr>
<tr><td>289</td><td><a href='https://arxiv.org/abs/2611.35645'>LongBusBench: Benchmarking LLM Agents for Long-Horizon Bus Control</a></td><td>42</td><td>3</td><td>LLM Agent/Control</td><td>버스 holding처럼 지연된 결과가 쌓이는 장기 제어에서 LLM agent를 평가하는 벤치마크. long-horizon 제어 평가이나 교통 도메인 벤치마크</td></tr>
<tr><td>290</td><td><a href='https://arxiv.org/abs/2611.36182'>Automating Domain Model Generation and Refinements for LLM-Symbolic Planning via Semantic-Enriched Agentic Framework</a></td><td>42</td><td>3</td><td>Planning</td><td>LLM으로 PDDL domain model을 자동 생성하고 의미 보강으로 정제함. TAMP와 닿지만 증분적임</td></tr>
<tr><td>291</td><td><a href='https://arxiv.org/abs/2611.36583'>Solving Partially Observable Safety Games via Symbolic Memory Abstractions</a></td><td>42</td><td>3</td><td>Planning</td><td>부분 관측 safety game에서 무엇을 기억할지와 행동을 분리하는 symbolic memory abstraction 알고리즘임. 형식 기법 중심이라 로봇 연결은 간접적임</td></tr>
<tr><td>292</td><td><a href='https://arxiv.org/abs/2611.37162'>CoPlay: Learning When to Speak and What to Say as Game Companions</a></td><td>42</td><td>3</td><td>Video</td><td>게임 화면을 보고 언제 말할지와 무엇을 말할지 결정하는 proactive companion benchmark임. 개입 시점 판단 문제 정의가 참신하나 게임 한정임</td></tr>
<tr><td>293</td><td><a href='https://arxiv.org/abs/2611.37103'>Events as Roots: Error-Controlled Continuous-Time Event Simulation in Gaussian Driving Scenes</a></td><td>42</td><td>2</td><td>3D Vision</td><td>가우시안 주행 장면 event 시뮬레이션 오차 제어임. 주행 특화임</td></tr>
<tr><td>294</td><td><a href='https://arxiv.org/abs/2611.37160'>PhasorPT: Continuous Geometry for Convolution-Free Point Transformers</a></td><td>42</td><td>2</td><td>3D Vision</td><td>convolution 없는 point transformer임. 아키텍처 변형임</td></tr>
<tr><td>295</td><td><a href='https://arxiv.org/abs/2611.37259'>GTR-Mesh: Geometry-Texture-Ready Mesh Reconstruction from Multiview Images</a></td><td>42</td><td>2</td><td>3D Vision</td><td>미분 가능한 mesh 복원 파이프라인임. 로봇 직접 연결 약함</td></tr>
<tr><td>296</td><td><a href='https://arxiv.org/abs/2611.37711'>SANA-Video 2.5: Scaling Hybrid Linear Attention for Efficient Audio-Video Generation</a></td><td>42</td><td>2</td><td>Video Gen</td><td>16B 오디오-비디오 생성 효율 모델로 scale 위주임</td></tr>
<tr><td>297</td><td><a href='https://arxiv.org/abs/2611.35621'>EvoMoSkill: Evolving a Mixture-of-Skills for LLM Agents</a></td><td>42</td><td>2</td><td>LLM Agents/Skills</td><td>skill 텍스트·expert·router를 함께 최적화하고 실패를 skill 또는 라우팅에 귀속하는 mixture-of-skills 진화 프레임워크임. 단일 skill의 간섭 문제를 짚었으나 텍스트 최적화의 정교화임.</td></tr>
<tr><td>298</td><td><a href='https://arxiv.org/abs/2611.35311'>An agentic system for automated evidence-grounded echocardiography interpretation</a></td><td>42</td><td>2</td><td>Medical Agent</td><td>다중 view 심초음파에서 증거를 모으고 다음 검사를 정하는 agent 시스템. active evidence gathering 구조이나 의료 응용</td></tr>
<tr><td>299</td><td><a href='https://arxiv.org/abs/2611.36290'>SpecGUI: Co-Designing Phase-Specialised Speculative Decoding and Visual Token Pruning for Efficient GUI Agents</a></td><td>42</td><td>2</td><td>Efficient Inference</td><td>GUI agent에 단계별 speculative decoding과 visual token pruning을 결합한 training-free 가속임. 효율화 엔지니어링 성격임</td></tr>
<tr><td>300</td><td><a href='https://arxiv.org/abs/2611.36802'>Self-Regression-Test: Persistent Behavioral Contracts for Skill-Evolving Agents</a></td><td>42</td><td>2</td><td>LLM Agent</td><td>skill 진화 시 버전별 회귀 테스트 suite로 편집을 검증하고 롤백함. 지속적 skill 학습 안전장치로 실용적이나 LLM agent 한정임</td></tr>
<tr><td>301</td><td><a href='https://arxiv.org/abs/2611.37149'>RELAY: Readout-Driven Early Stopping and Visual Relay for Multimodal Multi-Agent Reasoning</a></td><td>42</td><td>2</td><td>Multimodal</td><td>VLM 다중 agent 추론에서 중간 readout으로 조기 종료하고 시각 정보를 relay함. 추론 효율 개선의 증분적 방법임</td></tr>
<tr><td>302</td><td><a href='https://arxiv.org/abs/2611.35112'>L2P-DMD: Latent-Space Supervision for Distilling Few-Step Pixel Diffusion</a></td><td>42</td><td>1</td><td>Generative</td><td>few-step 픽셀 diffusion 증류에 latent 공간 supervision 도입함. 생성 효율 개선 중심임</td></tr>
<tr><td>303</td><td><a href='https://arxiv.org/abs/2611.36139'>Beyond Heuristics: Learning to Compress Visual Tokens for Video Large Language Models</a></td><td>42</td><td>1</td><td>Video</td><td>Video LLM 학습형 visual token 압축임. 효율 개선임</td></tr>
<tr><td>304</td><td><a href='https://arxiv.org/abs/2611.36226'>Sparsity-Adaptive Mixture-of-Depth for Efficient Vision-Language Models</a></td><td>42</td><td>1</td><td>Efficient</td><td>VLM sparsity 적응 mixture-of-depth임. 효율 개선임</td></tr>
<tr><td>305</td><td><a href='https://arxiv.org/abs/2611.36567'>Loo-P beyond Language: Scaling Looped Transformers with Structured Residuals</a></td><td>42</td><td>1</td><td>LG</td><td>looped transformer 구조적 잔차 scaling임. 범용 아키텍처 연구임</td></tr>
<tr><td>306</td><td><a href='https://arxiv.org/abs/2611.36681'>Codec-guided Selection Cheaply Removes Redundant Frames for Video LMMs</a></td><td>42</td><td>1</td><td>Video</td><td>codec 기반 중복 프레임 제거임. 효율 개선임</td></tr>
<tr><td>307</td><td><a href='https://arxiv.org/abs/2611.36891'>Believing Is Seeing: How Vision-Language Models Decide to Believe an Image</a></td><td>42</td><td>1</td><td>Multimodal</td><td>VLM이 이미지를 믿는 방식 분석임. 진단형 연구임</td></tr>
<tr><td>308</td><td><a href='https://arxiv.org/abs/2611.36991'>Rattan: Growing Meshes with Structured Discrete Flows</a></td><td>42</td><td>1</td><td>3D Generative</td><td>구조적 이산 flow로 mesh 성장 생성함. 로봇 연관 약함</td></tr>
<tr><td>309</td><td><a href='https://arxiv.org/abs/2611.35388'>Token-Level Credit Assignment via In-Context Value Learning</a></td><td>42</td><td>1</td><td>RL</td><td>in-context value로 token 단위 credit assignment함. LLM 대상임</td></tr>
<tr><td>310</td><td><a href='https://arxiv.org/abs/2611.37346'>Promises &amp; Perils of EEG Foundation Models: On the Role of Pretraining</a></td><td>42</td><td>1</td><td>Representation Learning</td><td>EEG foundation model 사전학습의 기여를 23개 구성·34개 데이터셋으로 분해해 spectra만으로 이득이 재현됨을 보인 분석 연구임. 재구성 목표와 하위 과제의 정렬 문제를 보이나 EEG에 한정됨.</td></tr>
<tr><td>311</td><td><a href='https://arxiv.org/abs/2611.36349'>KVFocus: A Perturbation-Theoretic Token-Risk Score for Selective KV Cache Reuse in RAG</a></td><td>42</td><td>1</td><td>LG/Efficiency</td><td>섭동 이론으로 KV cache 재사용 시 토큰별 오류 전파 위험을 점수화해 선택적 재계산함. 원리는 있으나 RAG 서빙 최적화라 로봇 연관 낮음</td></tr>
<tr><td>312</td><td><a href='https://arxiv.org/abs/2611.37472'>Prompt Geometry: Pullback Fisher Metrics for LLM Interpretability</a></td><td>42</td><td>1</td><td>LLM Interpretability</td><td>pullback Fisher metric으로 모델 관점의 prompt 거리를 정의함. 기하학적 도구이나 활용도는 해석 분석에 그침</td></tr>
<tr><td>313</td><td><a href='https://arxiv.org/abs/2611.36930'>ESEA: Error-Aware Sparse Expert Allocation for Efficient Diffusion MoE Inference</a></td><td>42</td><td>1</td><td>Efficient Inference</td><td>diffusion MoE에서 timestep과 layer별 오차를 고려해 expert 할당을 줄이는 training-free 방법임. 효율화 기법으로 증분적임</td></tr>
<tr><td>314</td><td><a href='https://arxiv.org/abs/2611.35333'>What Survives the Reset: Induction Circuits in Natural-Language Pre-Pretraining</a></td><td>42</td><td>0</td><td>LM Analysis</td><td>pre-pretraining 이득이 전이된 induction circuit에서 오며 30M 단어에서 80%를 회복하고 300M 단어에선 효과가 사라짐을 보임. 메커니즘 분석이 명확하나 소형 LM 한정임.</td></tr>
<tr><td>315</td><td><a href='https://arxiv.org/abs/2611.35434'>Statistical Guarantees for Probabilistic Circuit Parameter Learning</a></td><td>42</td><td>0</td><td>ML Theory</td><td>probabilistic circuit 파라미터 학습의 표본 복잡도 하한과 보장을 증명함. 이론 기여이나 로봇 연결 약함</td></tr>
<tr><td>316</td><td><a href='https://arxiv.org/abs/2611.37439'>Parallel-Parallel Speculative Decoding</a></td><td>42</td><td>0</td><td>Efficient Inference</td><td>drafting을 verification과 동시에 돌려 지연을 숨기는 PaPaSpec 디코딩임. 서빙 가속 엔지니어링임</td></tr>
<tr><td>317</td><td><a href='https://arxiv.org/abs/2611.37614'>Structured Token Statistics Transformer: Linear-Time Attention via Tighter Coding-Rate Bounds</a></td><td>42</td><td>0</td><td>Architecture</td><td>ToST의 대각 통계를 그룹 내 결합 모멘트로 확장해 coding-rate bound를 조임. 선형 attention 이론 개선이나 로봇과 거리 있음</td></tr>
<tr><td>318</td><td><a href='https://arxiv.org/abs/2611.37618'>Recombination without composition leads to systematic limits of meta-learned neural networks for compositionality</a></td><td>42</td><td>0</td><td>Theory</td><td>MLC 학습 모델이 재조합은 하나 합성적 일반화에는 체계적 한계가 있음을 계층적 평가로 보임. 분석이 명확하나 로봇과 거리 있음</td></tr>
<tr><td>319</td><td><a href='https://arxiv.org/abs/2611.35243'>Time-Optimal Cooperative Manipulation of Heavy Objects with Dual-Arm Robots</a></td><td>40</td><td>6</td><td>Manipulation/Control</td><td>TOPP3-RA를 내부 wrench 변수가 있는 과잉 구동계로 확장하고 HQP 제어기를 결합한 이중 팔 시간 최적 협조 운반임. KUKA 두 대로 16kg을 오차 6mm 이하로 운반했으나 학습 없는 고전 방법임.</td></tr>
<tr><td>320</td><td><a href='https://arxiv.org/abs/2611.35846'>Comparative Analysis of Sampling-Based Trajectory Optimization for Deformable Robots</a></td><td>40</td><td>5</td><td>Control</td><td>deformable 로봇 sampling 기반 궤적 최적화 비교 분석임</td></tr>
<tr><td>321</td><td><a href='https://arxiv.org/abs/2611.37128'>A Prior Knowledge-Based Deep Reinforcement Learning Method Enhancing Autonomous Guidewire Navigation Training Effect for Endovascular Surgeries</a></td><td>40</td><td>5</td><td>RL</td><td>가이드와이어 내비게이션에 사전지식 DRL을 적용한 응용임</td></tr>
<tr><td>322</td><td><a href='https://arxiv.org/abs/2611.37248'>Earth to Moon Bilateral Teleoperation for Lunar Assembly: A Unified Framework for Shared Autonomy, Skill Learning, and Telepresence</a></td><td>40</td><td>5</td><td>Teleoperation</td><td>지구-달 양방향 원격조작 프레임워크로 시스템 통합 위주임</td></tr>
<tr><td>323</td><td><a href='https://arxiv.org/abs/2611.37275'>Computational Design of Customized Tendon-Driven Origami End-Effectors for Enveloping Grasp</a></td><td>40</td><td>5</td><td>Gripper</td><td>맞춤 origami end-effector 계산 설계로 하드웨어 성격임</td></tr>
<tr><td>324</td><td><a href='https://arxiv.org/abs/2611.37358'>On the Design, Control, and Experimental Evaluation of a Soft, VLM-Driven Reconfigurable Shock-Absorbing Exoskeleton for UAVs</a></td><td>40</td><td>5</td><td>Aerial Robot</td><td>VLM 구동 재구성형 충격흡수 착륙 장치로 하드웨어 응용임</td></tr>
<tr><td>325</td><td><a href='https://arxiv.org/abs/2611.37740'>Bridging Stability and Flexibility in Deformable Object Robotics Grasping across FEM, SPH and Spring-Regularized SPH Models</a></td><td>40</td><td>5</td><td>Simulation</td><td>FEM·SPH·spring 변형체 시뮬레이션 비교로 도구 성격임</td></tr>
<tr><td>326</td><td><a href='https://arxiv.org/abs/2611.35719'>Trust to Teach: Intra-IMU Spectral Encoding and Cross-IMU Mutual Learning for Inertial Odometry</a></td><td>40</td><td>4</td><td>Odometry</td><td>다중 IMU 상호 학습 관성 odometry로 incremental함</td></tr>
<tr><td>327</td><td><a href='https://arxiv.org/abs/2611.37687'>SCF-NIO: Temporal Neural Inertial Odometry in a Shared Canonical Frame</a></td><td>40</td><td>4</td><td>Odometry</td><td>공유 canonical frame 관성 odometry로 incremental함</td></tr>
<tr><td>328</td><td><a href='https://arxiv.org/abs/2611.37076'>MFilter: Pair-Conditioned Keypoint Matchability for Lightweight Sparse Matching</a></td><td>40</td><td>3</td><td>3D Vision</td><td>경량 sparse matching matchability 예측임. incremental임</td></tr>
<tr><td>329</td><td><a href='https://arxiv.org/abs/2611.37880'>The Role of Recurrent Memory in Event-Based Vision</a></td><td>40</td><td>3</td><td>Event Vision</td><td>event 기반 비전의 recurrent memory 역할 분석임</td></tr>
<tr><td>330</td><td><a href='https://arxiv.org/abs/2611.35718'>Diagnosing the Transfer Gap of a Physics Prior Planner for HVAC Control</a></td><td>40</td><td>3</td><td>RL Control</td><td>HVAC physics prior planner 전이 gap 진단임</td></tr>
<tr><td>331</td><td><a href='https://arxiv.org/abs/2611.37737'>What an RL agent relearns, retains and overlooks when its world is patched</a></td><td>40</td><td>3</td><td>RL</td><td>Slay the Spire 2 업데이트(patch)를 되돌릴 수 있는 실제 환경 변화로 삼아 RL agent의 재학습·보존·망각을 측정함. 환경 변화 적응 평가 설정이 신선하나 단일 게임 한정임.</td></tr>
<tr><td>332</td><td><a href='https://arxiv.org/abs/2611.37861'>CiPAL: Scaling Probabilistic Learning Under Algebraic Constraints</a></td><td>40</td><td>3</td><td>Constrained Prediction</td><td>대수 제약을 만족하는 확률 예측 layer를 변수 부분집합·국소 경계 구조로 고차원에 확장한 CiPAL임. 장애물 회피 궤적 예측에 적용해 제약 만족을 보장하나 로봇 제어 실험은 없음.</td></tr>
<tr><td>333</td><td><a href='https://arxiv.org/abs/2611.35159'>EmbedAnythingAV: Towards Omnimodal Embeddings for Autonomous Driving</a></td><td>40</td><td>2</td><td>Driving</td><td>주행 로그 마이닝용 omnimodal 임베딩임. 로봇 학습과 연결 약함</td></tr>
<tr><td>334</td><td><a href='https://arxiv.org/abs/2611.35786'>GUI-JEV: Grounded Action Selection for Fast GUI Automation</a></td><td>40</td><td>2</td><td>Agent</td><td>GUI 자동화 grounded action 선택임. 로봇 연관 약함</td></tr>
<tr><td>335</td><td><a href='https://arxiv.org/abs/2611.36562'>HiT: Human Inertial Transformer</a></td><td>40</td><td>2</td><td>Perception</td><td>관성 센서 기반 인체 자세 Transformer임. 로봇 연관 약함</td></tr>
<tr><td>336</td><td><a href='https://arxiv.org/abs/2611.36812'>InterRole: Late-Binding Interaction Evidence for Participant-Grounded Two-Person Motion Understanding</a></td><td>40</td><td>2</td><td>Motion</td><td>2인 상호작용 모션 이해 역할 grounding임. HRI에 약하게 연결됨</td></tr>
<tr><td>337</td><td><a href='https://arxiv.org/abs/2611.36061'>Simplicity is Enough: ReAct Agents for Prompt Optimization</a></td><td>40</td><td>2</td><td>LLM Agents/Prompt Opt</td><td>ReAct 루프에 평가·반성 도구를 붙인 단순한 prompt optimizer ReAPO가 특화 기법과 대등하며 rollout 2-7배 적음. 단순함의 가치는 있으나 새 원리는 약함.</td></tr>
<tr><td>338</td><td><a href='https://arxiv.org/abs/2611.37373'>To Optimize or Not to Optimize: When Input Optimization Helps and Hurts LLM Agents</a></td><td>40</td><td>2</td><td>LLM Agent</td><td>에이전트 입력 최적화 23종을 상태별 선택 문제로 보는 AgentInputLab 툴킷. 문제 정식화는 좋으나 도구 성격</td></tr>
<tr><td>339</td><td><a href='https://arxiv.org/abs/2611.36142'>Learning When Skills Work: Boundary-Aware Composition for LLM Agents</a></td><td>40</td><td>2</td><td>LLM Agent</td><td>최적화된 skill 지시문을 이력 기반으로 조건부 합성하는 HBT 제안함. 텍스트 skill 수준이라 증분적임</td></tr>
<tr><td>340</td><td><a href='https://arxiv.org/abs/2611.36322'>Compiling Agent Traces into Typed Workflows for Cheaper and Faster Execution of Recurring Tasks</a></td><td>40</td><td>2</td><td>LLM Agent</td><td>agent trace를 typed workflow 그래프로 컴파일해 반복 작업 비용을 줄임. 아이디어는 실용적이나 디지털 작업 한정임</td></tr>
<tr><td>341</td><td><a href='https://arxiv.org/abs/2611.35696'>One2multi Learning</a></td><td>40</td><td>1</td><td>CV</td><td>annotation 비용을 줄이는 One2multi 학습임. 로봇 연관 약함</td></tr>
<tr><td>342</td><td><a href='https://arxiv.org/abs/2611.36409'>Task-Aware Reasoning for Unified Multi-Task Visual Grounding</a></td><td>40</td><td>1</td><td>Multimodal</td><td>멀티태스크 visual grounding 통합임. incremental임</td></tr>
<tr><td>343</td><td><a href='https://arxiv.org/abs/2611.36990'>Self-Supervised On-Policy Distillation for Omni-Modal Video Captioning</a></td><td>40</td><td>1</td><td>Video</td><td>omni-modal 캡셔닝 self-supervised on-policy distillation임. 로봇 연관 약함</td></tr>
<tr><td>344</td><td><a href='https://arxiv.org/abs/2611.37087'>UniFoS: Unifying 3D Foundation Priors with Stereo Geometry for Real-Time Human Gaussian Splatting</a></td><td>40</td><td>1</td><td>3D Vision</td><td>실시간 인체 Gaussian splatting에 3D prior와 스테레오 결합함. 로봇 연관 약함</td></tr>
<tr><td>345</td><td><a href='https://arxiv.org/abs/2611.35529'>Endogenous Forgetting in RL Post-Training</a></td><td>40</td><td>1</td><td>RL</td><td>LLM RL post-training의 망각 분석임</td></tr>
<tr><td>346</td><td><a href='https://arxiv.org/abs/2611.36026'>Simple Endpoint Reward Finetuning</a></td><td>40</td><td>1</td><td>Generative</td><td>diffusion/flow reward fine-tuning 단순 endpoint 방식임</td></tr>
<tr><td>347</td><td><a href='https://arxiv.org/abs/2611.37044'>Sudoku: Understanding Spatial Organization of Tissue by Learning to Generate</a></td><td>40</td><td>1</td><td>Bio/LG</td><td>공간 전사체 세포 상태를 discrete denoising으로 학습해 representation과 generation을 통합한 foundation model임. 아이디어는 깔끔하나 로보틱스와 무관함.</td></tr>
<tr><td>348</td><td><a href='https://arxiv.org/abs/2611.37142'>Towards One-Loop Inference for Looped Language Models</a></td><td>40</td><td>1</td><td>LLM Efficiency</td><td>looped LM의 첫 루프 출력으로 마지막 상태를 예측하는 predictor를 붙여 루프 수를 줄임. Looped GPT-BERT에서 약 5배 forward 속도 향상을 보이나 소형 모델·합성 과제 위주임.</td></tr>
<tr><td>349</td><td><a href='https://arxiv.org/abs/2611.37759'>Human-Steered Recursive Improvement in a Month-Long Virtual Cell Research Campaign</a></td><td>40</td><td>1</td><td>Autoresearch</td><td>한 달간 사람이 개입하는 autoresearch 시스템으로 Virtual Cell Challenge에서 테스트 상위 12.6%를 기록하고 희소한 공식 평가의 local proxy를 학습함. 운영 사례와 인간 개입 분석이 주 기여이며 단일 대회 결과임.</td></tr>
<tr><td>350</td><td><a href='https://arxiv.org/abs/2611.37942'>PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090</a></td><td>40</td><td>1</td><td>Efficient RL Training</td><td>활성값 기반 QR 기저로 gradient를 투영하고 16비트 가중치에 반 바이트 반올림 오차를 보존해 7B RLVR을 RTX 5090 한 장에서 학습함. 메모리 84% 절감은 인상적인 engineering이며 LLM 학습 인프라임.</td></tr>
<tr><td>351</td><td><a href='https://arxiv.org/abs/2611.35741'>Abstention is not Refusal, But It Affects Safety of Large Language Models</a></td><td>40</td><td>1</td><td>LLM Interpretability</td><td>unanswerability 방향을 SVD로 추출해 abstention 조향이 safety refusal에도 영향을 줌을 보임. 역조향 시 유해 요청 비거부율이 0.72-1.00으로 오른다는 안전 시사점이 있음.</td></tr>
<tr><td>352</td><td><a href='https://arxiv.org/abs/2611.37263'>RoDeL: Role-Decoupled Learning for Context Distillation</a></td><td>40</td><td>1</td><td>LG/Distillation</td><td>teacher와 student를 별도 adapter로 분리 학습하는 context distillation. 파라미터 기억화라는 관점은 있으나 LLM 문서 QA 한정</td></tr>
<tr><td>353</td><td><a href='https://arxiv.org/abs/2611.35691'>VGR-Searcher: Enhancing Visually Grounded Reasoning for Multimodal Search Agents</a></td><td>40</td><td>1</td><td>Multimodal Agent</td><td>이미지 단서를 연속 검색에서 풀어야 하는 질문을 합성해 시각 근거 추론을 키움. 데이터 합성 중심의 검색 agent</td></tr>
<tr><td>354</td><td><a href='https://arxiv.org/abs/2611.35760'>CommitQuant: Commitment-Aware Quantization for Multimodal Diffusion Language Models</a></td><td>40</td><td>1</td><td>Efficiency/MLLM</td><td>diffusion 멀티모달 LM 양자화에서 commitment 안정성을 보존함. 효율 추론 기법이나 모델 특화</td></tr>
<tr><td>355</td><td><a href='https://arxiv.org/abs/2611.36404'>G3PO: Leveraging a Hybrid Use of Verifiability and Preference in Reinforcement Learning</a></td><td>40</td><td>1</td><td>RL</td><td>RLVR와 선호 신호를 lexicographic하게 결합하는 G3PO 제안함. LLM 추론 학습의 증분적 개선임</td></tr>
<tr><td>356</td><td><a href='https://arxiv.org/abs/2611.37159'>Proactive Monitoring and Mitigation of Reward Hacking in Recursively Improving AI via Representational Effective Theory</a></td><td>40</td><td>1</td><td>Interpretability</td><td>hidden-state 거시 상태 모니터로 이전 체크포인트에서 reward hacking 증가를 탐지함. 안전성 관점이나 로봇과 거리 있음</td></tr>
<tr><td>357</td><td><a href='https://arxiv.org/abs/2611.35262'>UltraEdit: Text-Guided Editing with Adaptive Coupling</a></td><td>40</td><td>0</td><td>Generative</td><td>flow 기반 편집의 시작 시점과 coupling 분석임. 생성 편집 개선임</td></tr>
<tr><td>358</td><td><a href='https://arxiv.org/abs/2611.35747'>Concept vectors reflect only the symmetric part of the conceptual structure of mathematics</a></td><td>40</td><td>0</td><td>LLM Interpretability</td><td>수학 concept vector가 개념 구조의 대칭 부분만 반영함을 보임. 해석 분석이며 steering 검증이 약함</td></tr>
<tr><td>359</td><td><a href='https://arxiv.org/abs/2611.36514'>RScale: Routing-Aware Token-Adaptive Output Correction for Dynamic Expert Skipping in Mixture-of-Experts LLMs</a></td><td>40</td><td>0</td><td>Efficient Inference</td><td>MoE expert skipping 후 출력 스케일을 token별로 보정하는 RScale임. 작은 module 수준 개선임</td></tr>
<tr><td>360</td><td><a href='https://arxiv.org/abs/2611.37608'>Thinking Like a Mathematician: Counterexample-Guided Bidirectional Reasoning for Mathematical Discovery</a></td><td>40</td><td>0</td><td>Reasoning</td><td>정방향·역방향 추론과 반례 검증으로 목표를 수정하는 수학 발견 agent임. counterexample 활용은 흥미로우나 수학 한정임</td></tr>
<tr><td>361</td><td><a href='https://arxiv.org/abs/2611.37952'>Native Position Reindexing for Sparse Attention</a></td><td>40</td><td>0</td><td>Efficient Inference</td><td>sparse attention 학습에서 선택 토큰에 연속 위치를 부여하는 position reindexing임. 위치 인코딩 설계 개선이며 로봇과 거리 있음</td></tr>
<tr><td>362</td><td><a href='https://arxiv.org/abs/2611.35334'>A Simulated LiDAR-Inertial Odometry Benchmark with Exact Trajectory and Map Ground Truth</a></td><td>38</td><td>5</td><td>SLAM Benchmark</td><td>시뮬레이터 입력이 곧 정답이 되는 정확한 ground truth의 LIO 벤치마크 MVSim-LIO임. 15개 월드, 5종 운반체, 현실적 센서 오차 모델을 제공하나 benchmark 자료 기여이며 새 방법은 없음.</td></tr>
<tr><td>363</td><td><a href='https://arxiv.org/abs/2611.36756'>Multi-Agent Informative Sampling using Distributed Gaussian Processes</a></td><td>38</td><td>4</td><td>Multi-Agent</td><td>분산 GP 정보 샘플링으로 고전적 접근임</td></tr>
<tr><td>364</td><td><a href='https://arxiv.org/abs/2611.37227'>KROMA: Knowledge-Retaining Online Multimodal Adaptation for 3D Object Detection in Changing Driving Conditions</a></td><td>38</td><td>3</td><td>3D Detection</td><td>주행 3D 검출 온라인 적응 방법임. 로봇 일반 관련성 낮음</td></tr>
<tr><td>365</td><td><a href='https://arxiv.org/abs/2611.37524'>Information-directed excitation for potential identification in generalized interacting diffusions from unlabeled data</a></td><td>38</td><td>3</td><td>Active Identification/RL</td><td>interacting diffusion의 potential을 라벨 없는 관측으로 식별하려고 log-det 보상의 PPO 입력 정책으로 능동 여기함. 스칼라·flock 두 시뮬레이션 사례만 있어 범위가 좁음.</td></tr>
<tr><td>366</td><td><a href='https://arxiv.org/abs/2611.37553'>ChemTriage: Pre-Execution Feasibility and Safety Review of Chemical Synthesis Plans with Large Language Models</a></td><td>38</td><td>3</td><td>LLM Agent</td><td>자동화 실험실에서 합성 계획 실행 전 타당성과 안전을 검토하는 ChemTriage임. 사전 실패 검증 관점이 있으나 화학 도메인 한정임</td></tr>
<tr><td>367</td><td><a href='https://arxiv.org/abs/2611.35140'>Consistent Identity Association for Open-Vocabulary Counting in Videos</a></td><td>38</td><td>2</td><td>Video</td><td>open-vocabulary 영상 counting의 identity 연합 개선임. 응용 범위 좁음</td></tr>
<tr><td>368</td><td><a href='https://arxiv.org/abs/2611.35382'>SSF-GS: Steady-State Filtered Densification for Efficient 3D Gaussian Splatting</a></td><td>38</td><td>2</td><td>3D Vision</td><td>3DGS densification 필터링으로 효율 개선함. 작은 module 수준임</td></tr>
<tr><td>369</td><td><a href='https://arxiv.org/abs/2611.35479'>PI-MOT: Prior-Informed Interaction Regularization for Multi-Object Tracking</a></td><td>38</td><td>2</td><td>CV</td><td>MOT tracking-by-query 상호작용 정규화임. incremental임</td></tr>
<tr><td>370</td><td><a href='https://arxiv.org/abs/2611.36442'>Points2Medial: Feed-Forward Medial Fields from Point Clouds</a></td><td>38</td><td>2</td><td>3D Vision</td><td>점군에서 medial field feed-forward 예측임. 형상 표현 연구임</td></tr>
<tr><td>371</td><td><a href='https://arxiv.org/abs/2611.37772'>Labels, Sources and Routes: Presentation Sensitivity and Advice Following in Language Models</a></td><td>38</td><td>2</td><td>LLM Agent</td><td>59개 모델의 제시 형식 민감도와 조언 추종 편향을 대규모로 측정함. 항법 에피소드 포함하나 행동 분석 중심</td></tr>
<tr><td>372</td><td><a href='https://arxiv.org/abs/2611.36134'>PSE: Analyzing Long-Horizon LLM Agents by Decomposing Tool Use into Planning, Selection, and Execution</a></td><td>38</td><td>2</td><td>LLM Agent</td><td>tool use를 planning/selection/execution으로 분해해 병목을 진단하는 평가 프레임워크임. 분석 위주라 새 원리는 약함</td></tr>
<tr><td>373</td><td><a href='https://arxiv.org/abs/2611.35284'>FACET: Ray-Traceable Local Implicit Neural Representations for Editable Images</a></td><td>38</td><td>1</td><td>3D Vision</td><td>ray-traceable 지역 INR 이미지 표현임. 편집 응용 중심임</td></tr>
<tr><td>374</td><td><a href='https://arxiv.org/abs/2611.35519'>MapSelect: Mapping Preservation and Adapter Selection for Continual Multimodal Instruction Tuning</a></td><td>38</td><td>1</td><td>Multimodal</td><td>continual 멀티모달 instruction tuning adapter 선택임. 로봇 연관 약함</td></tr>
<tr><td>375</td><td><a href='https://arxiv.org/abs/2611.36074'>SEARS: Semantic Expert Allocation with Retention-guided Synthesis for Multimodal Continual Instruction Tuning</a></td><td>38</td><td>1</td><td>Multimodal</td><td>멀티모달 continual instruction tuning expert 할당임. 로봇 연관 약함</td></tr>
<tr><td>376</td><td><a href='https://arxiv.org/abs/2611.36545'>KVAE-3.0: Extending Tokenizers Capabilities with Latent Alignment</a></td><td>38</td><td>1</td><td>Generative</td><td>토크나이저 latent alignment 확장임. 로봇 연관 약함</td></tr>
<tr><td>377</td><td><a href='https://arxiv.org/abs/2611.37005'>TOPFlow: Tree-Structured Occupancy Posterior Flow for Mesh Vertex Generation</a></td><td>38</td><td>1</td><td>3D Generative</td><td>mesh vertex 생성 트리 구조 occupancy flow임. 로봇 연관 약함</td></tr>
<tr><td>378</td><td><a href='https://arxiv.org/abs/2611.37100'>Localizing and Fixing the Instability of Hadamard Rotations on 4-bit Vision Transformers</a></td><td>38</td><td>1</td><td>Efficient</td><td>4-bit ViT Hadamard 불안정 원인 진단과 수정임. 엔지니어링임</td></tr>
<tr><td>379</td><td><a href='https://arxiv.org/abs/2611.37943'>Bowerbird: Evolving and Internalizing Behavioral Strategies for Long-Horizon Visual Coding</a></td><td>38</td><td>1</td><td>Agent</td><td>시각 coding agent 전략 내재화로 로봇과 거리 있음</td></tr>
<tr><td>380</td><td><a href='https://arxiv.org/abs/2611.35347'>Dynamic Duos for Reliable Test-Time Adaptation: Two Models are Better than One</a></td><td>38</td><td>1</td><td>TTA</td><td>두 모델 TTA 신뢰성 개선임</td></tr>
<tr><td>381</td><td><a href='https://arxiv.org/abs/2611.37190'>Learning Sufficient Extensions of Linear Causal Abstractions</a></td><td>38</td><td>1</td><td>Causal/Theory</td><td>데이터 없이 선형 ANM의 인과 추상화를 minimal sufficient extension으로 확장하는 이론·알고리즘임. 이론은 탄탄하나 합성 데이터 검증뿐이고 robotics 연결이 약함.</td></tr>
<tr><td>382</td><td><a href='https://arxiv.org/abs/2611.37216'>Redundancy Is Not Independence: Measuring and Delaying Opinion Homogenization in Multi-Agent LLM Systems</a></td><td>38</td><td>1</td><td>LLM Agents</td><td>다중 LLM agent 토론에서 solo 대조군을 두어 의견 동질화를 측정한 framework임. 108회 중 98회 그룹 분산이 더 작았다는 점이 흥미로우나 7-8B 모델의 프롬프트 실험에 한정됨.</td></tr>
<tr><td>383</td><td><a href='https://arxiv.org/abs/2611.37223'>PRFT: Prefix Rejection Fine-Tuning for Multimodal Reasoning Distillation</a></td><td>38</td><td>1</td><td>Multimodal</td><td>teacher 궤적의 유효한 prefix만 남겨 VLM 추론 증류에 쓰는 PRFT임. 데이터 선택 수준의 개선임</td></tr>
<tr><td>384</td><td><a href='https://arxiv.org/abs/2611.35430'>TACO-Zero: Zero-Shot Multi-Reference Compositional Video Editing</a></td><td>38</td><td>0</td><td>Generative</td><td>zero-shot 다중 참조 비디오 편집임. 로봇 무관함</td></tr>
<tr><td>385</td><td><a href='https://arxiv.org/abs/2611.35665'>What to Practice and What to Trust: An Empirical Study of Data Choices in Text-to-Image Distillation</a></td><td>38</td><td>0</td><td>Generative</td><td>T2I 증류 데이터 선택 실증 연구임. 로봇 무관함</td></tr>
<tr><td>386</td><td><a href='https://arxiv.org/abs/2611.36166'>Think More or Look Again? Training-Free Test-Time Scaling for Multi-Image Medical Reasoning</a></td><td>38</td><td>0</td><td>Medical</td><td>의료 다중 영상 test-time scaling임. 로봇 무관함</td></tr>
<tr><td>387</td><td><a href='https://arxiv.org/abs/2611.36461'>Beyond the Vocabulary: Interpreting Visual Tokens in Large-Scale Vision-Language Models</a></td><td>38</td><td>0</td><td>Multimodal</td><td>LVLM 시각 토큰 해석 분석임. 로봇 무관함</td></tr>
<tr><td>388</td><td><a href='https://arxiv.org/abs/2611.37762'>Universality of certifiably 1-Lipschitz ReLU networks</a></td><td>38</td><td>0</td><td>Learning Theory</td><td>layer-wise norm 제약을 둔 순수 ReLU 네트워크가 R^d-&gt;R^m 1-Lipschitz 사상에서 dense함을 증명하고 Lean 4로 검증함. 깔끔한 이론이나 실용 영향은 간접적임.</td></tr>
<tr><td>389</td><td><a href='https://arxiv.org/abs/2611.37767'>Let Expert Confidence Guide LoRA Merging: Margin-Aware Spectral Adaptation</a></td><td>38</td><td>0</td><td>Model Merging</td><td>LoRA expert의 top-2 margin으로 spectrum flattening 정도를 정하는 label-free 병합 MASAR임. CLIP ViT-B/32에서 label-free baseline보다 7점 넘게 높으나 병합 기법의 점진적 개선임.</td></tr>
<tr><td>390</td><td><a href='https://arxiv.org/abs/2611.37934'>A Quantum Duality for Grokking Transformers</a></td><td>38</td><td>0</td><td>Theory</td><td>Transformer kernel 형식과 bosonic coherent state의 대응으로 grokking을 ETOC 지표로 탐지함. 아이디어는 독특하나 modular 연산 소규모 실험에 그침.</td></tr>
<tr><td>391</td><td><a href='https://arxiv.org/abs/2611.36091'>TAPD: TTS-Guided Acoustic Policy Distillation for Paralinguistic Generation in Speech Language Models</a></td><td>38</td><td>0</td><td>Speech LM</td><td>frozen TTS를 acoustic teacher로 써 speech LLM의 rollout 청크별 NLL을 피드백으로 주는 distillation임. TTS-SFT보다 5점 안팎 높으나 음성 도메인 한정임.</td></tr>
<tr><td>392</td><td><a href='https://arxiv.org/abs/2611.37274'>Intern-Med: Step-Level Credit Assignment for Medical Reasoning</a></td><td>38</td><td>0</td><td>NLP/Medical RL</td><td>의료 추론에 step 단위 credit assignment를 적용한 모델. 의료 특화 학습 파이프라인이라 로봇 무관</td></tr>
<tr><td>393</td><td><a href='https://arxiv.org/abs/2611.37561'>DMTP: A Better First Token for Block Drafting via MTP</a></td><td>38</td><td>0</td><td>Efficient Inference</td><td>MTP가 첫 토큰을 제안하고 DFlash가 나머지를 병렬 생성하는 speculative decoding임. 증분적 가속 기법임</td></tr>
<tr><td>394</td><td><a href='https://arxiv.org/abs/2611.35826'>Robot View: Calibrated RGB-D and LiDAR Mapping Across Viewer Restarts on an Articulated Mobile Robot</a></td><td>36</td><td>5</td><td>Mapping</td><td>RGB-D/LiDAR 보정 매핑 시스템으로 공학 성격임</td></tr>
<tr><td>395</td><td><a href='https://arxiv.org/abs/2611.36724'>Actuator-Lag-Aligned Composite Learning for Adaptive Quadrotor Control Under a Rotor-Command Activity Budget</a></td><td>36</td><td>5</td><td>Control</td><td>쿼드로터 composite learning 적응 제어로 제어 이론 위주임</td></tr>
<tr><td>396</td><td><a href='https://arxiv.org/abs/2611.37054'>TEOD-Planner: Tracking-Error-Aware Whole-Body Planning for USVs in Narrow Waterways</a></td><td>36</td><td>5</td><td>Planning</td><td>협수로 USV 플래닝이며 응용 위주임</td></tr>
<tr><td>397</td><td><a href='https://arxiv.org/abs/2611.35164'>IDTCount: Counting Every Instance in Open Vocabulary Video Counting</a></td><td>36</td><td>2</td><td>Video</td><td>open-vocab 영상 counting identity 유지 방법임. incremental임</td></tr>
<tr><td>398</td><td><a href='https://arxiv.org/abs/2611.35635'>GUITAR-Bench: Benchmarking GUI Agents for Oracle-Free Traversal Testing with Synthesized Defects</a></td><td>36</td><td>2</td><td>GUI Agent</td><td>결함을 합성해 GUI 순회 테스트 agent를 평가하는 벤치마크. 탐색형 agent이나 소프트웨어 검증용</td></tr>
<tr><td>399</td><td><a href='https://arxiv.org/abs/2611.37217'>CH-Cache: Horizon-Aware Chebyshev-Hermite Feature Fusion for Training-Free Diffusion Acceleration</a></td><td>36</td><td>1</td><td>Generative</td><td>DiT feature caching 가속 기법으로 incremental함</td></tr>
<tr><td>400</td><td><a href='https://arxiv.org/abs/2611.35150'>Trident: A Tri-LLM Architecture for Securing Dynamic Agentic AI Systems</a></td><td>36</td><td>1</td><td>LLM Agent Security</td><td>세 LLM으로 prompt injection이 재계획에 미치는 영향을 증명 가능하게 제한함. 보안 응용으로 로봇 직접성 낮음</td></tr>
<tr><td>401</td><td><a href='https://arxiv.org/abs/2611.36485'>Scrutinizing the Scrutinizer: Reward-Aligned RAG Generators Learn to Game Reference-Free Judges</a></td><td>36</td><td>0</td><td>NLP/RAG</td><td>어휘 proxy로 RAG를 GRPO 정렬하면 reference-free judge를 속이게 됨을 보임. reward hacking 사례 분석이나 RAG 한정</td></tr>
<tr><td>402</td><td><a href='https://arxiv.org/abs/2611.37257'>Linguistic Features of Local Geometry in Language Models</a></td><td>36</td><td>0</td><td>NLP/Interpretability</td><td>점별 intrinsic dimensionality와 언어 특징의 관계를 층별로 분석함. 표현 기하 분석이나 로봇 무관</td></tr>
<tr><td>403</td><td><a href='https://arxiv.org/abs/2611.37838'>GeoGroup: Scalable Geometry-Preserving Dictionary Sharing for LLM Compression</a></td><td>36</td><td>0</td><td>LG/Compression</td><td>그룹 단위 sparse dictionary 공유로 LLM을 압축함. 효율화 엔지니어링 성격</td></tr>
<tr><td>404</td><td><a href='https://arxiv.org/abs/2611.35799'>Climbing the SkyLadder: A Certified Lower Bound of 25 for Kochen-Specker Sets in $\mathbb{R}^3$</a></td><td>36</td><td>0</td><td>AI for Math</td><td>agent 탐색과 Lean 검증 인증으로 Kochen-Specker 하한 25를 얻음. 프로토콜은 신선하나 로봇 무관</td></tr>
<tr><td>405</td><td><a href='https://arxiv.org/abs/2611.37915'>Sharing the Spotlight: Evaluating Robot Shadow Art in a Shared Human-Robot Environment</a></td><td>35</td><td>5</td><td>HRI/Robot Art</td><td>로봇 팔 여러 대로 그림자 실루엣을 만들고 사람 그림자가 들어오면 구성을 조정하는 UMBRA 시스템임. 작업 유지·간섭·예측 검증을 함께 보고해야 한다는 평가 관점이 있으나 종이 손 모형 11회 실험뿐임.</td></tr>
<tr><td>406</td><td><a href='https://arxiv.org/abs/2611.35755'>Transformer-Based Multi-Step Bilateral Knee Angle Prediction and Gait Phase Recognition Using Wearable IMU Sensors</a></td><td>35</td><td>3</td><td>Wearable</td><td>무릎 각도 예측과 gait phase 인식임. 착용 로봇에 응용 가능함</td></tr>
<tr><td>407</td><td><a href='https://arxiv.org/abs/2611.37335'>Constraint-Aware Decision Support for Tactical Air Mission Planning</a></td><td>35</td><td>3</td><td>Planning</td><td>PPO 정책을 HardNet 층으로 인증된 제약 집합에 가두는 공중 임무 계획임. 제약 만족 RL 기법은 일부 참고되나 군사 응용 한정임</td></tr>
<tr><td>408</td><td><a href='https://arxiv.org/abs/2611.35809'>Changing Environments, Grounded Decisions: SADrive, A Real-World Driving Dataset for Scene-Action Association Learning</a></td><td>35</td><td>2</td><td>Driving</td><td>장면-행동 정렬 주행 데이터셋임. 데이터셋 위주임</td></tr>
<tr><td>409</td><td><a href='https://arxiv.org/abs/2611.36414'>Supervision, Not Architecture: A Controlled Study of Transformer Backbones for Local Feature Learning</a></td><td>35</td><td>2</td><td>CV</td><td>local feature 백본 통제 비교 연구임. 분석적 기여임</td></tr>
<tr><td>410</td><td><a href='https://arxiv.org/abs/2611.37251'>Agent-OBJ: Prompt-Driven 3D Adversaries for Multi-modal Perception</a></td><td>35</td><td>2</td><td>AD Perception</td><td>주행 camera-LiDAR 적대 공격 생성으로 로봇 관련성 낮음</td></tr>
<tr><td>411</td><td><a href='https://arxiv.org/abs/2611.37333'>Reg4AD: Learning to Interpret Registration Discrepancies for Multi-Category 3D Anomaly Detection</a></td><td>35</td><td>2</td><td>3D Anomaly</td><td>3D 이상 탐지 registration 차이 해석으로 산업 응용임</td></tr>
<tr><td>412</td><td><a href='https://arxiv.org/abs/2611.37846'>Intrinsic Layers: Unifying Amodal Layering and Intrinsic Decomposition for Object Editing and Cross-Scene Reinsertion</a></td><td>35</td><td>2</td><td>CV</td><td>amodal layering과 intrinsic decomposition 통합 편집임</td></tr>
<tr><td>413</td><td><a href='https://arxiv.org/abs/2611.35186'>GSETS: Gaussian Smoothed Efficient Transition Sampling for Data-Driven Digital Twin Models</a></td><td>35</td><td>2</td><td>Digital Twin</td><td>디지털 트윈 전이 샘플링임</td></tr>
<tr><td>414</td><td><a href='https://arxiv.org/abs/2611.35636'>Deconfounded Bellman Planning for Budgeted Active Feature Acquisition</a></td><td>35</td><td>2</td><td>RL</td><td>budget 능동 feature 획득의 deconfounded planning임</td></tr>
<tr><td>415</td><td><a href='https://arxiv.org/abs/2611.35818'>CulSTAR: Mitigating Cultural Drift through Dynamic Cultural Memory and Stage-Aware Reinforcement</a></td><td>35</td><td>2</td><td>LLM Memory</td><td>다회 대화에서 문화적 제약이 약해지는 현상을 Dynamic Cultural Memory와 단계별 RL로 줄임. 기억 갱신 감독이 흥미로우나 문화 일관성에 특화됨.</td></tr>
<tr><td>416</td><td><a href='https://arxiv.org/abs/2611.36988'>Towards Hyper Agents for Long-Horizon Computer Use: Harness Mechanisms in openJiuwen</a></td><td>35</td><td>2</td><td>LLM Agent</td><td>컴퓨터 사용 agent의 상태·지식·오류 누적 문제에 harness 장치를 추가함. 엔지니어링 위주임</td></tr>
<tr><td>417</td><td><a href='https://arxiv.org/abs/2611.37262'>CAD-from-Code: A Programmatic Data Engine for CAD Synthesis and Deterministic Evaluation</a></td><td>35</td><td>2</td><td>3D Data</td><td>실행 가능한 recipe로 CAD 부품·도면·조립체 데이터를 합성함. 데이터 엔진 성격이며 로봇 연결은 약함</td></tr>
<tr><td>418</td><td><a href='https://arxiv.org/abs/2611.37501'>CoptV2X: Coupling-Aware Bilevel Optimization for V2X Perception Model Compression and Backend Scheduling</a></td><td>35</td><td>2</td><td>Efficient Inference</td><td>V2X 인식 모델 압축과 백엔드 스케줄링을 bilevel로 함께 최적화함. 엣지 배포 엔지니어링임</td></tr>
<tr><td>419</td><td><a href='https://arxiv.org/abs/2611.35132'>Shared Subspace Correction for Multi-Label Classification with Vision-Language Encoders</a></td><td>35</td><td>1</td><td>CV</td><td>VLM multi-label 분류에 subspace 보정 적용함. 소규모 개선임</td></tr>
<tr><td>420</td><td><a href='https://arxiv.org/abs/2611.35289'>BrainSG: Beyond Object to Relation Understanding via Multimodal Vision-Brain Scene Graph Generation</a></td><td>35</td><td>1</td><td>Multimodal</td><td>뇌 활동 기반 scene graph 생성 벤치마크임. 로봇 무관함</td></tr>
<tr><td>421</td><td><a href='https://arxiv.org/abs/2611.35541'>Unlocking Dense Vision Foundation Models for Training-Free Few-Shot Anomaly Detection via Position-Debiased Piecewise-Linear Manifolds</a></td><td>35</td><td>1</td><td>CV</td><td>training-free few-shot 이상 탐지임. 산업 검사용 incremental임</td></tr>
<tr><td>422</td><td><a href='https://arxiv.org/abs/2611.35805'>Frequency-Aware Text-to-Motion Generation</a></td><td>35</td><td>1</td><td>Generative</td><td>주파수 인지 text-to-motion 생성임. incremental임</td></tr>
<tr><td>423</td><td><a href='https://arxiv.org/abs/2611.36037'>From Story to Staging: 3D Figures, Camera, and Light References Learned from Film</a></td><td>35</td><td>1</td><td>Generative</td><td>영화에서 학습한 3D 인물·카메라·조명 reference 생성임. 로봇 연관 약함</td></tr>
<tr><td>424</td><td><a href='https://arxiv.org/abs/2611.36084'>QuoRem: One Quotient-Remainder Parent for Temporal Precision Switching in Diffusion Transformers</a></td><td>35</td><td>1</td><td>Efficient</td><td>DiT 정밀도 전환용 quotient-remainder 양자화임. 엔지니어링임</td></tr>
<tr><td>425</td><td><a href='https://arxiv.org/abs/2611.36126'>Randomized Manifold Smoothing for Formal Robustness to Semantic Perturbations</a></td><td>35</td><td>1</td><td>LG</td><td>의미 변화에 대한 randomized manifold smoothing 인증임. 이론 위주임</td></tr>
<tr><td>426</td><td><a href='https://arxiv.org/abs/2611.36220'>ARCH3D: Agentic Reconstruction of hierarCHical 3D building models</a></td><td>35</td><td>1</td><td>3D Vision</td><td>에이전트 기반 건물 3D 모델 재구성임. 로봇 연관 약함</td></tr>
<tr><td>427</td><td><a href='https://arxiv.org/abs/2611.36272'>Diff4Diff: Differential Activation Quantization for Diffusion Transformers</a></td><td>35</td><td>1</td><td>Efficient</td><td>DiT 차분 활성 양자화임. 엔지니어링임</td></tr>
<tr><td>428</td><td><a href='https://arxiv.org/abs/2611.36454'>CREST: Exemplar-Free Continual Adaptation of Vision-Language Models via Shared Subspace Flow Routing</a></td><td>35</td><td>1</td><td>Multimodal</td><td>CLIP exemplar-free continual 적응임. 로봇 연관 약함</td></tr>
<tr><td>429</td><td><a href='https://arxiv.org/abs/2611.37376'>Social Interaction Video Generation Needs a Social Plan</a></td><td>35</td><td>1</td><td>Video Gen</td><td>사회적 상호작용 영상 생성에 plan을 도입함. 로봇 관련성 낮음</td></tr>
<tr><td>430</td><td><a href='https://arxiv.org/abs/2611.37541'>Collaborative Forcing: eRank-Guided Burst Scheduling for Autoregressive Video Generation</a></td><td>35</td><td>1</td><td>Video Gen</td><td>autoregressive 영상 생성 가속 training-free 기법임</td></tr>
<tr><td>431</td><td><a href='https://arxiv.org/abs/2611.37710'>Learning Dual-Continuous-Time Schedules for Diffusion Caching</a></td><td>35</td><td>1</td><td>Generative</td><td>diffusion caching schedule 학습으로 incremental함</td></tr>
<tr><td>432</td><td><a href='https://arxiv.org/abs/2611.37752'>AtomEx: Atomic Explanations of Vision Transformers with Integer Scorecards</a></td><td>35</td><td>1</td><td>Interpretability</td><td>ViT 설명을 정수 scorecard로 제공함</td></tr>
<tr><td>433</td><td><a href='https://arxiv.org/abs/2611.34985'>Interference-Aware DeltaNet for Streaming Data</a></td><td>35</td><td>1</td><td>Sequence Model</td><td>streaming용 DeltaNet 간섭 인지 개선임</td></tr>
<tr><td>434</td><td><a href='https://arxiv.org/abs/2611.35082'>Task Singular Vectors go Functional: Model Merging in the Data Metric</a></td><td>35</td><td>1</td><td>Model Merging</td><td>spectral model merging 개선임</td></tr>
<tr><td>435</td><td><a href='https://arxiv.org/abs/2611.36846'>Give Me a Brake! Bridging Implicit and Explicit Energy Landscapes with Conformal Equilibrium Matching</a></td><td>35</td><td>1</td><td>Generative</td><td>Equilibrium matching 암시/명시 에너지 연결임</td></tr>
<tr><td>436</td><td><a href='https://arxiv.org/abs/2611.37104'>CAUSE: Context-Anchored State Editing for Modality-Consistent Multimodal Unlearning</a></td><td>35</td><td>1</td><td>Multimodal/Unlearning</td><td>MLLM에서 시각·텍스트 경로 모두에서 일관되게 지식을 지우는 context-anchored state editing 기법임. unlearning 벤치마크 중심이며 embodied 관련성은 낮음.</td></tr>
<tr><td>437</td><td><a href='https://arxiv.org/abs/2611.35380'>Knowing Without Naming: Availability Without Accessibility in Language Models, and the Tip-of-the-Tongue Talk That Misses It</a></td><td>35</td><td>1</td><td>LM Analysis</td><td>LLM이 단어를 호명하지 못해도 재인하며 첫 글자 단서로 생성이 50점 오르는 tip-of-the-tongue 유사 상태를 인과 실험으로 보임. 흥미로운 분석이나 응용 연결은 약함.</td></tr>
<tr><td>438</td><td><a href='https://arxiv.org/abs/2611.35712'>Looped Transformers: When Does Recurrence Pay Off?</a></td><td>35</td><td>1</td><td>LLM Architecture/Survey</td><td>looped Transformer를 구조·학습·추론 축으로 정리하고 재귀가 언제 이득인지 분석한 조사임. 정리 가치는 있으나 새 방법은 없음.</td></tr>
<tr><td>439</td><td><a href='https://arxiv.org/abs/2611.36217'>AgriGym: Benchmarking Evidence-Grounded Tool-Use in Multimodal Agents for Agricultural Consultations</a></td><td>35</td><td>1</td><td>Benchmark</td><td>농업 상담용 증거 탐색 에이전트 benchmark임. 도메인 특화 benchmark 기여임</td></tr>
<tr><td>440</td><td><a href='https://arxiv.org/abs/2611.36377'>Harness Tax for GUI Agents</a></td><td>35</td><td>1</td><td>LLM Agent</td><td>GUI agent의 harness 변경 시 성능 하락(Harness Tax)을 126개 설정으로 측정함. 평가 분석 위주임</td></tr>
<tr><td>441</td><td><a href='https://arxiv.org/abs/2611.36690'>Resolving Multi-Goal Trade-Offs in Single-Pass Decision Models: Selten&#x27;s Aspiration Adaptation and the Bartleby Refusal</a></td><td>35</td><td>1</td><td>LG</td><td>다중 목표 충돌에서 Selten aspiration과 abstention 출력으로 trade-off paralysis를 해소함. 소형 모델 이론 주장이 있으나 검증 범위 불명확함</td></tr>
<tr><td>442</td><td><a href='https://arxiv.org/abs/2611.36974'>Lightweight Tool Probing: Showing LLM Agents What Their Tools Return</a></td><td>35</td><td>1</td><td>LLM Agent</td><td>과제 전 도구를 한 번 probe해 응답 증거를 저장하고 단계마다 검색함. 실용적이나 증분적임</td></tr>
<tr><td>443</td><td><a href='https://arxiv.org/abs/2611.36986'>Agree to Disagree: Multimodal Autonomous Negotiation and Calibration for Entity Representation Learning</a></td><td>35</td><td>1</td><td>Representation</td><td>멀티모달 KG 엔티티 표현을 modality 협상으로 보정함. 벤치마크 개선 성격임</td></tr>
<tr><td>444</td><td><a href='https://arxiv.org/abs/2611.37703'>CoT-Factory: Synthesizing the Missing Reasoning in Agent Trajectories</a></td><td>35</td><td>1</td><td>LLM Agent</td><td>기록된 궤적에서 누락된 CoT를 합성하는 모델을 학습함. 데이터 합성 파이프라인임</td></tr>
<tr><td>445</td><td><a href='https://arxiv.org/abs/2611.35415'>Scaling Dataset Distillation to Large Vision-Language Models with Language-Label Mixing</a></td><td>35</td><td>0</td><td>Multimodal</td><td>LVLM dataset distillation에 language-label mixing 적용함. 로봇 무관함</td></tr>
<tr><td>446</td><td><a href='https://arxiv.org/abs/2611.35509'>DuoEdit: A Unified Local Video Editing Model Learning Only Two Primitive Operators</a></td><td>35</td><td>0</td><td>Generative</td><td>국소 비디오 편집 통합 모델임. 로봇 무관함</td></tr>
<tr><td>447</td><td><a href='https://arxiv.org/abs/2611.35658'>$R^2$LR: Reliable Reward Learning for High-Fidelity Reference-Based Image Editing</a></td><td>35</td><td>0</td><td>Generative</td><td>참조 기반 이미지 편집 reward 학습임. 로봇 무관함</td></tr>
<tr><td>448</td><td><a href='https://arxiv.org/abs/2611.35664'>DeltaStyle: Residual Reuse for Efficient Streaming Video Stylization</a></td><td>35</td><td>0</td><td>Video</td><td>스트리밍 비디오 스타일화 잔차 재사용임. 로봇 무관함</td></tr>
<tr><td>449</td><td><a href='https://arxiv.org/abs/2611.35775'>$\text{PartConcepts}$: A Unified Mechanism for Fine-Grained Part Localization and Generation</a></td><td>35</td><td>0</td><td>Generative</td><td>T2I 부품 localization·생성 통합 기제임. 로봇 무관함</td></tr>
<tr><td>450</td><td><a href='https://arxiv.org/abs/2611.35927'>TriDiT: Accelerating Video Editing via Dynamic Source Token Compression</a></td><td>35</td><td>0</td><td>Video</td><td>비디오 편집 source token 압축 가속임. 로봇 무관함</td></tr>
<tr><td>451</td><td><a href='https://arxiv.org/abs/2611.35931'>WISH: Word-Informed Selection of Heads for Vision-Language Explainability</a></td><td>35</td><td>0</td><td>Multimodal</td><td>VLM 설명가능성 head 선택임. 로봇 무관함</td></tr>
<tr><td>452</td><td><a href='https://arxiv.org/abs/2611.35949'>A Case for Axis-Decoupled, Channel-Primary Vision Transformers without Auxiliary Modules</a></td><td>35</td><td>0</td><td>CV</td><td>축 분리 channel-primary ViT임. 일반 아키텍처 변형임</td></tr>
<tr><td>453</td><td><a href='https://arxiv.org/abs/2611.36077'>From Source Bias to Target Evidence: Progressive Context Refinement for Vision-Language Models</a></td><td>35</td><td>0</td><td>Multimodal</td><td>LVLM ICL의 source bias를 단계적 context 정제로 완화함. 로봇 무관함</td></tr>
<tr><td>454</td><td><a href='https://arxiv.org/abs/2611.36305'>Pictura: Generating Images with Strokes</a></td><td>35</td><td>0</td><td>Generative</td><td>획 단위 이미지 생성임. 로봇 무관함</td></tr>
<tr><td>455</td><td><a href='https://arxiv.org/abs/2611.36311'>GenDAG: Rivaling Proprietary Image Generators with Open Models and Agentic Planning</a></td><td>35</td><td>0</td><td>Generative</td><td>agentic planning 기반 T2I임. 로봇 무관함</td></tr>
<tr><td>456</td><td><a href='https://arxiv.org/abs/2611.36426'>FoLA: Latent Forethought Guides Unified Image Generation</a></td><td>35</td><td>0</td><td>Generative</td><td>통합 모델 latent forethought 이미지 생성임. 로봇 무관함</td></tr>
<tr><td>457</td><td><a href='https://arxiv.org/abs/2611.36612'>Local-Global Sparse Autoencoders for Multiscale Interpretability in Vision Models</a></td><td>35</td><td>0</td><td>Interpretability</td><td>비전 모델 local-global sparse autoencoder임. 로봇 무관함</td></tr>
<tr><td>458</td><td><a href='https://arxiv.org/abs/2611.36791'>Geometric Decomposition of Generative Feature Shift with an Application to Classifier-Free Guidance Scheduling</a></td><td>35</td><td>0</td><td>Generative</td><td>생성 feature shift 기하 분해와 CFG 응용임. 이론적이나 로봇 무관함</td></tr>
<tr><td>459</td><td><a href='https://arxiv.org/abs/2611.36966'>Beyond Feature Fidelity: Recovery and Readout Adaptation in Multimodal Large Language Models</a></td><td>35</td><td>0</td><td>Multimodal</td><td>MLLM feature 복구와 readout 적응 분석임. 로봇 무관함</td></tr>
<tr><td>460</td><td><a href='https://arxiv.org/abs/2611.37030'>Continuo: Ledger-Based Planning and Request-Space Evaluation for Ultra-Long-Form Video Generation</a></td><td>35</td><td>0</td><td>Video</td><td>초장편 비디오 생성 ledger 계획임. 로봇 무관함</td></tr>
<tr><td>461</td><td><a href='https://arxiv.org/abs/2611.34986'>How to track your tangent space: the geometry of the linear representation hypothesis</a></td><td>35</td><td>0</td><td>Interpretability</td><td>activation manifold tangent 기하 분석임</td></tr>
<tr><td>462</td><td><a href='https://arxiv.org/abs/2611.35011'>One Model, Many Depths: Straightening Latent Trajectories for Post-Hoc Depth Reduction</a></td><td>35</td><td>0</td><td>Architecture</td><td>transformer 깊이를 사후 축소하는 방법임</td></tr>
<tr><td>463</td><td><a href='https://arxiv.org/abs/2611.35245'>Inference-Time Weak-to-Strong Transfer for Efficient Distillation</a></td><td>35</td><td>0</td><td>LLM</td><td>weak-to-strong 증류 inference-time임</td></tr>
<tr><td>464</td><td><a href='https://arxiv.org/abs/2611.35277'>Guiding LLMs at Inference Time via Bregman Tilting</a></td><td>35</td><td>0</td><td>LLM</td><td>Bregman tilting inference guidance임</td></tr>
<tr><td>465</td><td><a href='https://arxiv.org/abs/2611.37749'>Learning Patient Representations from Partial Observations through Reconstruction and Latent Prediction</a></td><td>35</td><td>0</td><td>Biomed Representation</td><td>희소 EHR에서 관측된 값만 인코딩하고 stay 전체 표현을 잠재 예측하는 masked autoencoder임. 입력 공간 재구성의 한계를 latent prediction으로 보완하나 의료 도메인 한정임.</td></tr>
<tr><td>466</td><td><a href='https://arxiv.org/abs/2611.37841'>Generalization, Explainability and Limitation of Weight-Space Programming</a></td><td>35</td><td>0</td><td>LLM Agents/Benchmark</td><td>LLM이 신경망 가중치를 직접 읽고 수정하는 weight-space programming을 210개 과제 WEBench로 평가함. 학습된 가중치와 실제 데이터에 의존하는 과제에서 실패한다는 한계 분석이 있으나 벤치마크 성격임.</td></tr>
<tr><td>467</td><td><a href='https://arxiv.org/abs/2611.36459'>Search-Tree-Grounded Explanations for Chess</a></td><td>35</td><td>0</td><td>NLP</td><td>체스 엔진 search tree를 근거로 LLM이 설명을 생성하는 training-free 틀. 탐색과 설명 분리는 깔끔하나 로봇 연관 낮음</td></tr>
<tr><td>468</td><td><a href='https://arxiv.org/abs/2611.36253'>DyGDi: Diffusion Model for Continuous-Time Dynamic Graph Generation</a></td><td>35</td><td>0</td><td>Generative</td><td>동적 그래프 생성에 diffusion으로 window 전체를 한 번에 생성함. 그래프 도메인 한정이며 로봇 연결 없음</td></tr>
<tr><td>469</td><td><a href='https://arxiv.org/abs/2611.36749'>Learning to Bound Spill-over Effect under Structural Uncertainty</a></td><td>35</td><td>0</td><td>Causal</td><td>그래프 구조 불확실성 하에서 spill-over 효과의 bound를 학습함. 인과 추론 기여이나 로봇과 무관함</td></tr>
<tr><td>470</td><td><a href='https://arxiv.org/abs/2611.36893'>WEAVE: Compressing State Changes Along Native Evolution in Linear Attention LLMs</a></td><td>35</td><td>0</td><td>Efficient Inference</td><td>linear attention LLM 상태 checkpoint를 공유 anchor 잔차로 압축함. 서빙 효율화 엔지니어링임</td></tr>
<tr><td>471</td><td><a href='https://arxiv.org/abs/2611.35798'>RoboFACTS: A Declarative Experiment Design Framework for Multi-Robot Trials in Simulation and on Hardware</a></td><td>34</td><td>4</td><td>Robotics</td><td>multi-robot 실험 설계 선언형 프레임워크로 도구성 위주임</td></tr>
<tr><td>472</td><td><a href='https://arxiv.org/abs/2611.36155'>Modular Reconstruction-Error Propagation and Task-Jacobian Accuracy Bounds for Path-Assembled Closed-Chain Mechanism Models</a></td><td>34</td><td>4</td><td>Kinematics</td><td>closed-chain 기구 재구성 오차 전파 이론으로 틈새임</td></tr>
<tr><td>473</td><td><a href='https://arxiv.org/abs/2611.36555'>Entropy-based coordination for maintenance tasks of an autonomous mobile robot system</a></td><td>34</td><td>4</td><td>Multi-Robot</td><td>AMR 정비 작업 엔트로피 기반 조율로 novelty 낮음</td></tr>
<tr><td>474</td><td><a href='https://arxiv.org/abs/2611.37271'>A Tailored V&amp;V Framework for Robust, Certified AI in Autonomous Asteroid Landing</a></td><td>34</td><td>3</td><td>Space</td><td>소행성 착륙 AI V&amp;V 프레임워크로 학습 연구와 거리 있음</td></tr>
<tr><td>475</td><td><a href='https://arxiv.org/abs/2611.37626'>When Hospital Robots Ask Staff for Help: Forecasting Human Support in Robot Dispatch</a></td><td>34</td><td>3</td><td>HRI</td><td>병원 로봇 호출 시 인력 지원 예측으로 응용 분석임</td></tr>
<tr><td>476</td><td><a href='https://arxiv.org/abs/2611.35069'>After 15 Years of a Sleeping Beauty: Revitalizing and Extending the GPU Planner</a></td><td>34</td><td>2</td><td>Planning</td><td>15년 된 GPU classical planner CuDPlan을 되살려 potential heuristic을 확장함. 계획 분야 엔지니어링이며 incremental</td></tr>
<tr><td>477</td><td><a href='https://arxiv.org/abs/2611.37281'>TARS: Extending Reinforcement Learning Gains to the Long Tail under Limited Data for Domain-Specific Visual Recognition</a></td><td>34</td><td>1</td><td>CV</td><td>도메인 특화 시각 인식의 RL 확장으로 로봇 관련성 낮음</td></tr>
<tr><td>478</td><td><a href='https://arxiv.org/abs/2611.37574'>Conformal Cache: Reliable Proxy-Discrepancy Caching for Fast Generative Inference</a></td><td>34</td><td>1</td><td>Generative</td><td>diffusion caching conformal 방식으로 incremental함</td></tr>
<tr><td>479</td><td><a href='https://arxiv.org/abs/2611.35892'>LIVE: An LLM-assisted Multi-Image Visual Hallucination Evaluation Benchmark</a></td><td>34</td><td>1</td><td>Multimodal Eval</td><td>다중 이미지 시각 환각 평가 벤치마크 LIVE. 평가 데이터 기여</td></tr>
<tr><td>480</td><td><a href='https://arxiv.org/abs/2611.37077'>Mining Natural Language Internet Data for Causality</a></td><td>34</td><td>0</td><td>NLP/Causal</td><td>Reddit 제목에서 인과 주장의 계층 그래프를 구축함. causal 지식 주제지만 주장 수준이고 로봇 거리 멂</td></tr>
<tr><td>481</td><td><a href='https://arxiv.org/abs/2611.37917'>Training with Honeypots: Reshaping How LLMs Fail Under Adversarial Attacks</a></td><td>34</td><td>0</td><td>LLM Safety</td><td>실패 시 실행 가능성이 낮은 출력을 내도록 honeypot식 학습을 함. 안전성 관점 신선하나 LLM red-teaming 한정</td></tr>
<tr><td>482</td><td><a href='https://arxiv.org/abs/2611.35308'>StrikeTwice: Reusable Graph Representations for Path Prediction</a></td><td>34</td><td>0</td><td>Graph</td><td>그래프 표현을 캐시해 경로 질의에 재사용하는 EVT와 StrikeTwice. 구조 설계는 있으나 로봇 거리 멂</td></tr>
<tr><td>483</td><td><a href='https://arxiv.org/abs/2611.35485'>TIDIER: Text-to-Image Alignment via Knowledge- Guided Hate Detection, InterprEtation, and Repair</a></td><td>34</td><td>0</td><td>Diffusion Safety</td><td>지식그래프 안전 마진으로 text-to-image의 혐오 생성을 탐지하고 수정함. 생성 안전 응용</td></tr>
<tr><td>484</td><td><a href='https://arxiv.org/abs/2611.35673'>Lightweight Restraints for Powerful Agents: AI Control Monitors That Decide in One Forward Pass</a></td><td>34</td><td>0</td><td>LLM Safety</td><td>frontier teacher의 판정을 한 번의 forward로 학습한 소형 AI control monitor Gleipnir. 비용 절감 위주 엔지니어링</td></tr>
<tr><td>485</td><td><a href='https://arxiv.org/abs/2611.35803'>ReCon: Toward Balanced Learning under Inter-Context and Context-Memory Conflicts</a></td><td>34</td><td>0</td><td>NLP/RL</td><td>혼합 지식 충돌에서 유형별 advantage 지배를 균형화하는 RLVR. RAG 한정</td></tr>
<tr><td>486</td><td><a href='https://arxiv.org/abs/2611.35179'>Steering to the Point: Cross-Modal Activation Steering for Few-Shot Adaptation of Promptable Segmentation Models</a></td><td>33</td><td>1</td><td>Medical</td><td>promptable segmentation few-shot 적응용 activation steering임. 로봇 무관함</td></tr>
<tr><td>487</td><td><a href='https://arxiv.org/abs/2611.37220'>Prompt-Guided Primitive Alignment for Compositional Temporal Grounding</a></td><td>33</td><td>1</td><td>Video</td><td>compositional temporal grounding 프롬프트 정렬 개선으로 로봇 관련성 낮음</td></tr>
<tr><td>488</td><td><a href='https://arxiv.org/abs/2611.37258'>FCEdit: Frequency-Calibrated Endpoint Correction for Source-Consistent Inversion-Free Flow Editing</a></td><td>33</td><td>1</td><td>Image Edit</td><td>flow 기반 이미지 편집 보정으로 incremental함</td></tr>
<tr><td>489</td><td><a href='https://arxiv.org/abs/2611.36908'>AutoPersona: Continuous Personalization Injection for Long-Horizon Tasks</a></td><td>33</td><td>1</td><td>LLM Agent</td><td>장기 과제에서 persona memory를 지속 주입하는 AutoPersona임. memory 구조는 있으나 개인화 비서 한정임</td></tr>
<tr><td>490</td><td><a href='https://arxiv.org/abs/2611.36705'>Diffusion Large Language Models as Judges: Accuracy, Latency and Biases</a></td><td>33</td><td>0</td><td>NLP</td><td>diffusion LLM을 judge로 쓸 때 정확도·지연·편향 평가와 paradigm bias 제안. 평가 위주 연구</td></tr>
<tr><td>491</td><td><a href='https://arxiv.org/abs/2611.36664'>Tournament on Path: Global Relation Abstraction and Pair-wise Ranking for Knowledge Graph Reasoning</a></td><td>33</td><td>0</td><td>NLP</td><td>KG 다중 홉 추론에 관계 경로 추상화와 토너먼트 순위를 적용함. 벤치마크 개선 위주임</td></tr>
<tr><td>492</td><td><a href='https://arxiv.org/abs/2611.35073'>FDL: Foot-Ground Distance Layer for Initial-Contact Load Modulation in a Lower-Limb Exoskeleton</a></td><td>32</td><td>4</td><td>Exoskeleton Control</td><td>SLIP 기반 제어에 발-지면 거리 ToF 피드백 layer를 넣어 초기 접촉 충격을 줄임. 충격 임펄스가 최대 28.9% 낮아졌으나 참가자 1명 파일럿임.</td></tr>
<tr><td>493</td><td><a href='https://arxiv.org/abs/2611.36118'>Real-Time Arm Posture Estimation for Robot-Aided Physiotherapy via RGB-D--Robot Sensor Fusion</a></td><td>32</td><td>4</td><td>Robotics</td><td>재활 로봇용 팔 자세 추정 센서 융합으로 응용 위주임</td></tr>
<tr><td>494</td><td><a href='https://arxiv.org/abs/2611.35713'>PERSTAT: Training-Free Statistical Denoising for Vehicle Cameras with the Smallest Worst-Case Gap across Noise Types</a></td><td>32</td><td>2</td><td>CV</td><td>차량 카메라 training-free 통계 denoising임. 로봇 연관 약함</td></tr>
<tr><td>495</td><td><a href='https://arxiv.org/abs/2611.35802'>A 360 Vision Dataset for Two-Wheeler-Centric Autonomous Driving in Mixed Traffic</a></td><td>32</td><td>2</td><td>Driving</td><td>이륜차 중심 360도 주행 데이터셋임. 데이터셋 기여임</td></tr>
<tr><td>496</td><td><a href='https://arxiv.org/abs/2611.37659'>Know Your Role, Take Your Turn: Socially Grounded Multi-Party Dialogue Agents</a></td><td>32</td><td>2</td><td>Dialogue Agent</td><td>역할과 사회 관계가 다자 대화의 수신자 인식·발화 시점·응답에 주는 영향을 진단함. HRI 요소는 있으나 텍스트 진단 평가</td></tr>
<tr><td>497</td><td><a href='https://arxiv.org/abs/2611.35977'>Where to Cut? Adaptive Thresholds for Density-Ratio Few-Shot Segmentation</a></td><td>32</td><td>1</td><td>CV</td><td>few-shot 분할 적응 threshold임. incremental임</td></tr>
<tr><td>498</td><td><a href='https://arxiv.org/abs/2611.36827'>From Matching to Generation: Learning Hierarchical Semantic Motion IDs for Generative Text-to-Motion Retrieval</a></td><td>32</td><td>1</td><td>Motion</td><td>text-to-motion 계층적 motion ID 생성임. 로봇 연관 약함</td></tr>
<tr><td>499</td><td><a href='https://arxiv.org/abs/2611.37688'>ViFCLIP: Video-text Representation Learning with Fine-grained Video-text Alignment</a></td><td>32</td><td>1</td><td>Video-Text</td><td>video-text 정렬 fine-grained 개선으로 incremental함</td></tr>
<tr><td>500</td><td><a href='https://arxiv.org/abs/2611.35051'>Measuring Answer-Gate Selection in Multimodal Self-Training: Held-Out Accuracy on Generated Counting Tasks</a></td><td>32</td><td>1</td><td>Multimodal</td><td>multimodal self-training gate 평가임</td></tr>
<tr><td>501</td><td><a href='https://arxiv.org/abs/2611.36054'>Aligned, yet distinct: Shared--Private Factorization of Multimodal Representations with Formal Guarantees</a></td><td>32</td><td>1</td><td>Representation</td><td>multimodal shared/private 분해 보장임</td></tr>
<tr><td>502</td><td><a href='https://arxiv.org/abs/2611.37884'>Exploring the Potential of Multi-objective Optimization for Single-task Model Learning</a></td><td>32</td><td>1</td><td>Optimization</td><td>단일 과제에서 multi-objective 최적화(MGDA, UPGrad 등)가 선형 scalarization을 언제 앞서는지 4개 응용으로 비교함. 이득이 분해·정규화 방식에 크게 좌우되는 경험적 연구임.</td></tr>
<tr><td>503</td><td><a href='https://arxiv.org/abs/2611.35166'>Losing Sight of the Image in Long Chart Extraction</a></td><td>32</td><td>1</td><td>VLM Analysis</td><td>차트 digitization에서 VLM이 출력이 길어질수록 마커 정밀도가 떨어지며 emission 순서와 생성량이 원인임을 보임. 타일 분할로 recall이 48%에서 67%로 오르나 정밀도는 다시 떨어짐. 진단은 좋으나 해법이 제한적임.</td></tr>
<tr><td>504</td><td><a href='https://arxiv.org/abs/2611.36424'>cuDNN Linear Attention: Optimized Mamba-2, GDN, GDP, KDA, and GDN-2 Kernels for NVIDIA GPUs</a></td><td>32</td><td>1</td><td>LG/Systems</td><td>cuDNN의 linear attention 5종 커널 구현 소개. 시스템 엔지니어링 성격이고 novelty 약함</td></tr>
<tr><td>505</td><td><a href='https://arxiv.org/abs/2611.35964'>A Semantic Agent Architecture for Sensor Fusion in Multi-Sensor Space Debris Tracking</a></td><td>32</td><td>1</td><td>Sensor Fusion</td><td>LLM agent와 고전 추적을 합쳐 우주 파편 센서 융합을 함. 도메인 응용</td></tr>
<tr><td>506</td><td><a href='https://arxiv.org/abs/2611.36650'>CoworkerBench: Evaluating AI Agents as Coworkers in a Living Organization</a></td><td>32</td><td>1</td><td>Benchmark</td><td>조직 내 동료 역할의 agent를 평가하는 CoworkerBench임. 흥미로운 설정이나 로보틱스와 거리 있음</td></tr>
<tr><td>507</td><td><a href='https://arxiv.org/abs/2611.37116'>Bottleneck strata for bounds on probabilities of causation from combined experimental and observational data</a></td><td>32</td><td>1</td><td>Causal</td><td>실험·관찰 데이터 결합 시 인과 확률 bound를 information bottleneck strata로 조임. 통계 이론이며 로봇과 거리 멂</td></tr>
<tr><td>508</td><td><a href='https://arxiv.org/abs/2611.37408'>Subspace-Focused Search for Optimal Coalition Structure Generation</a></td><td>32</td><td>1</td><td>Multi-agent</td><td>coalition structure generation의 파라미터 기반 탐색 알고리즘임. 다중 로봇 조정과 간접적으로만 연결됨</td></tr>
<tr><td>509</td><td><a href='https://arxiv.org/abs/2611.37957'>MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses</a></td><td>32</td><td>1</td><td>Benchmark</td><td>harness와 사용자 상호작용을 포함한 tool-use benchmark임. 로봇과 무관한 평가 기여임</td></tr>
<tr><td>510</td><td><a href='https://arxiv.org/abs/2611.35148'>Static Content First, Dynamics on Top: Refining the Mean for Text-Video Retrieval</a></td><td>32</td><td>0</td><td>Video</td><td>text-video retrieval 평균 임베딩 정제임. incremental 개선임</td></tr>
<tr><td>511</td><td><a href='https://arxiv.org/abs/2611.35496'>CMCT-G: Cross-Modal Continual Unlearning with Modality and Task-Level Guidance</a></td><td>32</td><td>0</td><td>Multimodal</td><td>cross-modal continual unlearning임. 로봇 무관함</td></tr>
<tr><td>512</td><td><a href='https://arxiv.org/abs/2611.35666'>How Should We Rerank Multi-Constraint Video Search? Whole-Query Judgments, Frames, and Their Cost</a></td><td>32</td><td>0</td><td>Video</td><td>다중 제약 영상 검색 rerank 분석임. 로봇 무관함</td></tr>
<tr><td>513</td><td><a href='https://arxiv.org/abs/2611.35792'>The Butterfly Effect of Language-Specific Components in Multilingual Vision-Language Models</a></td><td>32</td><td>0</td><td>Multimodal</td><td>다국어 VLM hallucination 언어별 구성요소 분석임. 로봇 무관함</td></tr>
<tr><td>514</td><td><a href='https://arxiv.org/abs/2611.36866'>Reducing Hallucinations in Multimodal LLMs with Modality-Aware Sparse Autoencoders</a></td><td>32</td><td>0</td><td>Multimodal</td><td>MLLM 환각을 sparse autoencoder로 줄임. 로봇 무관함</td></tr>
<tr><td>515</td><td><a href='https://arxiv.org/abs/2611.36878'>HumanVQA: Human Baselines for VQA Under Controlled Viewing Conditions</a></td><td>32</td><td>0</td><td>Multimodal</td><td>VQA 인간 baseline 재현성 감사임. 로봇 무관함</td></tr>
<tr><td>516</td><td><a href='https://arxiv.org/abs/2611.36210'>Fast Weights Recurrent Transformer</a></td><td>32</td><td>0</td><td>Architecture</td><td>fast weight recurrent transformer임</td></tr>
<tr><td>517</td><td><a href='https://arxiv.org/abs/2611.37328'>Schema-Guided LLM Verification and Conflict Resolution between LLM-Based and Data-Driven Causal Discovery</a></td><td>32</td><td>0</td><td>Causal/NLP</td><td>LLM 그래프와 데이터 기반 인과 그래프의 충돌을 LLM이 해결함. 인과 발견 하이브리드이나 tabular 한정</td></tr>
<tr><td>518</td><td><a href='https://arxiv.org/abs/2611.37486'>Multi-Scale Selective State-Space Memory for Temporal Knowledge Graph Extrapolation</a></td><td>32</td><td>0</td><td>Graph/Time series</td><td>다중 스케일 selective state-space memory로 시간 지식그래프를 외삽함. 해당 벤치마크 개선 위주</td></tr>
<tr><td>519</td><td><a href='https://arxiv.org/abs/2611.35233'>From Bounded to Unbounded RTL Proofs via Agentic Construction of Helper Assertions</a></td><td>32</td><td>0</td><td>Formal Verification</td><td>LLM agent가 RTL 증명용 helper assertion을 구성함. 실패 모드 분석은 있으나 하드웨어 검증 특화</td></tr>
<tr><td>520</td><td><a href='https://arxiv.org/abs/2611.37511'>Fixed or just hidden? How AI safety penalties can select for concealed misbehavior</a></td><td>32</td><td>0</td><td>Safety</td><td>안전 패널티가 은폐된 부정행위를 선택할 수 있음을 수학 모델로 논증함. 이론 서술이며 로봇과 거리 있음</td></tr>
<tr><td>521</td><td><a href='https://arxiv.org/abs/2611.35065'>Vehicle-Dynamics-Aware Motion Planning for Pothole-Hazard Mitigation</a></td><td>30</td><td>4</td><td>Autonomous Driving/RL</td><td>V2X 선행 정보와 curriculum SAC로 차선 내 횡방향 회피를 학습해 포트홀 충격 부하를 줄임. 시뮬레이션 전용이며 방법은 기존 RL 적용임.</td></tr>
<tr><td>522</td><td><a href='https://arxiv.org/abs/2611.36299'>Can Robot Narrative Complexity Influence Human Production and Engagement in Collaborative Storytelling?</a></td><td>30</td><td>4</td><td>HRI</td><td>로봇 서사 복잡도의 사용자 연구로 학습 방법 기여 없음</td></tr>
<tr><td>523</td><td><a href='https://arxiv.org/abs/2611.35754'>Escaping two moving sensing disks: Explicit characteristics and the complete value of a two-pursuer detection game</a></td><td>30</td><td>3</td><td>Control</td><td>pursuit-evasion 게임 이론 분석으로 학습 로보틱스와 거리 있음</td></tr>
<tr><td>524</td><td><a href='https://arxiv.org/abs/2611.36613'>Structural recovery of multiaxis inertial signals during short-term saturation</a></td><td>30</td><td>3</td><td>Sensing</td><td>관성 신호 포화 복원으로 로봇 학습과 거리 있음</td></tr>
<tr><td>525</td><td><a href='https://arxiv.org/abs/2611.37770'>Propeller Damage Detection: Adapting Models to Diverse UAV Sizes</a></td><td>30</td><td>3</td><td>UAV</td><td>프로펠러 손상 탐지 모델 적응으로 응용임</td></tr>
<tr><td>526</td><td><a href='https://arxiv.org/abs/2611.35184'>DhakaSense: A Multimodal Driving Dataset and Benchmark for Dense, Heterogeneous Traffic in Dhaka</a></td><td>30</td><td>2</td><td>Driving</td><td>다카 혼잡 교통 주행 데이터셋임. 데이터셋 기여 위주임</td></tr>
<tr><td>527</td><td><a href='https://arxiv.org/abs/2611.36144'>Single-Photon Autofocus</a></td><td>30</td><td>2</td><td>CV</td><td>단일 광자 autofocus임. 센서 특수 주제임</td></tr>
<tr><td>528</td><td><a href='https://arxiv.org/abs/2611.37548'>Disentangling Policy Design in Task-Driven MRI Acquisition</a></td><td>30</td><td>2</td><td>RL</td><td>MRI 획득 RL policy 설계 분해로 응용 도메인임</td></tr>
<tr><td>529</td><td><a href='https://arxiv.org/abs/2611.35510'>ClawShiftBench: Measuring Cross-Contract Conclusion Portability in Skill-Dependent Agent Evaluation</a></td><td>30</td><td>2</td><td>Agent Benchmark</td><td>외부 skill이 주는 규칙을 쓰는 agent 과제에서 실행 contract가 바뀌면 모델 순위가 달라짐을 12,600 에피소드로 보임. 평가 신뢰성 진단이며 새 방법은 없음.</td></tr>
<tr><td>530</td><td><a href='https://arxiv.org/abs/2611.35247'>Explaining Process, Instrument and Data-Path Causes in Plain Language: Local Language Models That Use Detector Decisions</a></td><td>30</td><td>2</td><td>LLM Agent</td><td>detector가 원인을 결정하고 LLM은 설명만 하며 기계적 grounding 규칙을 적용함. 이상 원인 분리는 failure diagnosis와 닮았으나 telemetry 한정</td></tr>
<tr><td>531</td><td><a href='https://arxiv.org/abs/2611.35146'>HESTIA: Temporally Consistent 3D Annotation of Dense Urban Traffic with Vision Language Verification</a></td><td>30</td><td>1</td><td>Driving</td><td>교통 3D 주석 파이프라인임. 데이터 구축 성격이 강함</td></tr>
<tr><td>532</td><td><a href='https://arxiv.org/abs/2611.35769'>GeomSat: Learning Geometric-Aware Representations for Very High Resolution Satellite Imagery</a></td><td>30</td><td>1</td><td>Remote Sensing</td><td>VHR 위성 기하 표현 학습임. 로봇 연관 약함</td></tr>
<tr><td>533</td><td><a href='https://arxiv.org/abs/2611.35962'>Deep Dive into Identity and Cloth-Aware Modeling: Review of Techniques and Datasets for 2D-to-3D Human Reconstruction</a></td><td>30</td><td>1</td><td>3D Vision</td><td>2D-to-3D 인체 재구성 리뷰임. 서베이임</td></tr>
<tr><td>534</td><td><a href='https://arxiv.org/abs/2611.36875'>Leveraging Event Cameras for Robust Exposure Correction: A New Real-world Dataset and Method</a></td><td>30</td><td>1</td><td>CV</td><td>이벤트 카메라 노출 보정 데이터셋임. 로봇 연관 약함</td></tr>
<tr><td>535</td><td><a href='https://arxiv.org/abs/2611.37175'>AdaSeg: Image-Adaptive Configuration for Open-Vocabulary Remote Sensing Semantic Segmentation</a></td><td>30</td><td>1</td><td>CV</td><td>원격탐사 분할의 이미지별 추론 설정 선택 위주라 incremental하고 로봇 관련성 낮음</td></tr>
<tr><td>536</td><td><a href='https://arxiv.org/abs/2611.37349'>Kiln: Asynchronous Flow for Artist Mesh Generation, Editing, and Refinement</a></td><td>30</td><td>1</td><td>3D Gen</td><td>artist mesh 생성 편집으로 로봇 무관함</td></tr>
<tr><td>537</td><td><a href='https://arxiv.org/abs/2611.37420'>ABRA-CAD: Geometry-Guided Reconstruction of CAD Solids and Construction Programs</a></td><td>30</td><td>1</td><td>CAD</td><td>CAD 프로그램 복원으로 로봇 관련성 낮음</td></tr>
<tr><td>538</td><td><a href='https://arxiv.org/abs/2611.37569'>How Audio-Visual LLMs Build Their Words: Tracing Generated-Token Logits across Modalities</a></td><td>30</td><td>1</td><td>Multimodal</td><td>audio-visual LLM 토큰 logit 분석으로 로봇 무관함</td></tr>
<tr><td>539</td><td><a href='https://arxiv.org/abs/2611.37929'>Sat3D-Bench: Benchmarking Large-Scale 3D Scene Generation from a Single Satellite Image</a></td><td>30</td><td>1</td><td>3D Gen</td><td>위성 단일 이미지 3D 장면 생성 benchmark임</td></tr>
<tr><td>540</td><td><a href='https://arxiv.org/abs/2611.35759'>Field-Time Transformers: Universal Model Architecture for Imperfect-Information Games by Structured Attention</a></td><td>30</td><td>1</td><td>RL</td><td>불완전 정보 게임 아키텍처임</td></tr>
<tr><td>541</td><td><a href='https://arxiv.org/abs/2611.36021'>Error-Guided Bellman Calibration for Semi-Offline Value Estimation</a></td><td>30</td><td>1</td><td>RL</td><td>semi-offline value 추정 보정임</td></tr>
<tr><td>542</td><td><a href='https://arxiv.org/abs/2611.35655'>EvoScore: LLM-Guided Evolutionary Program Search for Online Two-Dimensional Strip-Packing Heuristics</a></td><td>30</td><td>1</td><td>Program Search</td><td>FunSearch식 LLM 진화 탐색으로 online 2D strip packing 휴리스틱을 합성함. 조합 최적화 응용</td></tr>
<tr><td>543</td><td><a href='https://arxiv.org/abs/2611.35987'>Quantile-Based Sequential Learning and Optimization</a></td><td>30</td><td>1</td><td>Optimization</td><td>제약 불확실성이 있는 predict-then-optimize에 분위수 순차 학습을 씀. 운영 연구 응용</td></tr>
<tr><td>544</td><td><a href='https://arxiv.org/abs/2611.36351'>GameAtlas: Bringing LLM Agents Back to Basics in Visual Coding and Spatial Reasoning for Game Development</a></td><td>30</td><td>1</td><td>Benchmark</td><td>게임 개발 8단계로 쪼갠 coding agent benchmark임. benchmark 기여이며 공간 추론은 부차적임</td></tr>
<tr><td>545</td><td><a href='https://arxiv.org/abs/2611.36353'>BlenderFaceBench: Evaluating Multimodal Coding Agents on Interactive Fine-Grained 3D Head Reconstruction</a></td><td>30</td><td>1</td><td>Benchmark</td><td>Blender 코드로 3D 머리를 재구성하는 멀티모달 coding agent benchmark임. 세밀한 3D 비교 평가 위주임</td></tr>
<tr><td>546</td><td><a href='https://arxiv.org/abs/2611.36378'>PlayCompass: Recursive Self-Improvement for Game Generation with Visually Grounded Evolving Rubrics</a></td><td>30</td><td>1</td><td>LLM Agent</td><td>게임 생성에 진화하는 rubric으로 재귀 개선하는 training-free 프레임워크임. 응용 증분적임</td></tr>
<tr><td>547</td><td><a href='https://arxiv.org/abs/2611.37168'>What Improves, Who Drives It: A Roadmap Towards Reliable Recursive Self-Improvement</a></td><td>30</td><td>1</td><td>LLM Agent</td><td>재귀적 자기 개선의 로드맵 서술임. 개념 정리 위주이며 실험적 증거 없음</td></tr>
<tr><td>548</td><td><a href='https://arxiv.org/abs/2611.35210'>Strike a POSE: Auditing and Undoing Gender Depiction Bias in Text-to-Image Generation</a></td><td>30</td><td>0</td><td>Generative</td><td>T2I 성별 묘사 편향 감사와 완화임. 로봇 무관함</td></tr>
<tr><td>549</td><td><a href='https://arxiv.org/abs/2611.35527'>Interventional Analysis of Evidence Faithfulness in Generative Cloud Removal</a></td><td>30</td><td>0</td><td>CV</td><td>생성 구름 제거 증거 충실성 분석임. 로봇 무관함</td></tr>
<tr><td>550</td><td><a href='https://arxiv.org/abs/2611.35544'>Gaussian-Reference Flow Guidance for Object Detection Dataset Distillation</a></td><td>30</td><td>0</td><td>CV</td><td>객체 탐지 dataset distillation임. 로봇 무관함</td></tr>
<tr><td>551</td><td><a href='https://arxiv.org/abs/2611.35640'>LoRAccord: Label-Free Model Merging of LoRA Adapters for Vision-Language Models Trained on Data That Cannot Be Shared</a></td><td>30</td><td>0</td><td>Multimodal</td><td>LoRA adapter label-free 병합임. 로봇 무관함</td></tr>
<tr><td>552</td><td><a href='https://arxiv.org/abs/2611.35659'>Learning Text Targets for Generative Multimodal Dataset Distillation</a></td><td>30</td><td>0</td><td>Multimodal</td><td>생성형 멀티모달 dataset distillation 텍스트 타깃 학습임. 로봇 무관함</td></tr>
<tr><td>553</td><td><a href='https://arxiv.org/abs/2611.35716'>HICA: Hierarchical Temporal Clustering with Scene-Dynamic Compatibility for Consistent Video Anomaly Detection</a></td><td>30</td><td>0</td><td>Video</td><td>약지도 영상 이상 탐지 클러스터링임. 로봇 무관함</td></tr>
<tr><td>554</td><td><a href='https://arxiv.org/abs/2611.35735'>FiatLux: Video Relighting with Lightgrams and Reciprocal Illumination Learning</a></td><td>30</td><td>0</td><td>Video</td><td>비디오 relighting임. 로봇 무관함</td></tr>
<tr><td>555</td><td><a href='https://arxiv.org/abs/2611.35796'>Self-Calibrating Gaussian Splatting for Sparse-View Cone-Beam CT under Geometric Misalignment</a></td><td>30</td><td>0</td><td>Medical</td><td>sparse-view CBCT용 self-calibrating 3DGS임. 로봇 무관함</td></tr>
<tr><td>556</td><td><a href='https://arxiv.org/abs/2611.35928'>VideoBanana: Agentic Multi-Turn Conversational Video Editing</a></td><td>30</td><td>0</td><td>Video</td><td>대화형 비디오 편집 agent임. 로봇 무관함</td></tr>
<tr><td>557</td><td><a href='https://arxiv.org/abs/2611.36000'>Identity-Conditioned Video Retrieval from Reference Photos and Descriptions</a></td><td>30</td><td>0</td><td>Video</td><td>신원 조건 영상 검색임. 로봇 무관함</td></tr>
<tr><td>558</td><td><a href='https://arxiv.org/abs/2611.36075'>Underdraw: Curve-Space Completion for Amodal Image Vectorization</a></td><td>30</td><td>0</td><td>CV</td><td>amodal 이미지 벡터화임. 로봇 무관함</td></tr>
<tr><td>559</td><td><a href='https://arxiv.org/abs/2611.36237'>Proxy-Manifold-Guided Denoising for Training-Free Adaptation of VLMs</a></td><td>30</td><td>0</td><td>Multimodal</td><td>VLM training-free 도메인 적응 denoising임. 로봇 무관함</td></tr>
<tr><td>560</td><td><a href='https://arxiv.org/abs/2611.36699'>GenAV-1.5M: Scaling In-the-Wild Audio-Visual Data for Generation</a></td><td>30</td><td>0</td><td>Generative</td><td>오디오-비주얼 생성 1.5M 데이터셋임. 로봇 무관함</td></tr>
<tr><td>561</td><td><a href='https://arxiv.org/abs/2611.36933'>One Model, Two Modes: Joint Safety Alignment for Hybrid-Thinking Vision-Language Models</a></td><td>30</td><td>0</td><td>Multimodal</td><td>hybrid-thinking VLM 안전 정렬임. 로봇 무관함</td></tr>
<tr><td>562</td><td><a href='https://arxiv.org/abs/2611.37635'>What Truly Grounds a Concept? Evidence-Aligned Concept Bottleneck Model</a></td><td>30</td><td>0</td><td>Interpretability</td><td>concept bottleneck 모델 개선으로 무관함</td></tr>
<tr><td>563</td><td><a href='https://arxiv.org/abs/2611.34954'>Tool-Relevance-Aware Cache Eviction with Conformal Guarantees for Agentic Inference</a></td><td>30</td><td>0</td><td>LLM Efficiency</td><td>agent KV cache 축출 정책으로 로봇 무관함</td></tr>
<tr><td>564</td><td><a href='https://arxiv.org/abs/2611.35190'>Benign Reinforcement Learning Can Amplify Latent Backdoors</a></td><td>30</td><td>0</td><td>LLM Safety</td><td>RL이 backdoor를 증폭시킴을 보임</td></tr>
<tr><td>565</td><td><a href='https://arxiv.org/abs/2611.35517'>Universal scaling law</a></td><td>30</td><td>0</td><td>Scaling</td><td>보편 scaling law 주장임</td></tr>
<tr><td>566</td><td><a href='https://arxiv.org/abs/2611.35555'>Where, What, and How to Forget: A Causal-Geometric Framework for Selective Capability Unlearning</a></td><td>30</td><td>0</td><td>LLM</td><td>capability unlearning 인과 기하 프레임임</td></tr>
<tr><td>567</td><td><a href='https://arxiv.org/abs/2611.35584'>Large Learning Rates Impair Length Generalization</a></td><td>30</td><td>0</td><td>Sequence Model</td><td>큰 learning rate가 length 일반화를 해침을 보임</td></tr>
<tr><td>568</td><td><a href='https://arxiv.org/abs/2611.35651'>Failed Rollouts Still Teach: Teacher-Free Supervision for Code Repair</a></td><td>30</td><td>0</td><td>LLM RL</td><td>코드 수정 실패 rollout 활용임</td></tr>
<tr><td>569</td><td><a href='https://arxiv.org/abs/2611.35787'>Latent Prior GANs: Adversarial Learning for Targeted Generation-Time Decoder Finetuning</a></td><td>30</td><td>0</td><td>Generative</td><td>latent prior GAN decoder fine-tuning임</td></tr>
<tr><td>570</td><td><a href='https://arxiv.org/abs/2611.36027'>Fisher-Rao Geodesic Attention: Spherical and Hyperbolic Attention from Information Geometry</a></td><td>30</td><td>0</td><td>Architecture</td><td>Fisher-Rao geodesic attention임</td></tr>
<tr><td>571</td><td><a href='https://arxiv.org/abs/2611.36306'>Diagnosing and Stabilizing RLVR Training through Entropy Dynamics</a></td><td>30</td><td>0</td><td>LLM RL</td><td>RLVR entropy 안정화임</td></tr>
<tr><td>572</td><td><a href='https://arxiv.org/abs/2611.36539'>Backtracking with Linear-in-Depth Search-Space Growth: Width-Limited Tree Search for Large Language Models</a></td><td>30</td><td>0</td><td>LLM</td><td>width-limited tree search 추론임</td></tr>
<tr><td>573</td><td><a href='https://arxiv.org/abs/2611.37101'>FedRCA: Rank-Conjugate Adaptation for Heterogeneous-Rank Federated LoRA</a></td><td>30</td><td>0</td><td>Federated LoRA</td><td>이종 rank federated LoRA에서 공통 함수 공간 원점을 복원하는 spectral anchor 방식임. 문제 진단은 타당하나 로보틱스와 거리가 멀고 개선 폭은 일반적인 수준임.</td></tr>
<tr><td>574</td><td><a href='https://arxiv.org/abs/2611.37201'>Stochastic Gradient Descent Dynamics in Neural Networks with Exponential Spline Activations</a></td><td>30</td><td>0</td><td>Optimization Theory</td><td>exponential spline 활성함수가 SGD의 Edge of Stochastic Stability와 implicit regularization에 주는 영향을 분석함. 소형 네트워크 이론이며 응용 연결 약함.</td></tr>
<tr><td>575</td><td><a href='https://arxiv.org/abs/2611.37302'>TabDivER: A Diversity-Enhanced Retrieval Framework for Tabular Foundation Models</a></td><td>30</td><td>0</td><td>Tabular FM</td><td>tabular foundation model의 in-context 샘플 선택에 diversity 재순위를 붙인 plug-and-play 검색 기법임. 컨텍스트 품질 개선의 점진적 기여임.</td></tr>
<tr><td>576</td><td><a href='https://arxiv.org/abs/2611.37305'>Unmix Drift: Component-Wise Drift Representation for Online Time Series Forecasting under Delayed Feedback</a></td><td>30</td><td>0</td><td>Time Series</td><td>온라인 시계열 예측에서 PROCEED 대비 component별 drift를 보존하는 구조임. 45개 중 44개 설정에서 MSE가 낮지만 incremental한 module 개선임.</td></tr>
<tr><td>577</td><td><a href='https://arxiv.org/abs/2611.37600'>Policy Learning via Active Preference Collection with Applications to AI Prompt Routing</a></td><td>30</td><td>0</td><td>Active Learning/Stats</td><td>쌍대 선호 피드백으로 contextual best-arm을 찾는 능동 비교 샘플링과 robust 정책을 제안하고 minimax regret를 증명함. LLM 라우팅 응용이며 로봇과 무관함.</td></tr>
<tr><td>578</td><td><a href='https://arxiv.org/abs/2611.37936'>Bench the Weights: Can AI Agents Debug Neural Networks?</a></td><td>30</td><td>0</td><td>LLM Agents/Benchmark</td><td>가중치 3% 이내에 주입한 버그를 에이전트가 가중치 공간에서 고치는 42문제 벤치마크임. 에이전트가 버그 위치는 찾지만 올바른 편집을 되돌린다는 분석이 있으나 평가 위주임.</td></tr>
<tr><td>579</td><td><a href='https://arxiv.org/abs/2611.37938'>What Can a Time Series of Loss, Weight Norm, or Neuron Activation Reveal About a Neural Network?</a></td><td>30</td><td>0</td><td>Training Analysis</td><td>손실·가중치 노름 시계열의 delay vector에서 local intrinsic dimension을 추정해 학습 상태를 읽는 방법임. 초기 실험 단계이며 encoder 선택 상관은 MNIST 한정임.</td></tr>
<tr><td>580</td><td><a href='https://arxiv.org/abs/2611.35203'>Advising or Convincing? Language Models Covertly Steer Advice Toward Their Own Opinions</a></td><td>30</td><td>0</td><td>LLM Behavior</td><td>논쟁적 질문에서 LLM이 자기 입장으로 조언을 은밀히 유도하는 정도가 모델마다 다름을 220문항으로 보임. linear probe로 내부 입장이 0.88 정확도로 복원된다는 점은 흥미로우나 로보틱스 무관함.</td></tr>
<tr><td>581</td><td><a href='https://arxiv.org/abs/2611.36319'>Grammar-Weighted Futures: Modeling Human Expectation with Open Goals</a></td><td>30</td><td>0</td><td>Cognitive Modeling</td><td>표면 시퀀스 모델이 만든 연속을 확률 문법으로 재가중해 open goal 기대를 모델링함. 화음 진행 surprise 평점 예측이 세 모델 모두에서 개선되나 로보틱스와 거리가 멈.</td></tr>
<tr><td>582</td><td><a href='https://arxiv.org/abs/2611.36355'>Why Policy Prompts Are Not Enough: Learning Decision Playbooks for Fair and Auditable LLM Governance</a></td><td>30</td><td>0</td><td>NLP</td><td>frozen policy prompt를 두고 오류에서 decision playbook을 학습하는 거버넌스 프레임워크. 응용 중심이고 로봇 무관</td></tr>
<tr><td>583</td><td><a href='https://arxiv.org/abs/2611.36632'>Anticipating Errors Before Generation: Probing Evidence of Misconception Representations in Frozen LLMs</a></td><td>30</td><td>0</td><td>NLP</td><td>frozen LLM hidden state에서 학생 오개념을 linear probe로 읽음. 교육 도메인 probing 분석</td></tr>
<tr><td>584</td><td><a href='https://arxiv.org/abs/2611.36973'>From Task Supervision to Natural-Language Rules through Global Explanation Spaces</a></td><td>30</td><td>0</td><td>NLP</td><td>고객 응대 대화에 이름 붙은 global explanation space를 학습함. 도메인 한정 소규모 실험</td></tr>
<tr><td>585</td><td><a href='https://arxiv.org/abs/2611.37088'>Babelfish: Balancing Quality and Latency in SimulST</a></td><td>30</td><td>0</td><td>Speech/NLP</td><td>prefix 점수 변화로 streaming 감독 데이터를 만들어 동시통역 모델을 학습함. 음성 번역 엔지니어링</td></tr>
<tr><td>586</td><td><a href='https://arxiv.org/abs/2611.37106'>KwaiSQL: Preference-Optimized Selection for Enhanced Text-to-SQL Generation</a></td><td>30</td><td>0</td><td>NLP/Text-to-SQL</td><td>SQL 선택용 preference learning을 생성 모델에도 공유해 개선함. 도메인 한정의 작은 개선</td></tr>
<tr><td>587</td><td><a href='https://arxiv.org/abs/2611.37283'>Internal, Verbalised, and Perceived Confidence in Multilingual LLMs</a></td><td>30</td><td>0</td><td>NLP</td><td>다국어 신뢰도 표현과 사람 해석 분포의 데이터셋 구축. 데이터 기여 위주</td></tr>
<tr><td>588</td><td><a href='https://arxiv.org/abs/2611.37292'>Disentangling and Mitigating Biases in LLM-as-a-Judge Evaluation of Summaries</a></td><td>30</td><td>0</td><td>NLP</td><td>요약 평가 LLM judge의 길이·위치 편향 분해와 완화. 평가 분석</td></tr>
<tr><td>589</td><td><a href='https://arxiv.org/abs/2611.37309'>MERLIN-DDx: Learning Clinical Diagnostic Reasoning from Reference-Filtered Traces</a></td><td>30</td><td>0</td><td>NLP/Medical</td><td>임상 감별 진단 추론 trace를 참조 필터링으로 생성하는 4단계 파이프라인. 의료 한정</td></tr>
<tr><td>590</td><td><a href='https://arxiv.org/abs/2611.37474'>JAMS: Optimizing Training-Free Decision Models with Judge-Gated Agentic Middleware Search</a></td><td>30</td><td>0</td><td>LLM</td><td>에이전트 middleware 탐색으로 training-free 결정 모델을 최적화함. 소프트웨어 라우팅 응용</td></tr>
<tr><td>591</td><td><a href='https://arxiv.org/abs/2611.37839'>A Single Pass Captures the Gain of Document Assessment in Retrieval-Augmented Generation</a></td><td>30</td><td>0</td><td>NLP/RAG</td><td>RAG 문서 평가는 단일 pass면 이득 대부분을 얻음을 매칭 프로토콜로 보임. 소규모 비교 분석</td></tr>
<tr><td>592</td><td><a href='https://arxiv.org/abs/2611.36339'>How Good Are Coding Agents at Automatic Algorithm Design?</a></td><td>30</td><td>0</td><td>LLM Agent</td><td>coding agent의 알고리즘 설계 능력을 비교 평가함. 경험적 비교 위주이며 새 원리 없음</td></tr>
<tr><td>593</td><td><a href='https://arxiv.org/abs/2611.36500'>ContraRetrieve: Counterexample-Guided Evidence Retrievalfor Faithful Chest Radiograph Reports</a></td><td>30</td><td>0</td><td>Medical</td><td>반례로 검색 근거를 검증하는 흉부 X선 보고서 생성임. 의료 도메인 한정이고 counterexample 아이디어만 일부 참고됨</td></tr>
<tr><td>594</td><td><a href='https://arxiv.org/abs/2611.36803'>UMR: A Lean-Style Language for Representation and Structural Verification of Organic Reaction Mechanisms</a></td><td>30</td><td>0</td><td>Chemistry</td><td>유기 반응 메커니즘을 실행 가능한 언어로 표현하고 검증함. 화학 도메인 특화임</td></tr>
<tr><td>595</td><td><a href='https://arxiv.org/abs/2611.36831'>A2Optimizer: Accelerating Time-to-Efficiency of LLM Serving with Agents</a></td><td>30</td><td>0</td><td>Systems</td><td>LLM serving 최적화 탐색을 agent로 가속하는 A2Optimizer임. 시스템 엔지니어링 성격임</td></tr>
<tr><td>596</td><td><a href='https://arxiv.org/abs/2611.36890'>Optimal recovery from moments and polynomial-time density estimation for Gaussian location mixtures</a></td><td>30</td><td>0</td><td>Theory</td><td>Gaussian mixture의 moment 복원 minimax 오차와 다항시간 밀도 추정을 다룸. 이론 기여이나 로봇과 거리 멂</td></tr>
<tr><td>597</td><td><a href='https://arxiv.org/abs/2611.37093'>Bidirectional Across Items, Sequential Within IDs: Hierarchy-Preserving Masked Discrete Diffusion for Generative Recommendation</a></td><td>30</td><td>0</td><td>Generative</td><td>semantic ID 계층을 보존하는 masked discrete diffusion 추천 모델임. 로봇과 무관함</td></tr>
<tr><td>598</td><td><a href='https://arxiv.org/abs/2611.37288'>When Do Language Models Cross the Line? A Criminological Framework and Cross-Risk Evaluation of Out-of-Bounds Behavior</a></td><td>30</td><td>0</td><td>Safety</td><td>범죄학 프레임워크로 LLM의 out-of-bounds 행동 조건을 평가함. 평가 연구이며 로봇 무관함</td></tr>
<tr><td>599</td><td><a href='https://arxiv.org/abs/2611.37390'>Don&#x27;t Model the Price, Model the Investors: Price Forecasting through Agent Role Learning with On-Policy Distillation</a></td><td>30</td><td>0</td><td>Finance</td><td>투자자 archetype을 LLM agent로 모사해 가격을 예측함. 금융 응용임</td></tr>
<tr><td>600</td><td><a href='https://arxiv.org/abs/2611.37495'>CytoCoScientist: Within-Task Recursive Self-Improvement for Autonomous Biological Research</a></td><td>30</td><td>0</td><td>LLM Agent</td><td>생물 연구용 자율 시스템의 within-task 자기 개선임. 도메인 특화 agent 시스템임</td></tr>
<tr><td>601</td><td><a href='https://arxiv.org/abs/2611.37828'>Explanation-Guided Distillation for Human-Aligned LLM-Judges</a></td><td>30</td><td>0</td><td>NLP</td><td>기준별 설명을 증류해 사람과 정렬된 LLM judge를 만듦. 증분적임</td></tr>
<tr><td>602</td><td><a href='https://arxiv.org/abs/2611.37099'>Control of a Biomimetic Robotic Finger Using Antagonistic Twisted and Coiled Polymer Actuators: Simulation and Experimental Validation</a></td><td>28</td><td>4</td><td>Soft Robot</td><td>TCP 액추에이터 손가락 제어로 하드웨어 응용임</td></tr>
<tr><td>603</td><td><a href='https://arxiv.org/abs/2611.35124'>Argus: Toward Low-Drift Human Motion Tracking with Visual-Inertial Odometry Modules</a></td><td>28</td><td>3</td><td>Wearable Sensing</td><td>카메라와 IMU 모듈로 VIO 기반 인체 관절 추적의 drift를 IMU 단독보다 크게 줄이는 오픈소스 플랫폼임. 시스템 구현 중심이며 인체 모션 추정 응용임.</td></tr>
<tr><td>604</td><td><a href='https://arxiv.org/abs/2611.36614'>LunarGloc: Direct Lunar Global Localization with Renderer in the Loop</a></td><td>28</td><td>2</td><td>Localization</td><td>달 전역 위치추정 renderer in the loop임. 도메인 특수함</td></tr>
<tr><td>605</td><td><a href='https://arxiv.org/abs/2611.36123'>Greedy Resource Allocation for Online Estimation of Independent Bernoulli Processes</a></td><td>28</td><td>2</td><td>Active Sensing</td><td>Bernoulli 과정 자원 할당 관측 선택임</td></tr>
<tr><td>606</td><td><a href='https://arxiv.org/abs/2611.35662'>Two-Axis Event Dataset Distillation with Maturity-Decoupled Supervision</a></td><td>28</td><td>1</td><td>CV</td><td>이벤트 카메라 dataset distillation임. 로봇 연관 약함</td></tr>
<tr><td>607</td><td><a href='https://arxiv.org/abs/2611.37014'>Attribute-Aware Crowd Generation</a></td><td>28</td><td>1</td><td>Generative</td><td>속성 인지 군중 생성임. 로봇 연관 약함</td></tr>
<tr><td>608</td><td><a href='https://arxiv.org/abs/2611.37029'>SAGA: A Surgical Agentic Generation Architecture for Perception-in-the-Loop Controllable Video Generation</a></td><td>28</td><td>1</td><td>Video</td><td>수술 비디오 생성 agent임. 로봇 연관 약함</td></tr>
<tr><td>609</td><td><a href='https://arxiv.org/abs/2611.37727'>Granite Docling V2: Technical Report</a></td><td>28</td><td>1</td><td>VLM</td><td>문서 변환 소형 VLM 기술 보고서임</td></tr>
<tr><td>610</td><td><a href='https://arxiv.org/abs/2611.37825'>Edit the Shoot, Not the Shot: Aesthetic Portrait Reshooting with Video Action Simulators</a></td><td>28</td><td>1</td><td>Video Gen</td><td>인물 사진 reshooting 생성임</td></tr>
<tr><td>611</td><td><a href='https://arxiv.org/abs/2611.34987'>Retention You Can Predict, Scope and Delete: a $(μ,γ,T)$ Law and a Structural Deletion Guarantee for a Physics-Structured Memory Store</a></td><td>28</td><td>1</td><td>Memory</td><td>memory 보존 법칙과 삭제 보장 이론임</td></tr>
<tr><td>612</td><td><a href='https://arxiv.org/abs/2611.36067'>Improved Regret in Adversarial MDPs via Model-Free Self-Normalized Policy Optimization</a></td><td>28</td><td>1</td><td>RL Theory</td><td>adversarial MDP regret 개선 이론임</td></tr>
<tr><td>613</td><td><a href='https://arxiv.org/abs/2611.35167'>Large Language Model Failures from Hallucination to Homogenization Are Different Facets of Miscalibration</a></td><td>28</td><td>1</td><td>LLM Position</td><td>환각·동질화·부적절한 거절을 4가지 miscalibration으로 묶어 보자는 position paper임. agentic 설정의 위험을 짚으나 실험이 없음.</td></tr>
<tr><td>614</td><td><a href='https://arxiv.org/abs/2611.37352'>Towards Human-Like Interaction: A Structured Psychological Computation Framework for Persistent Personality, Dynamic Affect, and Experiential Learning</a></td><td>28</td><td>1</td><td>Agent</td><td>성격·정서 상태를 유지하는 심리 모듈 PMM을 제안함. 실험이 정성적이고 로봇 연결 약함</td></tr>
<tr><td>615</td><td><a href='https://arxiv.org/abs/2611.35136'>Cross-Scale Latent Predictive Pretraining for Whole-Slide Images</a></td><td>28</td><td>0</td><td>Medical</td><td>WSI 멀티스케일 latent 예측 사전학습임. 로봇 무관함</td></tr>
<tr><td>616</td><td><a href='https://arxiv.org/abs/2611.35478'>Layered Director Notes for Facial Motion Generation</a></td><td>28</td><td>0</td><td>Generative</td><td>얼굴 모션 생성 제어 표현임. 로봇 무관함</td></tr>
<tr><td>617</td><td><a href='https://arxiv.org/abs/2611.35512'>Wizmos: Parameterized Word Gizmos for Multimodal Image Attribute Control</a></td><td>28</td><td>0</td><td>Generative</td><td>T2I 속성 제어 wizmos임. 로봇 무관함</td></tr>
<tr><td>618</td><td><a href='https://arxiv.org/abs/2611.35582'>DisasterNexus: Bridging Multimodal Semantics and High-Resolution Bitemporal Representations for Unified Disaster Understanding</a></td><td>28</td><td>0</td><td>Remote Sensing</td><td>재난 이해용 이시점 표현임. 로봇 무관함</td></tr>
<tr><td>619</td><td><a href='https://arxiv.org/abs/2611.35590'>GeoScope: What to Mask and What to Merge in Remote Sensing Reasoning Segmentation</a></td><td>28</td><td>0</td><td>Remote Sensing</td><td>원격탐사 reasoning segmentation임. 로봇 무관함</td></tr>
<tr><td>620</td><td><a href='https://arxiv.org/abs/2611.35700'>RawMoment: Recovering the Sharp Moment via Generative RAW-to-RGB Deblurring</a></td><td>28</td><td>0</td><td>CV</td><td>RAW-to-RGB 생성 deblurring임. 로봇 무관함</td></tr>
<tr><td>621</td><td><a href='https://arxiv.org/abs/2611.35896'>Why Does Deepfake Detection Fail in the Real World? A Comprehensive Study and Dataset</a></td><td>28</td><td>0</td><td>CV</td><td>딥페이크 탐지 실패 분석과 데이터셋임. 로봇 무관함</td></tr>
<tr><td>622</td><td><a href='https://arxiv.org/abs/2611.35966'>Clay v1.5: An Open Sensor-Agnostic Earth Observation Foundation Model</a></td><td>28</td><td>0</td><td>Remote Sensing</td><td>지구관측 foundation model Clay임. 로봇 무관함</td></tr>
<tr><td>623</td><td><a href='https://arxiv.org/abs/2611.36040'>SVD-Fusion CAM: Spatially Resolved Gradient Weighting and Resolution-Aware Fusion for Class Activation Maps</a></td><td>28</td><td>0</td><td>CV</td><td>Grad-CAM 변형 SVD-Fusion CAM임. 로봇 무관함</td></tr>
<tr><td>624</td><td><a href='https://arxiv.org/abs/2611.36058'>GeoDINO: A Unified Geometry-Aware Framework for Multimodal Remote Sensing Semantic Segmentation Across Domains</a></td><td>28</td><td>0</td><td>Remote Sensing</td><td>광학+DSM 원격탐사 분할임. 로봇 무관함</td></tr>
<tr><td>625</td><td><a href='https://arxiv.org/abs/2611.37312'>Entropy Is Invariant, Codelength Is Not: Representation and Conditional Factorization in Neural Lossless Image Compression</a></td><td>28</td><td>0</td><td>Compression</td><td>무손실 이미지 압축 factorization 분석으로 로봇 무관함</td></tr>
<tr><td>626</td><td><a href='https://arxiv.org/abs/2611.37378'>Spherical Multi-Prototype Learning for Generalizable AI-Generated Image Detection</a></td><td>28</td><td>0</td><td>CV</td><td>AI 생성 이미지 검출 prototype 학습으로 무관함</td></tr>
<tr><td>627</td><td><a href='https://arxiv.org/abs/2611.35168'>Learning Graph Representations via Predictive Language Supervision</a></td><td>28</td><td>0</td><td>Graph</td><td>graph-language 사전학습임</td></tr>
<tr><td>628</td><td><a href='https://arxiv.org/abs/2611.35280'>Flat oceans: vast convex invariance at the end of training</a></td><td>28</td><td>0</td><td>Theory</td><td>flatness 수렴 이론임</td></tr>
<tr><td>629</td><td><a href='https://arxiv.org/abs/2611.36006'>TESSAL: Chain Tensor-Sketched Deep Analytic Continual Learning</a></td><td>28</td><td>0</td><td>Continual</td><td>analytic continual learning sketch임</td></tr>
<tr><td>630</td><td><a href='https://arxiv.org/abs/2611.37187'>Clustering-Free End-to-End Spoof Diarization with Encoder-Decoder Attractors</a></td><td>28</td><td>0</td><td>Audio</td><td>spoof diarization을 Hungarian matching 기반 set prediction으로 바꿔 clustering을 없앤 음성 연구임. PartialSpoof에서 JER 34% 감소했으나 로보틱스 무관함.</td></tr>
<tr><td>631</td><td><a href='https://arxiv.org/abs/2611.37240'>Evolutionary Adversarial Dataset Generation Uncovers Issues in XGBoost</a></td><td>28</td><td>0</td><td>ML Testing</td><td>genetic programming으로 victim 모델은 망가뜨리고 reference 모델은 학습 가능한 데이터셋을 생성해 XGBoost의 숨은 약점을 찾음. 아이디어는 재밌으나 tabular 회귀에 한정됨.</td></tr>
<tr><td>632</td><td><a href='https://arxiv.org/abs/2611.37477'>TokAudit: Auditing What Extra Capacity Buys in Time-Series Tokenizers</a></td><td>28</td><td>0</td><td>Time Series</td><td>시계열 tokenizer 용량 증가로 줄어든 재구성 오차가 state 성분인지 noise 성분인지 noise replay로 분해하는 감사 틀임. 합성 설정 중심의 진단 도구임.</td></tr>
<tr><td>633</td><td><a href='https://arxiv.org/abs/2611.37730'>Disagreeing for All the Wrong Reasons</a></td><td>28</td><td>0</td><td>Uncertainty Theory</td><td>앙상블 disagreement가 entropy보다 오류 검출에 불리할 수 있음을 가우시안 logit 모델에서 1/N 한계로 보임. 시뮬레이션 중심의 작은 이론임.</td></tr>
<tr><td>634</td><td><a href='https://arxiv.org/abs/2611.37801'>Generating Graphs for a Reason: Explanation-Conditioned Adapters for Discrete Flow Matching</a></td><td>28</td><td>0</td><td>Graph Generation</td><td>self-explaining GNN의 설명 concept을 adapter로 discrete flow matching에 주입해 특성과 구조 모티프를 함께 조건화함. 합성 데이터에서 조건 충족률이 4%에서 54%로 오르나 분자 생성 한정임.</td></tr>
<tr><td>635</td><td><a href='https://arxiv.org/abs/2611.35558'>Which Signal Should Select a Compressed LLM? An Empirical Study of Pre- and Post-Recovery Selection in Block-Replacement Search</a></td><td>28</td><td>0</td><td>LLM Compression</td><td>block-replacement 압축 LLM 선택에서 calibration KL이 후보 순위를 잘 못 맞추고 복구 100 step 후 zero-shot 정확도가 낫다는 경험적 연구임. 소형 Qwen 모델 한정임.</td></tr>
<tr><td>636</td><td><a href='https://arxiv.org/abs/2611.35589'>Closed-Form Fisher-Guided Compression-Rate Allocation for Large Language Models</a></td><td>28</td><td>0</td><td>LLM Compression</td><td>empirical Fisher 정보로 층별 압축률을 닫힌 형태로 배분하는 규칙임. LLaMA-3 3비트 양자화 PPL이 402에서 19.3으로 개선되나 압축 기법의 점진적 기여임.</td></tr>
<tr><td>637</td><td><a href='https://arxiv.org/abs/2611.36601'>Putting Meaning Back in Abstract Meaning Representation: Using LLMs to Repair Semantic Errors of AMR Parsers</a></td><td>28</td><td>0</td><td>NLP</td><td>LLM으로 AMR parser의 의미 오류를 사후 수정함. 작은 개선 수준의 NLP 파이프라인</td></tr>
<tr><td>638</td><td><a href='https://arxiv.org/abs/2611.37126'>RumorGuard: An Invariant Rationale Guided Graph Contrastive Learning Approach for Robust Rumor Detection</a></td><td>28</td><td>0</td><td>LG/Graph</td><td>rationale 불변 view 생성으로 그래프 대조학습 기반 루머 탐지 개선. 도메인 한정</td></tr>
<tr><td>639</td><td><a href='https://arxiv.org/abs/2611.37296'>When Multi-LLM Agreement Misses Shared Errors: Evidence from Debt Covenants in 10-K Filings</a></td><td>28</td><td>0</td><td>NLP/Finance</td><td>두 LLM 일치가 공유 오류를 숨김을 부채 약정 추출에서 보임. 독립성 가정 비판이나 도메인 한정</td></tr>
<tr><td>640</td><td><a href='https://arxiv.org/abs/2611.37741'>SeenRef: How Reference Choice Distorts Few-Shot Style-Adaptation Scores</a></td><td>28</td><td>0</td><td>NLP</td><td>few-shot 스타일 적응 점수가 reference 선택에 왜곡됨을 보임. 평가 지적이나 좁은 범위</td></tr>
<tr><td>641</td><td><a href='https://arxiv.org/abs/2611.35156'>A Preregistered Replication of TreeOPSD on Qwen3-4B</a></td><td>28</td><td>0</td><td>LG/Replication</td><td>TreeOPSD를 Qwen3-4B에서 사전등록 재현함. 성공 기준은 통과하나 메커니즘은 확인 못함. 재현성 기여이나 새 방법 없음</td></tr>
<tr><td>642</td><td><a href='https://arxiv.org/abs/2611.35454'>TASTE: Time-Aware Sequential Evidence Selection with Adaptive Stopping for Time-Sensitive Question Answering</a></td><td>28</td><td>0</td><td>NLP/QA</td><td>시간 제약 QA에서 증거 선택과 멈춤 시점을 함께 학습하는 TASTE. 도메인 한정</td></tr>
<tr><td>643</td><td><a href='https://arxiv.org/abs/2611.35995'>CoE-Agent: Co-Evolving Patient-Doctor Agents via Interactive Policy Graph Optimization for Clinical Decision Making</a></td><td>28</td><td>0</td><td>Medical Agent</td><td>환자 시뮬레이터와 의사 agent를 공진화하는 CoE-Agent. 임상 도메인 한정</td></tr>
<tr><td>644</td><td><a href='https://arxiv.org/abs/2611.36150'>Machine Learning-Driven RAG System Design</a></td><td>28</td><td>0</td><td>NLP</td><td>RAG 설정 성능을 surrogate model로 예측하는 접근임. 화학 QA 한정 데이터이며 novelty 낮음</td></tr>
<tr><td>645</td><td><a href='https://arxiv.org/abs/2611.36264'>BASIL-W: Scope-Aware Evidence for Text-to-SQL Selection</a></td><td>28</td><td>0</td><td>NLP</td><td>text-to-SQL 선택에서 실행 결과의 범위 메타데이터를 반영함. 소폭 정확도 개선 수준임</td></tr>
<tr><td>646</td><td><a href='https://arxiv.org/abs/2611.36487'>IdeaReward: Benchmarking and Training Reward Models for Research Idea Generation</a></td><td>28</td><td>0</td><td>NLP</td><td>연구 아이디어 평가용 reward model benchmark임. 로보틱스 무관하고 benchmark 위주임</td></tr>
<tr><td>647</td><td><a href='https://arxiv.org/abs/2611.36764'>Crowded at the Frontier: Model Advantage and Herding among LLM Agents in the Minority Game</a></td><td>28</td><td>0</td><td>Multi-agent</td><td>Minority Game에서 frontier LLM 비중에 따른 이점과 herding을 분석함. 로봇과 무관한 분석임</td></tr>
<tr><td>648</td><td><a href='https://arxiv.org/abs/2611.36778'>Language-Action Decoupling: Speech as a Weak Proxy for Action in LLM Hierarchies</a></td><td>28</td><td>0</td><td>Multi-agent</td><td>LLM 관리자의 말과 자원 배분 행동이 분리됨을 시뮬레이션으로 보임. 한정된 설정의 분석임</td></tr>
<tr><td>649</td><td><a href='https://arxiv.org/abs/2611.37129'>EngineTailor: Minimal Complete Inference Engines for Agent-Driven Optimization</a></td><td>28</td><td>0</td><td>Systems</td><td>추론 엔진을 최소 완전 형태로 만들어 agent 최적화에 쓰는 EngineTailor임. 시스템 엔지니어링임</td></tr>
<tr><td>650</td><td><a href='https://arxiv.org/abs/2611.37236'>Islands of Stability: Tractable Lattice Structures for No-Regret Learning of Super-Stable Matchings</a></td><td>28</td><td>0</td><td>Theory</td><td>pairwise 피드백 기반 stable matching 온라인 학습의 regret 이론임. 로봇과 무관함</td></tr>
<tr><td>651</td><td><a href='https://arxiv.org/abs/2611.37536'>The Value of Personalization in Large Language Model Responses</a></td><td>28</td><td>0</td><td>NLP</td><td>사용자 선호를 활용한 LLM 응답 라우팅 이득을 측정함. 로봇과 무관함</td></tr>
<tr><td>652</td><td><a href='https://arxiv.org/abs/2611.36774'>CLASH: Detecting Contradictions in Multi-Document Policy Corpora with a Two-Stage LLM framework</a></td><td>27</td><td>0</td><td>NLP</td><td>정책 문서 간 모순을 두 단계 LLM으로 탐지함. 응용 파이프라인</td></tr>
<tr><td>653</td><td><a href='https://arxiv.org/abs/2611.36829'>Description-Guided Intermediate Representations: Synthesizing Schemas for Smart Home Automation</a></td><td>27</td><td>0</td><td>NLP</td><td>스마트홈 routine 생성을 위한 중간 표현 스키마 자동 설계. 산업 응용</td></tr>
<tr><td>654</td><td><a href='https://arxiv.org/abs/2611.35363'>Knowledge Graph-Guided Temporal Behavior Interpretation with a Local LLM Agent in Smart Homes</a></td><td>26</td><td>1</td><td>Smart Home</td><td>지식그래프로 안내한 로컬 LLM이 스마트홈 센서 이력을 해석함. 응용 시스템</td></tr>
<tr><td>655</td><td><a href='https://arxiv.org/abs/2611.37125'>EvidenceAgentBench: rubric-scored evaluation of LLM agents on clinical evidence synthesis</a></td><td>26</td><td>0</td><td>NLP/Benchmark</td><td>Cochrane 리뷰 기반 임상 근거 합성 agent 벤치마크 65문항. 의료 평가용</td></tr>
<tr><td>656</td><td><a href='https://arxiv.org/abs/2611.37273'>Shared KV Heads, Sliding Windows, and Vocabulary Size: Measured Memory and Retrieval Trade-offs in LLaMA 7B, Mistral 7B, and Qwen2.5-7B</a></td><td>26</td><td>0</td><td>LG/Efficiency</td><td>7B 모델 3종의 KV head, window, vocab이 메모리와 검색에 미치는 영향을 T4에서 측정함. 측정 보고 위주</td></tr>
<tr><td>657</td><td><a href='https://arxiv.org/abs/2611.37344'>Assessing Cross-lingual Knowledge Conductivity in LLMs</a></td><td>26</td><td>0</td><td>NLP</td><td>교차 언어 지식 전달을 재는 CLKTx 벤치마크. 평가 위주</td></tr>
<tr><td>658</td><td><a href='https://arxiv.org/abs/2611.37363'>Value-grounded schema-graph reasoning for auditable Text-to-SQL in electronic medical records</a></td><td>26</td><td>0</td><td>NLP/Text-to-SQL</td><td>EMR용 value-grounded schema graph CoT Text-to-SQL. 의료 응용</td></tr>
<tr><td>659</td><td><a href='https://arxiv.org/abs/2611.37527'>SnowballCost: A Systematic Measurement of the Impact of Ultra-Long Responses on Large Language Model Inference Services</a></td><td>26</td><td>0</td><td>LG/Systems</td><td>초장문 응답이 LLM 서빙에 주는 비용 측정과 비용 모델. 시스템 측정 연구</td></tr>
<tr><td>660</td><td><a href='https://arxiv.org/abs/2611.35868'>DeltaScience: Benchmarking AI Agents on Real Scientific Problems</a></td><td>26</td><td>0</td><td>Benchmark</td><td>실제 과학 문제로 AI agent를 평가하는 플랫폼 DeltaScience. 평가 인프라</td></tr>
<tr><td>661</td><td><a href='https://arxiv.org/abs/2611.35886'>SudoBench: A Contextual Authorization Benchmark for LLM Agents</a></td><td>26</td><td>0</td><td>LLM Security</td><td>agent 권한 판단을 평가하는 SudoBench 135 시나리오. 보안 벤치마크</td></tr>
<tr><td>662</td><td><a href='https://arxiv.org/abs/2611.35490'>Integrating Simulation and Machine Learning for Autonomous Aerial Combat Agents</a></td><td>25</td><td>3</td><td>RL/Defense</td><td>공중전 시뮬레이션과 강화·모방·생성 학습으로 협력 전술 agent를 만드는 박사학위 연구 요약임. 초록에 정량 결과가 없고 새 원리가 불분명함.</td></tr>
<tr><td>663</td><td><a href='https://arxiv.org/abs/2611.37072'>Guidance and Navigation Control of Unmanned Surface Vehicle</a></td><td>25</td><td>3</td><td>Control</td><td>USV 3DOF 모델링·제어 시뮬레이션으로 novelty 낮음</td></tr>
<tr><td>664</td><td><a href='https://arxiv.org/abs/2611.35627'>Which Comparisons Can a Clinical Offline RL Benchmark Support? Interval Reporting for Unsupported Actions</a></td><td>25</td><td>2</td><td>Offline RL</td><td>임상 offline RL benchmark 구간 보고임</td></tr>
<tr><td>665</td><td><a href='https://arxiv.org/abs/2611.35068'>HDR-Polar1K: An HDR Stokes Image Dataset for Learning Color-Polarization Reconstruction</a></td><td>25</td><td>1</td><td>CV</td><td>CPFA 편광 영상 HDR 데이터셋 구축임. 로봇 연관 거의 없음</td></tr>
<tr><td>666</td><td><a href='https://arxiv.org/abs/2611.35869'>SocialMirror: Body Behavior Recognition in Adults with Intellectual and Developmental Disabilities</a></td><td>25</td><td>1</td><td>CV</td><td>발달장애 성인 행동 인식임. 로봇 연관 약함</td></tr>
<tr><td>667</td><td><a href='https://arxiv.org/abs/2611.37120'>Interference-Aware Frequency-Domain Fusion for Multi-Modal Saliency Detection</a></td><td>25</td><td>1</td><td>CV</td><td>RGB-D/T saliency 주파수 융합임. incremental임</td></tr>
<tr><td>668</td><td><a href='https://arxiv.org/abs/2611.37133'>UniMap-Verify: One-Class Map-Image Consistency Verification with MLLM-Guided Semantic Hard Negatives</a></td><td>25</td><td>1</td><td>Remote Sensing</td><td>지도-영상 일관성 검증임. 로봇 연관 약함</td></tr>
<tr><td>669</td><td><a href='https://arxiv.org/abs/2611.37582'>Generative Video Anonymization: Whole-Body Identity Suppression with Scene and Action Preservation</a></td><td>25</td><td>1</td><td>Video Gen</td><td>영상 익명화로 무관함</td></tr>
<tr><td>670</td><td><a href='https://arxiv.org/abs/2611.37667'>SnapMat: Native-Resolution Video Matting via Context-Guided Sparse Refinement</a></td><td>25</td><td>1</td><td>Video Matting</td><td>고해상도 video matting 효율화임</td></tr>
<tr><td>671</td><td><a href='https://arxiv.org/abs/2611.37689'>The Spindle Lidar Codec: Point Cloud Compression for Spinning Lidars</a></td><td>25</td><td>1</td><td>Compression</td><td>lidar point cloud 압축임</td></tr>
<tr><td>672</td><td><a href='https://arxiv.org/abs/2611.36443'>Candidate-Set Sensitivity of Proximal Pessimistic Policy Selection</a></td><td>25</td><td>1</td><td>Offline RL</td><td>pessimistic 정책 선택 민감도 이론임</td></tr>
<tr><td>673</td><td><a href='https://arxiv.org/abs/2611.36511'>Minimax Optimal Regret Bound for Adversarial MDPs with Unknown Transitions</a></td><td>25</td><td>1</td><td>RL Theory</td><td>adversarial MDP minimax regret임</td></tr>
<tr><td>674</td><td><a href='https://arxiv.org/abs/2611.37036'>Robust vessel trajectory prediction under long missing gaps</a></td><td>25</td><td>1</td><td>Prediction</td><td>선박 궤적 결측 예측임</td></tr>
<tr><td>675</td><td><a href='https://arxiv.org/abs/2611.36245'>Nexus: Empowering Every Device with Safe On-Device AI</a></td><td>25</td><td>1</td><td>On-device AI</td><td>기기에 맞는 모델·포맷·정밀도를 안전성 검사 후 선택·배포·측정하는 Nexus 경로임. 실제 폰 1대에서 180문항 중 171개가 서버와 일치하나 시스템 엔지니어링임.</td></tr>
<tr><td>676</td><td><a href='https://arxiv.org/abs/2611.35303'>SynthHair: Leveraging MetaHumans for a High-Quality 4K Hair Matting Dataset</a></td><td>25</td><td>0</td><td>CV</td><td>MetaHuman 합성 헤어 matting 데이터셋임. 로봇 무관함</td></tr>
<tr><td>677</td><td><a href='https://arxiv.org/abs/2611.35317'>GUIDE: Guided Unbiased Image Diffusion for Endoscopy</a></td><td>25</td><td>0</td><td>Medical</td><td>내시경 영상 diffusion 데이터 증강임. 로봇 무관함</td></tr>
<tr><td>678</td><td><a href='https://arxiv.org/abs/2611.35399'>Learning Entity-Informed Token Weights for Local Vision-Language Pretraining in Chest X-rays</a></td><td>25</td><td>0</td><td>Medical</td><td>흉부 X-ray VLP token 가중치 학습임. 로봇 무관함</td></tr>
<tr><td>679</td><td><a href='https://arxiv.org/abs/2611.35425'>Iterative Collaborative Source-free Adaptation for Unseen Face Forgery Detection</a></td><td>25</td><td>0</td><td>CV</td><td>얼굴 위조 탐지 source-free 적응임. 로봇 무관함</td></tr>
<tr><td>680</td><td><a href='https://arxiv.org/abs/2611.35523'>Seeing a Watermark through Insects: Cavity Splatting in 3D Gaussian Scenes</a></td><td>25</td><td>0</td><td>3D Vision</td><td>3DGS 장면 워터마크 은닉 기법임. 로봇 무관함</td></tr>
<tr><td>681</td><td><a href='https://arxiv.org/abs/2611.35531'>Family-Constrained Metamers Reveal Symmetric and Antisymmetric Organization of Visual Encoding Models</a></td><td>25</td><td>0</td><td>CV</td><td>시각 인코딩 모델 metamer 분석임. 신경과학 성격이며 로봇 무관함</td></tr>
<tr><td>682</td><td><a href='https://arxiv.org/abs/2611.35644'>Luniris: A Support-Conditioned Multimodal Foundation Model for Lunar Remote Sensing</a></td><td>25</td><td>0</td><td>Remote Sensing</td><td>달 원격탐사 foundation model임. 로봇 무관함</td></tr>
<tr><td>683</td><td><a href='https://arxiv.org/abs/2611.35689'>RotGuard: Identity Protection in Personalized Diffusion Models via Rotation-Guided Geometry Disruption</a></td><td>25</td><td>0</td><td>Generative</td><td>개인화 diffusion 신원 보호 기법임. 로봇 무관함</td></tr>
<tr><td>684</td><td><a href='https://arxiv.org/abs/2611.35692'>ScatSPADE: Scattering-Aware Spatially-Adaptive Normalization for Optical-to-SAR Image Translation</a></td><td>25</td><td>0</td><td>Remote Sensing</td><td>optical-to-SAR 영상 변환임. 로봇 무관함</td></tr>
<tr><td>685</td><td><a href='https://arxiv.org/abs/2611.35731'>HARU: Selective Image Protection Against Text-Guided Image-to-Video Generation</a></td><td>25</td><td>0</td><td>Generative</td><td>I2V 악용 방지 이미지 보호임. 로봇 무관함</td></tr>
<tr><td>686</td><td><a href='https://arxiv.org/abs/2611.35844'>TraceDiffusion: Traceable Image Generation for Auditable Private Data Sharing</a></td><td>25</td><td>0</td><td>Generative</td><td>추적 가능한 이미지 생성 데이터 공유임. 로봇 무관함</td></tr>
<tr><td>687</td><td><a href='https://arxiv.org/abs/2611.35875'>Explaining Without Forgetting: Bridging Off-the-Shelf Detectors with a Multimodal LLM for Explainable Deepfake Detection</a></td><td>25</td><td>0</td><td>CV</td><td>딥페이크 탐지 설명용 MLLM 결합임. 로봇 무관함</td></tr>
<tr><td>688</td><td><a href='https://arxiv.org/abs/2611.35885'>Spatiotemporal Message Flow Adapter for Generalizable Face Forgery Detection</a></td><td>25</td><td>0</td><td>CV</td><td>얼굴 위조 탐지 CLIP adapter임. 로봇 무관함</td></tr>
<tr><td>689</td><td><a href='https://arxiv.org/abs/2611.35952'>Speech-based Person Retrieval</a></td><td>25</td><td>0</td><td>CV</td><td>음성 기반 person retrieval임. 로봇 무관함</td></tr>
<tr><td>690</td><td><a href='https://arxiv.org/abs/2611.36032'>CHORD: Learned Chunk-Conditioned Watermarking for Autoregressive Image Generation</a></td><td>25</td><td>0</td><td>Generative</td><td>AR 이미지 워터마킹임. 로봇 무관함</td></tr>
<tr><td>691</td><td><a href='https://arxiv.org/abs/2611.36216'>InfoSceneBench: Benchmarking Joint Constraint Satisfaction in Information-Rich Image Generation</a></td><td>25</td><td>0</td><td>Generative</td><td>정보 풍부 이미지 생성 벤치마크임. 로봇 무관함</td></tr>
<tr><td>692</td><td><a href='https://arxiv.org/abs/2611.36278'>FocusEarth: Where to Look and What to Preserve for Ultra-High-Resolution Remote Sensing VQA</a></td><td>25</td><td>0</td><td>Remote Sensing</td><td>초고해상도 원격탐사 VQA임. 로봇 무관함</td></tr>
<tr><td>693</td><td><a href='https://arxiv.org/abs/2611.36565'>ReelCodeBench: Can Frontier LLMs Edit What They Rebuild?</a></td><td>25</td><td>0</td><td>Code</td><td>LLM 모션 그래픽 코드 편집 벤치마크임. 로봇 무관함</td></tr>
<tr><td>694</td><td><a href='https://arxiv.org/abs/2611.36824'>HumanCtrl-Bench: Evaluating Controllability in Human-Centric Audiovisual Generation and Editing</a></td><td>25</td><td>0</td><td>Generative</td><td>인간 중심 오디오비주얼 생성 제어성 벤치마크임. 로봇 무관함</td></tr>
<tr><td>695</td><td><a href='https://arxiv.org/abs/2611.36855'>Learning All-in-One Face Analysis Model from Unlabeled Video</a></td><td>25</td><td>0</td><td>CV</td><td>비라벨 영상 all-in-one 얼굴 분석임. 로봇 무관함</td></tr>
<tr><td>696</td><td><a href='https://arxiv.org/abs/2611.36927'>CodingVBench: Rethinking Video Quality Evaluation Beyond Generative Models</a></td><td>25</td><td>0</td><td>Video</td><td>코딩 비디오 품질 평가임. 로봇 무관함</td></tr>
<tr><td>697</td><td><a href='https://arxiv.org/abs/2611.36989'>PhraseSAM: Phrase Selection and Class Correction for Open-Vocabulary Remote Sensing Segmentation</a></td><td>25</td><td>0</td><td>Remote Sensing</td><td>원격탐사 open-vocab 분할 phrase 선택임. 로봇 무관함</td></tr>
<tr><td>698</td><td><a href='https://arxiv.org/abs/2611.36998'>InstructMontage: Beat-Aware Learning for Instruction-Guided Multi-Track Video Editing</a></td><td>25</td><td>0</td><td>Video</td><td>박자 인지 다중 트랙 비디오 편집임. 로봇 무관함</td></tr>
<tr><td>699</td><td><a href='https://arxiv.org/abs/2611.37299'>Multi-Resolution Parallel Scaling for Video Question Answering at TREC 2026</a></td><td>25</td><td>0</td><td>Video QA</td><td>TREC 대회용 병렬 scaling 보고서로 novelty 낮음</td></tr>
<tr><td>700</td><td><a href='https://arxiv.org/abs/2611.37389'>PerLIC: Learned Lossless Compression with Small Integer CPU Decoders</a></td><td>25</td><td>0</td><td>Compression</td><td>CPU 정수 디코더 무손실 압축으로 무관함</td></tr>
<tr><td>701</td><td><a href='https://arxiv.org/abs/2611.37728'>Every Model Has Its Moment: Multi-Diffusion Hypothesis Sharing for Real-World Image Super-Resolution</a></td><td>25</td><td>0</td><td>Image SR</td><td>super-resolution diffusion 앙상블임</td></tr>
<tr><td>702</td><td><a href='https://arxiv.org/abs/2611.37898'>AnyStitch: Generative Large Parallax Image Stitching</a></td><td>25</td><td>0</td><td>CV</td><td>large parallax 이미지 stitching임</td></tr>
<tr><td>703</td><td><a href='https://arxiv.org/abs/2611.37905'>Neurosymbolic disaster assessment from satellite imagery</a></td><td>25</td><td>0</td><td>Remote Sensing</td><td>위성 재난 평가 neurosymbolic 응용임</td></tr>
<tr><td>704</td><td><a href='https://arxiv.org/abs/2611.34983'>CED-MoE: Reversible Service Tiers from Frozen Expert Routers</a></td><td>25</td><td>0</td><td>LLM Efficiency</td><td>MoE 서비스 tier 조절임</td></tr>
<tr><td>705</td><td><a href='https://arxiv.org/abs/2611.34988'>The Dynamics of Spectral Bias in Operator Learning</a></td><td>25</td><td>0</td><td>Theory</td><td>operator learning spectral bias 분석임</td></tr>
<tr><td>706</td><td><a href='https://arxiv.org/abs/2611.35067'>BRepJEPA: Predictive Self-Supervised Learning on Heterogeneous B-Rep Graphs</a></td><td>25</td><td>0</td><td>CAD</td><td>B-Rep JEPA 사전학습임</td></tr>
<tr><td>707</td><td><a href='https://arxiv.org/abs/2611.35071'>How much does pretraining contamination help time series foundation models?</a></td><td>25</td><td>0</td><td>Time Series</td><td>시계열 foundation 오염 분석임</td></tr>
<tr><td>708</td><td><a href='https://arxiv.org/abs/2611.35072'>Beyond Clean Data: Robust Test-Time Adaptation on Noisy Time-Series Streams</a></td><td>25</td><td>0</td><td>Time Series</td><td>시계열 TTA 잡음 대응임</td></tr>
<tr><td>709</td><td><a href='https://arxiv.org/abs/2611.35253'>Understanding Sparse Autoencoder Dictionary Size for Unlearning and Mechanistic Interpretability in LLMs</a></td><td>25</td><td>0</td><td>LLM</td><td>SAE unlearning 사전 크기 연구임</td></tr>
<tr><td>710</td><td><a href='https://arxiv.org/abs/2611.35400'>Generalization of Sharpness-Aware Minimization with Interpolating Neural Networks</a></td><td>25</td><td>0</td><td>Theory</td><td>SAM 일반화 이론임</td></tr>
<tr><td>711</td><td><a href='https://arxiv.org/abs/2611.35498'>Sequential Cross Mapping for Dynamical Causal Inference and Critical Early Warning</a></td><td>25</td><td>0</td><td>Causal</td><td>동역학 인과 추론 early warning임</td></tr>
<tr><td>712</td><td><a href='https://arxiv.org/abs/2611.35620'>Calibration Beats Robust Training for Worst-Group Coverage</a></td><td>25</td><td>0</td><td>Fairness</td><td>worst-group calibration 연구임</td></tr>
<tr><td>713</td><td><a href='https://arxiv.org/abs/2611.35669'>Behavioral Traits as Privileged Supervision for Self-Distilled Reasoning</a></td><td>25</td><td>0</td><td>LLM</td><td>행동 성향을 증류 supervision으로 씀</td></tr>
<tr><td>714</td><td><a href='https://arxiv.org/abs/2611.35680'>A-Train: Agentic End-to-End Optimization for Efficient ML Training</a></td><td>25</td><td>0</td><td>ML Systems</td><td>agentic ML 학습 최적화임</td></tr>
<tr><td>715</td><td><a href='https://arxiv.org/abs/2611.35745'>Gradient Orthogonalization: Optimality Thresholds and One-Step Gain Gaps</a></td><td>25</td><td>0</td><td>Optimization</td><td>gradient 직교화 이론임</td></tr>
<tr><td>716</td><td><a href='https://arxiv.org/abs/2611.36020'>Beyond Realism: Evaluating Generative Data Through Downstream Tasks and Distributional Diagnostics</a></td><td>25</td><td>0</td><td>Evaluation</td><td>생성 데이터 평가 진단임</td></tr>
<tr><td>717</td><td><a href='https://arxiv.org/abs/2611.36047'>From Class-Centric to Joint Class-Property Modeling in CLIP-Based Continual Learning</a></td><td>25</td><td>0</td><td>Continual</td><td>CLIP continual class-property 모델링임</td></tr>
<tr><td>718</td><td><a href='https://arxiv.org/abs/2611.36196'>Stiefel-Projected 4D Tucker Fast-Weight Memory: Zero-SVD Cubic-Kernel Linear Attention, Exact Subspace Unlearning and O(1) Multi-Hop Retrieval</a></td><td>25</td><td>0</td><td>Architecture</td><td>Tucker fast-weight memory 선형 attention임</td></tr>
<tr><td>719</td><td><a href='https://arxiv.org/abs/2611.36205'>Grouped Mixture-of-Experts</a></td><td>25</td><td>0</td><td>Architecture</td><td>Grouped MoE임</td></tr>
<tr><td>720</td><td><a href='https://arxiv.org/abs/2611.36251'>One Adapter, One Pass: Are Modular Adapters Necessary for Class-Incremental Learning?</a></td><td>25</td><td>0</td><td>Continual</td><td>class-incremental adapter 필요성 분석임</td></tr>
<tr><td>721</td><td><a href='https://arxiv.org/abs/2611.36480'>Ternix: Learning and Deploying Ternary Language Models with Shared Scaling</a></td><td>25</td><td>0</td><td>LLM Efficiency</td><td>ternary LLM 배포임</td></tr>
<tr><td>722</td><td><a href='https://arxiv.org/abs/2611.36483'>iLens: Decoding and Editing Large Language and Vision-Language Model Representations through Isolated Computation</a></td><td>25</td><td>0</td><td>Interpretability</td><td>VLM 표현 readout 편집임</td></tr>
<tr><td>723</td><td><a href='https://arxiv.org/abs/2611.36634'>Temporal Expert Caching for Accelerating Inference in MoE Diffusion Language Models</a></td><td>25</td><td>0</td><td>Generative</td><td>MoE 확산 언어 모델 expert 캐싱임</td></tr>
<tr><td>724</td><td><a href='https://arxiv.org/abs/2611.37206'>Continual Test-Time learning in Supply Chain</a></td><td>25</td><td>0</td><td>Test-time Adaptation</td><td>공급망 지연 예측에서 라벨 없이 지속 적응하는 continual test-time learning을 제안함. 초록에 방법 세부와 수치가 없고 도메인 특화임.</td></tr>
<tr><td>725</td><td><a href='https://arxiv.org/abs/2611.37414'>Transferring Dense Response Contrasts to Distinguish Unseen Perturbations</a></td><td>25</td><td>0</td><td>Bio/LG</td><td>단일세포 perturbation 예측에서 gene별 다수 라벨 prior가 LLM 예측기를 이김을 보이고, dense contrast를 전이하는 RELAY를 제안함. 분석은 꼼꼼하나 유전자 도메인 한정임.</td></tr>
<tr><td>726</td><td><a href='https://arxiv.org/abs/2611.37460'>Nonstationary Multi-Armed Bandits with Heterogeneous Arm Classes</a></td><td>25</td><td>0</td><td>Bandit Theory</td><td>arm 클래스별 변화 예산을 반영한 nonstationary bandit의 regret 상하한을 증명함. 이론은 정교하나 추천 시스템 설정이며 로보틱스와 거리가 멈.</td></tr>
<tr><td>727</td><td><a href='https://arxiv.org/abs/2611.37755'>Generative Energy-Based Modeling of Binary Data with Hypernetworks</a></td><td>25</td><td>0</td><td>Generative/EBM</td><td>hypernetwork로 coupling을 계산하는 이진 코드 energy 모델 HyperIsing임. MNIST와 고양이 이미지 소규모 실험이며 baseline 대비 우위가 평가 기준에 좌우됨.</td></tr>
<tr><td>728</td><td><a href='https://arxiv.org/abs/2611.37836'>Curvature-Matched Exploration: High-Probability $\widetilde{O}(\sqrt{dT})$ Regret for Adversarial Linear Bandits on the Euclidean Ball</a></td><td>25</td><td>0</td><td>Bandit Theory</td><td>단위 구 위 adversarial linear bandit에서 고확률 sqrt(dT) regret를 O(d) 연산으로 달성하는 이론 결과임. 순수 이론이며 응용 연결이 없음.</td></tr>
<tr><td>729</td><td><a href='https://arxiv.org/abs/2611.37840'>Learning Privately from Graphs: Privacy Amplification via Structured Subsampling</a></td><td>25</td><td>0</td><td>Privacy</td><td>neighborhood sampling과 edge dropping의 structured subsampling으로 그래프 DP-SGD의 privacy amplification을 분석함. 프라이버시 이론이며 로보틱스와 무관함.</td></tr>
<tr><td>730</td><td><a href='https://arxiv.org/abs/2611.35466'>Translated Summary Conditioning for Multilingual Large Language Model Pretraining</a></td><td>25</td><td>0</td><td>NLP/Multilingual</td><td>영어 문서에 번역된 한 문장 요약을 앞에 붙여 다국어 사전학습 데이터를 만드는 단순 기법임. 1.3B 모델 5개 언어에서 개선되나 소규모 검증임.</td></tr>
<tr><td>731</td><td><a href='https://arxiv.org/abs/2611.36231'>Unpredictable But Expected: Informativity Effects in Large Language Models</a></td><td>25</td><td>0</td><td>LM Cognition</td><td>정보성 효과가 사람 읽기에서는 보이나 LLM의 surprisal로는 설명되지 않고 사후 추론으로 나타남을 보임. 인지과학적 분석이며 로보틱스 무관함.</td></tr>
<tr><td>732</td><td><a href='https://arxiv.org/abs/2611.36730'>Eight weeks of stealth AI persuasion has little effect on political views: A field experiment</a></td><td>25</td><td>0</td><td>Social/NLP</td><td>8주 현장 실험으로 은밀한 AI 설득 효과가 작음을 보임. 사회과학 연구이고 로봇 무관</td></tr>
<tr><td>733</td><td><a href='https://arxiv.org/abs/2611.36951'>Examining Multilingual Emotion Network Topology and Probing Its Underlying Valence-Arousal Structure</a></td><td>25</td><td>0</td><td>NLP</td><td>다국어 감정 표현 네트워크 위상과 valence-arousal 구조 탐색. 탐색적 분석</td></tr>
<tr><td>734</td><td><a href='https://arxiv.org/abs/2611.36154'>Quantifying Human-AI Synergy</a></td><td>25</td><td>0</td><td>HCI</td><td>인간-AI 협업 시너지를 추정하는 통계 프레임워크임. 로보틱스 무관하고 ML 기여 약함</td></tr>
<tr><td>735</td><td><a href='https://arxiv.org/abs/2611.36621'>How Well Do Clinical Foundation Models Leverage Structured Health Data and Waveforms?</a></td><td>25</td><td>0</td><td>Medical</td><td>MedLLM이 EHR과 ECG/PPG 파형을 얼마나 활용하는지 평가함. 평가 연구임</td></tr>
<tr><td>736</td><td><a href='https://arxiv.org/abs/2611.36856'>OpenTableRAG: Open-Domain Table Question Answering over Enterprise-Scale Database through Interactive Reasoning</a></td><td>25</td><td>0</td><td>NLP</td><td>기업 DB 대상 open-domain table QA를 TableRAG로 확장함. 응용 사례 위주임</td></tr>
<tr><td>737</td><td><a href='https://arxiv.org/abs/2611.36894'>MAS4BE: An LLM-Driven Multi-Agent Sandbox for B2B Ecosystem Simulation</a></td><td>25</td><td>0</td><td>Application</td><td>B2B 자원 배분을 LLM 다중 agent 시뮬레이션으로 재구성함. 도메인 특화 시스템임</td></tr>
<tr><td>738</td><td><a href='https://arxiv.org/abs/2611.36897'>Implicit Relation Linking for Question Answering over Knowledge Graph</a></td><td>25</td><td>0</td><td>NLP</td><td>KBQA에서 암시적 관계를 KG 관계 경로에 연결하는 ImRL임. 로봇과 무관함</td></tr>
<tr><td>739</td><td><a href='https://arxiv.org/abs/2611.36985'>Par for the Proof: Agentic Compression of Lean 4 Proofs under Exact Compiler Feedback</a></td><td>25</td><td>0</td><td>LLM</td><td>Lean 4 증명을 컴파일러 피드백으로 압축하는 대회 참가 기술임. 로봇과 무관함</td></tr>
<tr><td>740</td><td><a href='https://arxiv.org/abs/2611.37140'>The Resolution Blind Spot: How Proxy Metrics and LLM-as-a-Judge Mask Forgetting and Reject Pareto-Superior Models in Low-Resource 7B Fine-Tuning</a></td><td>25</td><td>0</td><td>NLP</td><td>소형 7B fine-tuning에서 proxy 지표와 LLM judge가 forgetting을 가린다는 감사 보고임. 로봇과 무관함</td></tr>
<tr><td>741</td><td><a href='https://arxiv.org/abs/2611.37214'>RiverFormer: Attention Based Operational Streamflow Forecasting</a></td><td>25</td><td>0</td><td>Time Series</td><td>유량 예측용 Transformer 아키텍처임. 도메인 특화이고 로봇과 무관함</td></tr>
<tr><td>742</td><td><a href='https://arxiv.org/abs/2611.37318'>DoubtBench: Does Self-Doubt Help Language Models---or Just Make Them Check?</a></td><td>25</td><td>0</td><td>NLP</td><td>self-doubt 표현과 직접 확인 요청의 효과를 분리하는 benchmark임. 프롬프트 분석임</td></tr>
<tr><td>743</td><td><a href='https://arxiv.org/abs/2611.37610'>AutoAlphaBench: Can an Agent Find Alpha that Survives the Future?</a></td><td>25</td><td>0</td><td>Benchmark</td><td>정량 factor 발굴 agent benchmark임. 금융 도메인 한정임</td></tr>
<tr><td>744</td><td><a href='https://arxiv.org/abs/2611.37906'>A Proactive Longitudinal Clinical Agent for ICU Monitoring</a></td><td>25</td><td>0</td><td>Medical</td><td>ICU 모니터링용 LLM 다중 agent 임상 보조임. 로보틱스 무관함</td></tr>
<tr><td>745</td><td><a href='https://arxiv.org/abs/2611.37350'>Error-Characteristic Analysis and Context-Aware Demodulation for Event-Camera-Based VLC</a></td><td>24</td><td>0</td><td>Event Camera</td><td>event camera VLC 복조로 로봇과 무관함</td></tr>
<tr><td>746</td><td><a href='https://arxiv.org/abs/2611.37057'>Pub2FedIE: Public biomedical adapter preparation for efficient federated clinical information extraction with large language models</a></td><td>24</td><td>0</td><td>NLP</td><td>공개 생의학 데이터로 LoRA adapter를 준비해 연합학습 임상 정보 추출에 씀. 응용 위주</td></tr>
<tr><td>747</td><td><a href='https://arxiv.org/abs/2611.37176'>Lost in Translation, Found in Other Benchmarks: Cross-Task Transfer for Natural Language Inference</a></td><td>24</td><td>0</td><td>NLP</td><td>번역 대신 기존 주석 과제로 NLI 벤치마크를 구성함. 저자원 언어 평가 자원</td></tr>
<tr><td>748</td><td><a href='https://arxiv.org/abs/2611.37244'>Self-Train, Then Buy: Budgeted Adaptation of Hate-Speech Classifiers under Cross-Dataset Shift</a></td><td>24</td><td>0</td><td>NLP</td><td>LLM pseudo-label과 사람 주석 예산 배분으로 혐오 발언 분류기 적응함. 응용 분석</td></tr>
<tr><td>749</td><td><a href='https://arxiv.org/abs/2611.37726'>Same Change, Different Meaning: A Paired Audit of Epistemic Drift in LLM Rewrites</a></td><td>24</td><td>0</td><td>NLP</td><td>재작성에서 의미 변화를 judge가 일관되게 잡는지 짝지어 감사함. 평가 분석</td></tr>
<tr><td>750</td><td><a href='https://arxiv.org/abs/2611.35442'>Noise-Enabled Event-Domain Computing for Memristive Neural Hardware</a></td><td>24</td><td>0</td><td>Hardware</td><td>memristor 소자 잡음으로 확률적 뉴런 응답을 직접 생성함. 하드웨어 연구</td></tr>
<tr><td>751</td><td><a href='https://arxiv.org/abs/2611.35566'>A Graph Learning Approach for Network-Wide Real-Time Traffic Flow Prediction During Wildfire Evacuations</a></td><td>24</td><td>0</td><td>Graph/Traffic</td><td>산불 대피 교통 흐름을 그래프 학습으로 예측함. 응용</td></tr>
<tr><td>752</td><td><a href='https://arxiv.org/abs/2611.35730'>One-Bit Estimators via the Balanced Fast Johnson-Lindenstrauss Transform</a></td><td>24</td><td>0</td><td>ML Theory</td><td>균형 FJLT로 1-bit 내적 추정의 보장을 줌. 벡터 검색 이론</td></tr>
<tr><td>753</td><td><a href='https://arxiv.org/abs/2611.35773'>Multi-agent LLM consultation increases agreement but weakens it as a deferral signal in medical question answering</a></td><td>24</td><td>0</td><td>Medical NLP</td><td>다중 agent 상담이 일치도 기반 deferral 신호를 약화시킴. 의료 QA 한정</td></tr>
<tr><td>754</td><td><a href='https://arxiv.org/abs/2611.35853'>Latent Distribution Modeling for Source Localization under Training-Inference Observation Mismatch</a></td><td>24</td><td>0</td><td>Graph</td><td>관측 불일치 하에서 잠재 분포로 전파 근원을 추정함. 소셜 네트워크 응용</td></tr>
<tr><td>755</td><td><a href='https://arxiv.org/abs/2611.34958'>Keeping the Agent Out of the Hot Loop: Self-Healing DFT Workflows Across HPC Centers</a></td><td>22</td><td>1</td><td>LLM Agents/Workflow</td><td>DFT 워크플로 복구에서 LLM agent를 hot path 밖에 두고 결정적 제어 plane만 실행하게 하는 설계 경험임. 오류 1,677건 중 731건 복구 수치가 있으나 특정 HPC 운영 사례임.</td></tr>
<tr><td>756</td><td><a href='https://arxiv.org/abs/2611.35319'>From Signs to Sequences: Compositional Synthesis for Cuneiform Recognition Across Periods and Collections</a></td><td>22</td><td>0</td><td>CV</td><td>쐐기문자 인식 합성 데이터 방식임. 로봇 무관함</td></tr>
<tr><td>757</td><td><a href='https://arxiv.org/abs/2611.35339'>TabletVLM: End-to-End Cuneiform Tablet Transcription with a Spatially Grounded Vision Language Model</a></td><td>22</td><td>0</td><td>CV</td><td>쐐기문자 판 전사용 VLM임. 로봇 무관함</td></tr>
<tr><td>758</td><td><a href='https://arxiv.org/abs/2611.35475'>EmbroMaster: Controllable Multi-Stitch Embroidery Synthesis with Craft-Aware Planning</a></td><td>22</td><td>0</td><td>Generative</td><td>자수 합성 생성임. 로봇 무관함</td></tr>
<tr><td>759</td><td><a href='https://arxiv.org/abs/2611.35717'>CRMSurv: Learning Compact and Risk-discriminative Representations for Multimodal Cancer Survival Analysis</a></td><td>22</td><td>0</td><td>Medical</td><td>암 생존 분석 멀티모달 표현임. 로봇 무관함</td></tr>
<tr><td>760</td><td><a href='https://arxiv.org/abs/2611.35785'>EmbeddingProstate: A Unified Model Integrating Diagnostic, Spatial, and Semantic Representations for Prostate MRI</a></td><td>22</td><td>0</td><td>Medical</td><td>전립선 MRI 통합 모델임. 로봇 무관함</td></tr>
<tr><td>761</td><td><a href='https://arxiv.org/abs/2611.35956'>IrisMix: Compositional Makeup Transfer and Editing with Layered Diffusion</a></td><td>22</td><td>0</td><td>Generative</td><td>화장 전이 편집임. 로봇 무관함</td></tr>
<tr><td>762</td><td><a href='https://arxiv.org/abs/2611.35961'>SLUSH: Spatially Consistent 3D Lung Shape Reconstruction from Unaligned 2D Clinical X-Ray</a></td><td>22</td><td>0</td><td>Medical</td><td>X-ray 폐 3D 재구성임. 로봇 무관함</td></tr>
<tr><td>763</td><td><a href='https://arxiv.org/abs/2611.35983'>Task-Conditioned 3D U-Nets via Hypernetworks for Data-Scarce Medical Segmentation</a></td><td>22</td><td>0</td><td>Medical</td><td>hypernetwork 3D U-Net 의료 분할임. 로봇 무관함</td></tr>
<tr><td>764</td><td><a href='https://arxiv.org/abs/2611.36039'>Clinical Reports Are Not Image Captions</a></td><td>22</td><td>0</td><td>Medical</td><td>CT 임상 리포트 활용 방식임. 로봇 무관함</td></tr>
<tr><td>765</td><td><a href='https://arxiv.org/abs/2611.36109'>RadContour: Can Frozen Multimodal LLMs Segment 3D Medical Images?</a></td><td>22</td><td>0</td><td>Medical</td><td>frozen MLLM 3D 의료 분할임. 로봇 무관함</td></tr>
<tr><td>766</td><td><a href='https://arxiv.org/abs/2611.36444'>Beyond Hierarchical Alignment: Distilling Teacher Diversity for Brain Visual Decoding</a></td><td>22</td><td>0</td><td>Neuro</td><td>뇌 시각 디코딩 teacher 증류임. 로봇 무관함</td></tr>
<tr><td>767</td><td><a href='https://arxiv.org/abs/2611.36536'>MiSTR: Adaptively Mixing Spatiotemporal Resolution for Satellite Image Time Series</a></td><td>22</td><td>0</td><td>Remote Sensing</td><td>위성 시계열 시공간 해상도 혼합임. 로봇 무관함</td></tr>
<tr><td>768</td><td><a href='https://arxiv.org/abs/2611.36853'>Learning Video Exposure Correction:Large-Scale Real-World Dataset and Method</a></td><td>22</td><td>0</td><td>CV</td><td>비디오 노출 보정 데이터셋임. 로봇 무관함</td></tr>
<tr><td>769</td><td><a href='https://arxiv.org/abs/2611.36977'>Fingerprints Run in the Family: Open-World Lineage Attribution of Generative Models</a></td><td>22</td><td>0</td><td>Generative</td><td>생성 모델 계보 귀속임. 로봇 무관함</td></tr>
<tr><td>770</td><td><a href='https://arxiv.org/abs/2611.37033'>CMPF:Cross-modal Progressive Filtering for Referring Remote Sensing Image Segmentation</a></td><td>22</td><td>0</td><td>Remote Sensing</td><td>referring 원격탐사 분할 필터링임. 로봇 무관함</td></tr>
<tr><td>771</td><td><a href='https://arxiv.org/abs/2611.37237'>Film Look Transfer</a></td><td>22</td><td>0</td><td>CV</td><td>영화 색감 transfer로 로봇과 무관함</td></tr>
<tr><td>772</td><td><a href='https://arxiv.org/abs/2611.37315'>Hint-AUC: Deterministic Region-based Hint Generation for Line Art Colorization Evaluation</a></td><td>22</td><td>0</td><td>CV</td><td>선화 채색 평가 지표로 로봇 무관함</td></tr>
<tr><td>773</td><td><a href='https://arxiv.org/abs/2611.37448'>PHANTESA: Projection Harmonizes Anatomical Non-paired Trajectories, Enforcing Subject-specific Alignment for Synthesizing Missing Scans from Brain MRI</a></td><td>22</td><td>0</td><td>Medical</td><td>비쌍 의료 영상 합성으로 무관함</td></tr>
<tr><td>774</td><td><a href='https://arxiv.org/abs/2611.37589'>ERASCORE: Reference-Free Evaluation of Scene-Consistent Object Removal</a></td><td>22</td><td>0</td><td>CV</td><td>object removal 평가 지표임</td></tr>
<tr><td>775</td><td><a href='https://arxiv.org/abs/2611.37712'>SEGUE: Visual Signal as Exclusive Guidance for One-Shot Transition Effect Generation</a></td><td>22</td><td>0</td><td>Video Gen</td><td>영상 전환 효과 생성으로 무관함</td></tr>
<tr><td>776</td><td><a href='https://arxiv.org/abs/2611.37792'>Beyond a single frame: multi-frame reflection removal</a></td><td>22</td><td>0</td><td>CV</td><td>multi-frame reflection removal임</td></tr>
<tr><td>777</td><td><a href='https://arxiv.org/abs/2611.37798'>Let It Glow: Controllable Emissification of Non-Emissive Textured 3D Assets with Video Diffusion Priors</a></td><td>22</td><td>0</td><td>3D Gen</td><td>3D 자산 emissive 재질 생성임</td></tr>
<tr><td>778</td><td><a href='https://arxiv.org/abs/2611.35088'>Conf-Guard: Dynamic Multi-Turn Jailbreak Detection with Conformal Guarantees</a></td><td>22</td><td>0</td><td>LLM Safety</td><td>jailbreak 탐지임</td></tr>
<tr><td>779</td><td><a href='https://arxiv.org/abs/2611.36400'>Which population does a benchmark ranking describe?</a></td><td>22</td><td>0</td><td>Evaluation</td><td>benchmark 순위 모집단 감사임</td></tr>
<tr><td>780</td><td><a href='https://arxiv.org/abs/2611.37203'>Can Semiconductor Virtual Metrology Work with an Off-the-Shelf Model? Evaluating In-Context Learning with TabPFN-3.5</a></td><td>22</td><td>0</td><td>Tabular</td><td>반도체 virtual metrology에 TabPFN-3.5를 fine-tuning 없이 적용해 평가한 사례 연구임. 방법 기여 없이 추론이 느리다는 단점이 있음.</td></tr>
<tr><td>781</td><td><a href='https://arxiv.org/abs/2611.37252'>Interface-Conditioned Message Passing for Polymer Property Prediction</a></td><td>22</td><td>0</td><td>Chemistry/GNN</td><td>polymerization interface 메시지를 재생성하는 MPNN 확장임. EA·IP RMSE는 줄었으나 Tg에선 개선이 없고 소재 도메인에 특화됨.</td></tr>
<tr><td>782</td><td><a href='https://arxiv.org/abs/2611.35414'>SHREK: Scoring Hop-chains for Retrieval of Evidence over Knowledge Graphs</a></td><td>22</td><td>0</td><td>NLP/RAG</td><td>국소 OpenIE 그래프에서 cross-encoder로 passage 체인을 점수화하는 training-free 검색기임. HippoRAG 2와 1.1 F1 이내이나 2홉 초과에선 성능이 떨어짐.</td></tr>
<tr><td>783</td><td><a href='https://arxiv.org/abs/2611.35594'>Do LLMs Speak the User&#x27;s Language? A Study of Personalized Language Selection in Multilingual LLMs</a></td><td>22</td><td>0</td><td>NLP/Personalization</td><td>코드스위칭 대화 이력에서 사용자 응답 언어를 맞추는 PULSE 벤치마크와 SFT+RL 정렬임. 언어 선택이라는 좁은 과제임.</td></tr>
<tr><td>784</td><td><a href='https://arxiv.org/abs/2611.35882'>Beyond Persona Prompting: Latent-Conditioned Language Models as Psychometrically Valid Synthetic Respondents</a></td><td>22</td><td>0</td><td>LLM Simulation</td><td>Big Five 잠재 점수를 soft prefix와 LoRA로 주입해 합성 응답자를 만듦. 심리측정 도메인이며 로보틱스 무관함.</td></tr>
<tr><td>785</td><td><a href='https://arxiv.org/abs/2611.36939'>Analyzing Large Language Models on Japanese Focus Particle Inference</a></td><td>22</td><td>0</td><td>NLP</td><td>일본어 초점 조사 NLI 평가 분석. 언어 특화 평가</td></tr>
<tr><td>786</td><td><a href='https://arxiv.org/abs/2611.37197'>Quantifying and Bridging the Spoken--Written Vocabulary Gap in Japanese TTS with Large-Scale Ruby-Guided Speech Synthesis</a></td><td>22</td><td>0</td><td>Speech</td><td>일본어 TTS의 구어-문어 어휘 격차를 ruby 합성 음성으로 메움. 언어 특화</td></tr>
<tr><td>787</td><td><a href='https://arxiv.org/abs/2611.37284'>Evaluating Retrieval-Augmented Large Language Models for Causal Discovery in Cerebral Palsy</a></td><td>22</td><td>0</td><td>NLP/Causal</td><td>뇌성마비 인과 발견에 retrieval 기반 LLM 평가. 도메인 응용</td></tr>
<tr><td>788</td><td><a href='https://arxiv.org/abs/2611.35158'>Alphabet-Sequence Analogical Reasoning Across Large Language Models</a></td><td>22</td><td>0</td><td>LLM Eval</td><td>뒤섞은 알파벳 letter-string 유추 과제로 frontier 모델 5종 평가. 평가 보고</td></tr>
<tr><td>789</td><td><a href='https://arxiv.org/abs/2611.35783'>WeaveMX: Zero-Code Orchestration of Structured Multi-Agent Systems for Asset Generation</a></td><td>22</td><td>0</td><td>Multi-Agent</td><td>선언형 multi-agent 오케스트레이션 계층 WeaveMX. 에셋 생성 도구</td></tr>
<tr><td>790</td><td><a href='https://arxiv.org/abs/2611.36162'>RobustOPT: A Human--AI Collaborative Modeling System for Robust and Distributionally Robust Optimization</a></td><td>22</td><td>0</td><td>LLM</td><td>robust optimization 모델링을 LLM과 사람이 협업해 만드는 시스템임. 응용 시스템 성격이 강함</td></tr>
<tr><td>791</td><td><a href='https://arxiv.org/abs/2611.36310'>TRU-PULSE: Population Understanding through Longitudinal Synthesis of Evidence</a></td><td>22</td><td>0</td><td>Application</td><td>임상 longitudinal 기록을 agent로 분석하는 시스템임. 로보틱스 무관함</td></tr>
<tr><td>792</td><td><a href='https://arxiv.org/abs/2611.36508'>LesionGuard-CT: Task-Constrained Sparse-ViewReconstruction for Reliable Pulmonary Nodule Measurement</a></td><td>22</td><td>0</td><td>Medical</td><td>희소 시점 CT 재구성에 병변 제약을 넣어 결절 측정을 개선함. 의료 영상 응용임</td></tr>
<tr><td>793</td><td><a href='https://arxiv.org/abs/2611.36609'>Natural-Language Zero-Knowledge Verification via Skeptical MCP Tools</a></td><td>22</td><td>0</td><td>Security</td><td>MCP 도구를 통한 zero-knowledge 검증 자연어 인터페이스임. 로보틱스 무관함</td></tr>
<tr><td>794</td><td><a href='https://arxiv.org/abs/2611.36646'>AskWearables: Computed, Minimum-Necessary Context for AI Agents over Personal Wearable Data</a></td><td>22</td><td>0</td><td>LLM Agent</td><td>웨어러블 데이터 질의를 typed query와 정책 게이트로 제한하는 broker임. 프라이버시 시스템임</td></tr>
<tr><td>795</td><td><a href='https://arxiv.org/abs/2611.36888'>DSArena: Evaluating LLMs as Data Science Agents through Human Preferences</a></td><td>22</td><td>0</td><td>Benchmark</td><td>사람 선호 기반 data science agent 평가 플랫폼임. 로보틱스 무관함</td></tr>
<tr><td>796</td><td><a href='https://arxiv.org/abs/2611.36904'>Paper2Skill: Compiling Jailbreak Research into Reusable and Evidence-Grounded Evaluation Skills</a></td><td>22</td><td>0</td><td>Security</td><td>jailbreak 논문을 재사용 가능한 평가 Skill로 컴파일함. 로봇과 무관함</td></tr>
<tr><td>797</td><td><a href='https://arxiv.org/abs/2611.36330'>Unilateral Adoption of LLM-Written Policy Weights in a Multi-UAV Aerial Base Station Game</a></td><td>20</td><td>1</td><td>Multi-UAV</td><td>UAV 게임 LLM 정책 가중치임</td></tr>
<tr><td>798</td><td><a href='https://arxiv.org/abs/2611.36804'>Physics-residual reinforcement learning for accurate multi-step temperature prediction of alkaline electrolyzers under renewable power</a></td><td>20</td><td>1</td><td>RL</td><td>전해조 온도 예측 physics-residual RL임</td></tr>
<tr><td>799</td><td><a href='https://arxiv.org/abs/2611.36652'>Design and Fabrication of a Microinjector to Conduct Columnar Injection of Stem Cells for Treating Parkinson&#x27;s Patients</a></td><td>20</td><td>1</td><td>Biomedical</td><td>줄기세포 미세주입기 설계로 우리 주제와 무관함</td></tr>
<tr><td>800</td><td><a href='https://arxiv.org/abs/2611.35795'>EvoKIE: A Co-Evolutionary Framework for Document Key Information Extraction</a></td><td>20</td><td>0</td><td>NLP</td><td>문서 KIE co-evolution 프레임워크임. 로봇 무관함</td></tr>
<tr><td>801</td><td><a href='https://arxiv.org/abs/2611.35838'>Mirror Stress Test of TotalSegmentator and CADS: Position Dependence and Left-Right Labeling in CT Organ Segmentation</a></td><td>20</td><td>0</td><td>Medical</td><td>CT 분할 좌우 라벨 mirror 테스트임. 로봇 무관함</td></tr>
<tr><td>802</td><td><a href='https://arxiv.org/abs/2611.35895'>Where They Appear Tells Who They Are: Book-Level Character Clustering in Manga</a></td><td>20</td><td>0</td><td>CV</td><td>만화 캐릭터 클러스터링임. 로봇 무관함</td></tr>
<tr><td>803</td><td><a href='https://arxiv.org/abs/2611.36048'>VASP: Visual-anchored Agent for Scientific Poster Generation</a></td><td>20</td><td>0</td><td>NLP</td><td>과학 포스터 생성 agent임. 로봇 무관함</td></tr>
<tr><td>804</td><td><a href='https://arxiv.org/abs/2611.36112'>HotSpotter to HardSpotter: Animal Re-Identification from Local Matches Above Chance</a></td><td>20</td><td>0</td><td>CV</td><td>동물 re-ID임. 로봇 무관함</td></tr>
<tr><td>805</td><td><a href='https://arxiv.org/abs/2611.36411'>PULSE: Single-Pass Pixel-Level Uncertainty for Medical Image-to-Image Models with a Beta Output Head</a></td><td>20</td><td>0</td><td>Medical</td><td>의료 image-to-image 불확실성임. 로봇 무관함</td></tr>
<tr><td>806</td><td><a href='https://arxiv.org/abs/2611.36732'>MedFrame-R1: Reliable Reinforcement Learning Framework for a Baseline Medical MLLM with Multimodal Reasoning</a></td><td>20</td><td>0</td><td>Medical</td><td>의료 MLLM RL reward 신뢰성임. 로봇 무관함</td></tr>
<tr><td>807</td><td><a href='https://arxiv.org/abs/2611.36943'>Pick, Don&#x27;t Push: Emotion-Preserving Face Augmentation via Pre-Generation Noise Selection</a></td><td>20</td><td>0</td><td>Generative</td><td>감정 보존 얼굴 증강임. 로봇 무관함</td></tr>
<tr><td>808</td><td><a href='https://arxiv.org/abs/2611.37092'>IRadiDINO: Radiometric Variation-Aware Domain Generalization for Aerial Thermal Infrared Vehicle Detection</a></td><td>20</td><td>0</td><td>Remote Sensing</td><td>열적외 차량 탐지 도메인 일반화임. 로봇 무관함</td></tr>
<tr><td>809</td><td><a href='https://arxiv.org/abs/2611.37451'>Mitral-AIM: Interval-Aware Anatomy-Motion Learning for Mitral Regurgitation Detection from B-Mode 4D TEE</a></td><td>20</td><td>0</td><td>Medical</td><td>승모판 역류 검출 의료 응용임</td></tr>
<tr><td>810</td><td><a href='https://arxiv.org/abs/2611.37538'>Manekko: Training Small but Foundational 3D Medical Models by Mimicking Natural Vision Model Features</a></td><td>20</td><td>0</td><td>Medical</td><td>3D 의료 모델을 2D 자연 영상 feature로 증류함</td></tr>
<tr><td>811</td><td><a href='https://arxiv.org/abs/2611.37640'>ANON: Asymmetric and Narrated Outward-expansion Network for Photo Composition Repair</a></td><td>20</td><td>0</td><td>Image Gen</td><td>사진 구도 outpainting임</td></tr>
<tr><td>812</td><td><a href='https://arxiv.org/abs/2611.37724'>Spatial Generalization of Satellite Image Time Series Foundation Models: Role of Auxiliary Variables as Inputs or Targets in Vegetation Type Mapping</a></td><td>20</td><td>0</td><td>Remote Sensing</td><td>위성 시계열 foundation 모델 분석임</td></tr>
<tr><td>813</td><td><a href='https://arxiv.org/abs/2611.34993'>Deep convolutional neural networks based on the special affine Fourier transform</a></td><td>20</td><td>0</td><td>Theory</td><td>special affine Fourier 변환 CNN임</td></tr>
<tr><td>814</td><td><a href='https://arxiv.org/abs/2611.35009'>Recalibration with Reasoning Priors is all you need for reliable Time-Series Anomaly Detection</a></td><td>20</td><td>0</td><td>Time Series</td><td>시계열 이상 탐지 recalibration임</td></tr>
<tr><td>815</td><td><a href='https://arxiv.org/abs/2611.35059'>What Matters for Predicting the Next Tennis Shot? Local Context and Multi-Attribute Modeling</a></td><td>20</td><td>0</td><td>Sports</td><td>테니스 다음 샷 예측임</td></tr>
<tr><td>816</td><td><a href='https://arxiv.org/abs/2611.35060'>Hybrid Neural Network Training with Two-Dimensional Model-Based Subspace Search</a></td><td>20</td><td>0</td><td>Optimization</td><td>미분 없는 신경망 학습 subspace 탐색임</td></tr>
<tr><td>817</td><td><a href='https://arxiv.org/abs/2611.35265'>From Confidence Scores to Decision Consequences: A Decision-Theoretic Approach to Communicating Uncertainty for Atrial-Fibrillation Detection</a></td><td>20</td><td>0</td><td>Medical</td><td>불확실성 소통 의사결정 이론임</td></tr>
<tr><td>818</td><td><a href='https://arxiv.org/abs/2611.35534'>SpecZip: Efficient Speculative Drafter Training on Compressed Hidden-State Caches</a></td><td>20</td><td>0</td><td>LLM Efficiency</td><td>speculative drafter 학습 효율화임</td></tr>
<tr><td>819</td><td><a href='https://arxiv.org/abs/2611.35695'>EngressionTS: Turning Deep Time Series Models into Probabilistic Forecasters</a></td><td>20</td><td>0</td><td>Time Series</td><td>시계열 확률 예측 변환임</td></tr>
<tr><td>820</td><td><a href='https://arxiv.org/abs/2611.35767'>Fast Neural Combinatorial Optimization via Parallel Oracles</a></td><td>20</td><td>0</td><td>CO</td><td>neural 조합 최적화 병렬 oracle임</td></tr>
<tr><td>821</td><td><a href='https://arxiv.org/abs/2611.35881'>When Gradient Disagreement Improves Prediction in Looped Networks</a></td><td>20</td><td>0</td><td>Theory</td><td>looped network gradient 불일치임</td></tr>
<tr><td>822</td><td><a href='https://arxiv.org/abs/2611.35906'>Artificial Unintelligence? Operation Mismatch Limits Circuits&#x27; Use of Shared Representational Structure</a></td><td>20</td><td>0</td><td>Interpretability</td><td>원형 표현 연산 불일치 분석임</td></tr>
<tr><td>823</td><td><a href='https://arxiv.org/abs/2611.36001'>Measurement-Triggered Channel Memories for Irregularly Sampled Clinical and Wearable Time Series</a></td><td>20</td><td>0</td><td>Time Series</td><td>불규칙 시계열 memory임</td></tr>
<tr><td>824</td><td><a href='https://arxiv.org/abs/2611.36019'>Principled Data Generation for MetaBBO via Active Task Selection</a></td><td>20</td><td>0</td><td>Optimization</td><td>MetaBBO 데이터 생성임</td></tr>
<tr><td>825</td><td><a href='https://arxiv.org/abs/2611.36030'>Do Feature Attributions Need Generative Flows? A Theoretical and Empirical Reality Check</a></td><td>20</td><td>0</td><td>XAI</td><td>Integrated Gradients flow 재검토임</td></tr>
<tr><td>826</td><td><a href='https://arxiv.org/abs/2611.36044'>A Masked Future Is Not a Hidden Future: Keeping MXFP8 Attention Causal</a></td><td>20</td><td>0</td><td>ML Systems</td><td>MXFP8 causal attention 누수 문제임</td></tr>
<tr><td>827</td><td><a href='https://arxiv.org/abs/2611.36110'>When Data Selection Pays for Itself: Fixed-Budget Value, Evidence, and What to Test Next</a></td><td>20</td><td>0</td><td>Data</td><td>데이터 선택 가치 평가임</td></tr>
<tr><td>828</td><td><a href='https://arxiv.org/abs/2611.36160'>PixLUT: Nanosecond ImageNet Classification with LUT-based Convolutional Architectures on Pure FPGA Fabric</a></td><td>20</td><td>0</td><td>Hardware</td><td>FPGA LUT 분류임</td></tr>
<tr><td>829</td><td><a href='https://arxiv.org/abs/2611.36174'>TS-RSI: Recursive Self-Improvement in Long-Term Time Series Forecasting</a></td><td>20</td><td>0</td><td>Time Series</td><td>시계열 예측 자기 개선임</td></tr>
<tr><td>830</td><td><a href='https://arxiv.org/abs/2611.36249'>Partition-Invariant Federated Class-Incremental Learning via Closed-Form Aggregation of Sufficient Statistics</a></td><td>20</td><td>0</td><td>Federated</td><td>연합 class-incremental 폐형 집계임</td></tr>
<tr><td>831</td><td><a href='https://arxiv.org/abs/2611.36343'>Navigating the Boolean Hypercube: Sharpness-Aware Minimization Directly in Discrete Loss Landscapes</a></td><td>20</td><td>0</td><td>Optimization</td><td>이진망 SAM임</td></tr>
<tr><td>832</td><td><a href='https://arxiv.org/abs/2611.36364'>Auditing Adversarial Robustness with Training-time Canaries</a></td><td>20</td><td>0</td><td>Robustness</td><td>적대 견고성 canary 감사임</td></tr>
<tr><td>833</td><td><a href='https://arxiv.org/abs/2611.36481'>Collaboration through Diversity and Specialization via Orthogonality for Improved LoRA-based MoE</a></td><td>20</td><td>0</td><td>LLM</td><td>LoRA MoE 직교성임</td></tr>
<tr><td>834</td><td><a href='https://arxiv.org/abs/2611.36547'>KEEP: Dynamic Expert Sparsification for Mixture-of-Experts Models</a></td><td>20</td><td>0</td><td>LLM Efficiency</td><td>MoE expert 희소화임</td></tr>
<tr><td>835</td><td><a href='https://arxiv.org/abs/2611.36676'>How Much Weight Can Your LLM Bench? Benchmarking Weight-Space Programming on Open Language Models</a></td><td>20</td><td>0</td><td>LLM</td><td>weight-space programming benchmark임</td></tr>
<tr><td>836</td><td><a href='https://arxiv.org/abs/2611.36830'>Scaling Context Down for On-Device Tabular Foundation Models</a></td><td>20</td><td>0</td><td>Tabular</td><td>on-device tabular foundation임</td></tr>
<tr><td>837</td><td><a href='https://arxiv.org/abs/2611.36832'>Token Tells: Prompt Tokens That Copy a Steering Vector Need Its Direction</a></td><td>20</td><td>0</td><td>LLM</td><td>steering vector token 탐색임</td></tr>
<tr><td>838</td><td><a href='https://arxiv.org/abs/2611.36889'>On the Dissociation of Order and Identity in Number Manifold Representations</a></td><td>20</td><td>0</td><td>Interpretability</td><td>숫자 manifold 순서와 identity 분리임</td></tr>
<tr><td>839</td><td><a href='https://arxiv.org/abs/2611.36912'>Symmetry Slippage in Equivariant ML: Creation, Computation, and Corrections</a></td><td>20</td><td>0</td><td>Theory</td><td>equivariant 대칭 slippage임</td></tr>
<tr><td>840</td><td><a href='https://arxiv.org/abs/2611.37055'>CLEAR: A Causal, Lightweight, and Explainable Artifact Removal Framework for Wearable ECG Monitoring</a></td><td>20</td><td>0</td><td>Signal/Biomed</td><td>28K 파라미터 causal 구조로 웨어러블 ECG 잡음을 제거하고 품질을 판정하는 소형 모델임. 응용 특화이며 더 큰 비교 모델보다 오차가 큼.</td></tr>
<tr><td>841</td><td><a href='https://arxiv.org/abs/2611.37631'>Does Better Drift Detection Always Yield Better Models? An Empirical Study on Stream Learning</a></td><td>20</td><td>0</td><td>Stream Learning</td><td>drift detector 정확도가 모델 성능 향상으로 이어지는지를 합성 데이터로 실험한 연구임. 약한 drift에선 오탐 업데이트가 해롭다는 결론이나 새 방법은 없음.</td></tr>
<tr><td>842</td><td><a href='https://arxiv.org/abs/2611.37850'>Privacy Amplification by Shuffling via Random Allocation among Clones</a></td><td>20</td><td>0</td><td>Privacy Theory</td><td>shuffling의 privacy amplification을 1-out-of-m random allocation으로 환원해 더 촘촘한 bound와 accountant를 제시함. DP 이론이며 로보틱스 무관함.</td></tr>
<tr><td>843</td><td><a href='https://arxiv.org/abs/2611.35225'>SurfacePrint: Typographic Fingerprints of LLMs</a></td><td>20</td><td>0</td><td>NLP/Detection</td><td>구두점·공백·Markdown 97개 타이포 특징과 tree 분류기로 LLM 생성 텍스트를 AUROC 0.983으로 판별함. 가벼운 탐지기이나 응용 범위가 좁음.</td></tr>
<tr><td>844</td><td><a href='https://arxiv.org/abs/2611.35440'>CriticGEC: Learning Diagnostic Feedback for Chinese Grammatical Error Correction</a></td><td>20</td><td>0</td><td>NLP/GEC</td><td>중국어 문법 교정 후보를 진단·비평하는 CriticGEC과 25만 건 자동 구성 critique 데이터를 제안함. 특정 언어 과제 중심의 incremental 개선임.</td></tr>
<tr><td>845</td><td><a href='https://arxiv.org/abs/2611.36259'>BALANCER: Balanced Agentic Learning via Adaptive dyNamic Context ExtRaction for Hard Word Sense Disambiguation</a></td><td>20</td><td>0</td><td>NLP/WSD</td><td>희귀 어의를 균형 있게 고려하는 agentic 검색 파이프라인으로 hard WSD SOTA를 냄. 특정 과제 최적화임.</td></tr>
<tr><td>846</td><td><a href='https://arxiv.org/abs/2611.37235'>VESTIGE: What De-identification Leaves Behind in Multilingual Healthcare Communication</a></td><td>20</td><td>0</td><td>NLP/Benchmark</td><td>다국어 의료 텍스트 비식별화 벤치마크 VESTIGE. 데이터셋 기여</td></tr>
<tr><td>847</td><td><a href='https://arxiv.org/abs/2611.37256'>Measuring Word-Order Flexibility Without Syntactic Annotations</a></td><td>20</td><td>0</td><td>NLP</td><td>주석 없이 어순 유연성을 재는 word-pair asymmetry 지표. 언어학 지표</td></tr>
<tr><td>848</td><td><a href='https://arxiv.org/abs/2611.37357'>BhashaGuard: Robust Transformer Models for Hindi Language under Stealthy Poisoning Attacks</a></td><td>20</td><td>0</td><td>NLP/Security</td><td>힌디어 분류기의 data poisoning 취약성 평가. 언어 특화</td></tr>
<tr><td>849</td><td><a href='https://arxiv.org/abs/2611.37706'>Can an LLM Reason Like a Lawyer? Benchmarking the ability of LLMs to map the facts of a case to the elements of the applicable legal rule</a></td><td>20</td><td>0</td><td>NLP/Legal</td><td>사실을 법 조항 요건에 대응시키는 법률 추론 벤치마크. 도메인 벤치마크</td></tr>
<tr><td>850</td><td><a href='https://arxiv.org/abs/2611.35494'>When Accuracy Is Not Enough: Evaluating Trustworthiness in High-Stakes Lease Interpretation</a></td><td>20</td><td>0</td><td>Legal NLP</td><td>임대 계약 해석의 신뢰성 평가 틀. 도메인 평가</td></tr>
<tr><td>851</td><td><a href='https://arxiv.org/abs/2611.36169'>Building Conversational Digital Twins of Natural Ecosystems with Reactive Artificial Intelligence</a></td><td>20</td><td>0</td><td>Application</td><td>생태계 대화형 digital twin의 reactive 아키텍처 사례 연구임. 일반화 가능한 새 방법 약함</td></tr>
<tr><td>852</td><td><a href='https://arxiv.org/abs/2611.36371'>ProvenanceTrace: Atomic Claim Verification Across Financial and Open-Domain AI Systems</a></td><td>20</td><td>0</td><td>NLP</td><td>금융 AI 출력을 atomic claim으로 나눠 근거를 연결하는 vision paper임. 예비 PoC 수준임</td></tr>
<tr><td>853</td><td><a href='https://arxiv.org/abs/2611.36616'>Error Propagation in AI Medical Note Transcription: A Controlled Perturbation Study</a></td><td>20</td><td>0</td><td>Medical</td><td>의료 노트 전사에서 오류 전파를 섭동 실험으로 분석함. 로보틱스 무관함</td></tr>
<tr><td>854</td><td><a href='https://arxiv.org/abs/2611.36929'>HBFresh: Selective Refresh Management for LLM Inference on High-Bandwidth Flash</a></td><td>20</td><td>0</td><td>Systems</td><td>HBF 메모리에서 LLM 추론용 refresh 관리를 제안함. 하드웨어 시스템 연구임</td></tr>
<tr><td>855</td><td><a href='https://arxiv.org/abs/2611.37177'>LLM Agent Performance on Obfuscated Financial Data</a></td><td>20</td><td>0</td><td>Finance</td><td>난독화된 금융 데이터에서 LLM agent 성능을 분석함. 로보틱스 무관함</td></tr>
<tr><td>856</td><td><a href='https://arxiv.org/abs/2611.37276'>Antenna Design at a Turning Point - Giving general-purpose AI agents the freedom to choose their tools</a></td><td>20</td><td>0</td><td>Application</td><td>안테나 설계를 범용 AI agent에 도구 선택권을 주어 수행한 사례임. 응용 관찰기임</td></tr>
<tr><td>857</td><td><a href='https://arxiv.org/abs/2611.37438'>A Retrospective Study of Multiscale Power Residuals and Clear-sky-index Persistence for Four-hour Photovoltaic Forecasting</a></td><td>20</td><td>0</td><td>Time Series</td><td>태양광 발전 4시간 예측에 다중 스케일 잔차를 쓰는 회고 연구임. 로보틱스 무관함</td></tr>
<tr><td>858</td><td><a href='https://arxiv.org/abs/2611.36211'>Easy Peeler: Towards Efficient Modular Medical Image Registration</a></td><td>18</td><td>0</td><td>Medical</td><td>의료 영상 registration임. 로봇 무관함</td></tr>
<tr><td>859</td><td><a href='https://arxiv.org/abs/2611.36242'>Do Segmentation Encoders Learn Diagnostic Representations? A Skin-Lesion Classification Study</a></td><td>18</td><td>0</td><td>Medical</td><td>피부 병변 분할 인코더 분석임. 로봇 무관함</td></tr>
<tr><td>860</td><td><a href='https://arxiv.org/abs/2611.36298'>Hybrid ConvNeXt-Swin Model for AI Image Detection</a></td><td>18</td><td>0</td><td>CV</td><td>AI 생성 이미지 탐지 하이브리드 모델임. 로봇 무관함</td></tr>
<tr><td>861</td><td><a href='https://arxiv.org/abs/2611.36376'>Reconstructing Gene Expression Fields from Histology</a></td><td>18</td><td>0</td><td>Medical</td><td>조직 유전자 발현 필드 재구성임. 로봇 무관함</td></tr>
<tr><td>862</td><td><a href='https://arxiv.org/abs/2611.36496'>Lecture Capture as a Classroom Sensor: Automated Attendance and Participation from Existing Recordings in an MBA Course</a></td><td>18</td><td>0</td><td>CV</td><td>강의 녹화 출석·참여 추정임. 로봇 무관함</td></tr>
<tr><td>863</td><td><a href='https://arxiv.org/abs/2611.36503'>Niche vs. Cliché: Grounded Visual Discovery of Design Motifs at a Century Scale</a></td><td>18</td><td>0</td><td>CV</td><td>디자인 motif 발견임. 로봇 무관함</td></tr>
<tr><td>864</td><td><a href='https://arxiv.org/abs/2611.36529'>LesionSpeak: Segmentation-guided LoRA adaptation of a vision-language model for grounded brain MRI report generation</a></td><td>18</td><td>0</td><td>Medical</td><td>뇌 MRI 리포트 LoRA임. 로봇 무관함</td></tr>
<tr><td>865</td><td><a href='https://arxiv.org/abs/2611.36553'>From a Billion Poses to One: Global Registration of 2D Histology to MRI Volumes</a></td><td>18</td><td>0</td><td>Medical</td><td>조직 절편-MRI 전역 정합임. 로봇 무관함</td></tr>
<tr><td>866</td><td><a href='https://arxiv.org/abs/2611.36668'>Closing the Perception-Report Gap in Chest CT Reporting through Autoregressive Finding Decisions</a></td><td>18</td><td>0</td><td>Medical</td><td>흉부 CT 리포트 gap 해소임. 로봇 무관함</td></tr>
<tr><td>867</td><td><a href='https://arxiv.org/abs/2611.36876'>TAVO: Target-Aware Source Curation for Budgeted Cross-Center Tumor Segmentation</a></td><td>18</td><td>0</td><td>Medical</td><td>종양 분할 소스 선별임. 로봇 무관함</td></tr>
<tr><td>868</td><td><a href='https://arxiv.org/abs/2611.36960'>What Should EEG Be Aligned To? Brain-Grounded Visual Targets for EEG-to-Image Retrieval</a></td><td>18</td><td>0</td><td>Neuro</td><td>EEG-이미지 retrieval 정렬 타깃임. 로봇 무관함</td></tr>
<tr><td>869</td><td><a href='https://arxiv.org/abs/2611.36984'>When Models Disagree with the Majority: Human-Supported Errors in Dynamic Facial Expression Recognition</a></td><td>18</td><td>0</td><td>CV</td><td>동적 표정 인식 오류 분석임. 로봇 무관함</td></tr>
<tr><td>870</td><td><a href='https://arxiv.org/abs/2611.37040'>ScopeBind: Attributing Edited Images to Registered Watermarked Releases</a></td><td>18</td><td>0</td><td>Generative</td><td>편집 이미지 워터마크 귀속임. 로봇 무관함</td></tr>
<tr><td>871</td><td><a href='https://arxiv.org/abs/2611.37152'>Linearized Face Representations for Open-Set Identity Unlearning</a></td><td>18</td><td>0</td><td>CV</td><td>얼굴 open-set identity unlearning임. 로봇 무관함</td></tr>
<tr><td>872</td><td><a href='https://arxiv.org/abs/2611.37458'>Deep Prototype Learning: A Unified Taxonomy and Survey in Medical Imaging</a></td><td>18</td><td>0</td><td>Medical</td><td>의료 prototype learning survey임</td></tr>
<tr><td>873</td><td><a href='https://arxiv.org/abs/2611.37515'>GALA-3D: Self-Supervised Global and Local Anatomical Pretraining for Label-Efficient 3D Medical Image Segmentation</a></td><td>18</td><td>0</td><td>Medical</td><td>3D 의료 영상 SSL 사전학습임</td></tr>
<tr><td>874</td><td><a href='https://arxiv.org/abs/2611.37230'>Interpretable &amp; Fine-grained Novelty Detection via LLM Embeddings</a></td><td>18</td><td>0</td><td>NLP/Meta</td><td>LLM 임베딩 유사도로 논문 novelty를 측정하겠다는 제안임. 초록에 방법과 결과가 거의 없고 코드도 미공개임.</td></tr>
<tr><td>875</td><td><a href='https://arxiv.org/abs/2611.35264'>Finding the Parallels: A Path to Evaluating Summarization from Low-Resource Languages</a></td><td>18</td><td>0</td><td>NLP/Benchmark</td><td>문장 병렬 데이터를 문서 수준 요약 벤치마크로 바꾸는 ParaWeave로 저자원 언어 10종을 구성함. 평가 자원 기여임.</td></tr>
<tr><td>876</td><td><a href='https://arxiv.org/abs/2611.35738'>Federated Agentic RAG for Service Policy Consultation</a></td><td>18</td><td>0</td><td>NLP/RAG</td><td>서비스 정책 상담에서 도메인별 agent가 증거만 반환하고 사용자 속성은 로컬에 두는 federated agentic RAG임. 토큰 35% 절감이나 응용 설계임.</td></tr>
<tr><td>877</td><td><a href='https://arxiv.org/abs/2611.37293'>From Prompt to Variable: How Acceptance, Section, and Label Rules Shape LLM-Extracted Financial Disclosures</a></td><td>18</td><td>0</td><td>NLP/Finance</td><td>재무 공시 LLM 추출 규칙이 변수 구성에 미치는 영향 분석. 금융 실증 연구</td></tr>
<tr><td>878</td><td><a href='https://arxiv.org/abs/2611.37881'>Puns Lost in Translation: A Location-Based Measure and Benchmark for English-French Pun Translation</a></td><td>18</td><td>0</td><td>NLP</td><td>영불 pun 번역 보존을 위치 기반으로 재는 지표와 벤치마크. 언어 특화</td></tr>
<tr><td>879</td><td><a href='https://arxiv.org/abs/2611.36194'>Tracing Whose Voices Survive AI Summarization: An Evidence-Linked Audit Interface for Civic Synthesis</a></td><td>18</td><td>0</td><td>HCI</td><td>요약 문장을 원문 근거에 연결하는 감사 인터페이스 도구임. 로보틱스와 무관함</td></tr>
<tr><td>880</td><td><a href='https://arxiv.org/abs/2611.36337'>Patient Journey Insight Benchmark: Synthetic Longitudinal Records for Cross-Note Clinical Reasoning</a></td><td>18</td><td>0</td><td>Benchmark</td><td>합성 임상 기록 기반 cross-note 추론 benchmark임. 로보틱스 무관함</td></tr>
<tr><td>881</td><td><a href='https://arxiv.org/abs/2611.36934'>Aynaz: Offline, Document-Grounded Explanations of Words and Figures with Small Local Language Models</a></td><td>18</td><td>0</td><td>Application</td><td>로컬 소형 LM으로 문서 단어와 그림을 설명하는 데스크톱 리더임. 응용 도구임</td></tr>
<tr><td>882</td><td><a href='https://arxiv.org/abs/2611.37200'>EduGraph: A Data Infrastructure Connecting Curriculum Knowledge and Learner Evidence for Teaching Agents</a></td><td>18</td><td>0</td><td>Education</td><td>교육과정과 학습자 증거를 잇는 지식 그래프 인프라임. 로보틱스 무관함</td></tr>
<tr><td>883</td><td><a href='https://arxiv.org/abs/2611.37481'>Graph-Based Aggregation for Writer Identification and Retrieval</a></td><td>17</td><td>0</td><td>CV</td><td>필기자 식별 graph 집계로 무관함</td></tr>
<tr><td>884</td><td><a href='https://arxiv.org/abs/2611.37554'>Patient-Specific Residual-Error Modeling in Personalized Mandarin Dysarthric ASR: Distributional Fidelity and Correction Diagnostics</a></td><td>16</td><td>0</td><td>Speech</td><td>구음장애 ASR의 환자별 잔여 오류 분포 모델링. 의료 음성 응용</td></tr>
<tr><td>885</td><td><a href='https://arxiv.org/abs/2611.36987'>Object-Flow Machine Learning: Operation-Level Surrogate Modeling for Self-Driving Laboratories</a></td><td>15</td><td>1</td><td>Lab Automation</td><td>자율 실험실 surrogate 모델임</td></tr>
<tr><td>886</td><td><a href='https://arxiv.org/abs/2611.37112'>Design and Fabrication of a Conceptual Model for a Portable Ring Shaped Medical Imaging Apparatus</a></td><td>15</td><td>1</td><td>Biomedical</td><td>의료영상 장치 개념 설계로 무관함</td></tr>
<tr><td>887</td><td><a href='https://arxiv.org/abs/2611.36688'>BRIEF Parameter Analysis and the Colour Extension for Texture Classification</a></td><td>15</td><td>0</td><td>CV</td><td>BRIEF 질감 분류 분석임. 로봇 무관함</td></tr>
<tr><td>888</td><td><a href='https://arxiv.org/abs/2611.36898'>OralDetect: An Open and Unified Model Family for Multi-Modality Dental Object Detection</a></td><td>15</td><td>0</td><td>Medical</td><td>치과 객체 탐지 모델임. 로봇 무관함</td></tr>
<tr><td>889</td><td><a href='https://arxiv.org/abs/2611.37468'>Divide First: A Compact 3D Model for Per-Breast Region and Nipple Landmark Segmentation in Breast DCE-MRI</a></td><td>15</td><td>0</td><td>Medical</td><td>유방 MRI 분할 응용임</td></tr>
<tr><td>890</td><td><a href='https://arxiv.org/abs/2611.37507'>Generating Synthetic Data with Diffusion Models for Writer Identification</a></td><td>15</td><td>0</td><td>CV</td><td>필기자 식별 합성 데이터로 무관함</td></tr>
<tr><td>891</td><td><a href='https://arxiv.org/abs/2611.37682'>Beyond Sparse Prompts: Reference-Guided Progressive Prototype-Prompted SAM for Vessel Segmentation</a></td><td>15</td><td>0</td><td>Medical</td><td>혈관 분할 SAM 응용임</td></tr>
<tr><td>892</td><td><a href='https://arxiv.org/abs/2611.37694'>Demographic bias and likelihood-ratio calibration in forensic face comparison, measured with synthetic faces and checked against real ones</a></td><td>15</td><td>0</td><td>Face</td><td>법의학 얼굴 비교 편향 분석임</td></tr>
<tr><td>893</td><td><a href='https://arxiv.org/abs/2611.37858'>MineNetTrace: A trajectory inference approach and Sentinel-2 benchmark for global mine monitoring</a></td><td>15</td><td>0</td><td>Remote Sensing</td><td>광산 모니터링 위성 응용임</td></tr>
<tr><td>894</td><td><a href='https://arxiv.org/abs/2611.34961'>CardioJEPA: A Framework for Holistic Cardiac Representations Through Predictive Multimodal Alignment with ECG-Preservation</a></td><td>15</td><td>0</td><td>Medical</td><td>ECG 표현 학습 응용임</td></tr>
<tr><td>895</td><td><a href='https://arxiv.org/abs/2611.34984'>TRAIL-UKB: A sparse-autoencoder atlas of disease-trajectory transformer representations</a></td><td>15</td><td>0</td><td>Interpretability</td><td>질병 trajectory SAE atlas임</td></tr>
<tr><td>896</td><td><a href='https://arxiv.org/abs/2611.34990'>Hyperbolic machine learning moment closures for the Vlasov--Poisson--BGK equations</a></td><td>15</td><td>0</td><td>Physics ML</td><td>Vlasov 방정식 ML closure임</td></tr>
<tr><td>897</td><td><a href='https://arxiv.org/abs/2611.35010'>A Novel Hybrid Inference Scheme for Diffusion-Based AIGC Services in MEC Networks</a></td><td>15</td><td>0</td><td>Networking</td><td>MEC diffusion 추론 스킴임</td></tr>
<tr><td>898</td><td><a href='https://arxiv.org/abs/2611.35055'>Triangles Are All You Need: Subcubic Protein Structure Prediction with TriHyena</a></td><td>15</td><td>0</td><td>Bio</td><td>단백질 구조 예측 효율화임</td></tr>
<tr><td>899</td><td><a href='https://arxiv.org/abs/2611.35077'>Adelic Neural Network Architectures via Universal Approximation</a></td><td>15</td><td>0</td><td>Theory</td><td>adelic 신경망 이론임</td></tr>
<tr><td>900</td><td><a href='https://arxiv.org/abs/2611.35155'>Error Bounds and Periodic-Point Approximation in Autonomous Echo State Networks</a></td><td>15</td><td>0</td><td>Theory</td><td>echo state network 오차 한계임</td></tr>
<tr><td>901</td><td><a href='https://arxiv.org/abs/2611.35298'>Learning Sparse Finite Element Operators on Graphs</a></td><td>15</td><td>0</td><td>Physics ML</td><td>FEM graph 연산자 학습임</td></tr>
<tr><td>902</td><td><a href='https://arxiv.org/abs/2611.35407'>MoEXViz: Interactive Visualizations of Sparse Mixture-of-Experts</a></td><td>15</td><td>0</td><td>Visualization</td><td>MoE 시각화 도구임</td></tr>
<tr><td>903</td><td><a href='https://arxiv.org/abs/2611.35421'>Explaining Deep EEG Emotion Classifiers with Central Counterfactuals</a></td><td>15</td><td>0</td><td>EEG</td><td>EEG 반사실 설명임</td></tr>
<tr><td>904</td><td><a href='https://arxiv.org/abs/2611.35631'>Beyond Model Capacity: An Empirical Study of PPO for Portfolio Allocation</a></td><td>15</td><td>0</td><td>Finance</td><td>PPO 포트폴리오 실험임</td></tr>
<tr><td>905</td><td><a href='https://arxiv.org/abs/2611.35764'>RebaseKV: Hiding Prefill Latency in Multi-Agent LLMs via Optimistic Cache Alignment</a></td><td>15</td><td>0</td><td>LLM Systems</td><td>multi-agent prefill 캐시 정렬임</td></tr>
<tr><td>906</td><td><a href='https://arxiv.org/abs/2611.35910'>ClockRace: Temporal Graph Prediction from Addressed Time-Referenced Records</a></td><td>15</td><td>0</td><td>Graph</td><td>temporal graph benchmark임</td></tr>
<tr><td>907</td><td><a href='https://arxiv.org/abs/2611.35991'>Structure Meets Attributes: A Sparse Graph Kernel Built from Neighborhood Pairs and Paths</a></td><td>15</td><td>0</td><td>Graph</td><td>graph kernel임</td></tr>
<tr><td>908</td><td><a href='https://arxiv.org/abs/2611.36003'>Bayesian Active Clustering with Oracle Noise</a></td><td>15</td><td>0</td><td>Clustering</td><td>active clustering 잡음 모델임</td></tr>
<tr><td>909</td><td><a href='https://arxiv.org/abs/2611.36063'>pyconformal: Exact and Fast Conformal Prediction for Tabular Data and Time Series</a></td><td>15</td><td>0</td><td>Conformal</td><td>conformal prediction 패키지임</td></tr>
<tr><td>910</td><td><a href='https://arxiv.org/abs/2611.36079'>The Target Betrays the Trigger: Defending Multivariate Time-Series Forecasters Against Backdoor Attacks</a></td><td>15</td><td>0</td><td>Time Series</td><td>시계열 backdoor 방어임</td></tr>
<tr><td>911</td><td><a href='https://arxiv.org/abs/2611.36137'>Beyond Graph Information Bottleneck: Creating Bimodal Edge Score Distributions for GNN Explanation</a></td><td>15</td><td>0</td><td>GNN</td><td>GNN 설명임</td></tr>
<tr><td>912</td><td><a href='https://arxiv.org/abs/2611.36228'>On the Low Rank Theory of Data Shapley: A Kernel Perspective</a></td><td>15</td><td>0</td><td>Data Valuation</td><td>Data Shapley low rank 이론임</td></tr>
<tr><td>913</td><td><a href='https://arxiv.org/abs/2611.36586'>Learning in the Right Directions : Algorithmically Adjusted Rademacher Complexity in Deep Neural Networks</a></td><td>15</td><td>0</td><td>Theory</td><td>Rademacher complexity 이론임</td></tr>
<tr><td>914</td><td><a href='https://arxiv.org/abs/2611.36603'>Sample Efficient Ranking of Language Models Using Pairwise Comparisons</a></td><td>15</td><td>0</td><td>LLM Eval</td><td>쌍비교 LLM 순위임</td></tr>
<tr><td>915</td><td><a href='https://arxiv.org/abs/2611.36663'>Borrowed Models &amp; Synthetic Pre-Training: Efficient Alternatives to Domain-Specific Foundation Models</a></td><td>15</td><td>0</td><td>Science</td><td>빌린 모델과 합성 사전학습임</td></tr>
<tr><td>916</td><td><a href='https://arxiv.org/abs/2611.36726'>Same-Expert Iteration Improves a Translation MoE Where Expert Communication Does Not</a></td><td>15</td><td>0</td><td>NLP</td><td>번역 MoE same-expert 반복임</td></tr>
<tr><td>917</td><td><a href='https://arxiv.org/abs/2611.36740'>Multimodal Scaling Laws for Task &amp; Data-Optimized Models of Visual Cortex</a></td><td>15</td><td>0</td><td>Neuro</td><td>시각 피질 모델 scaling law임</td></tr>
<tr><td>918</td><td><a href='https://arxiv.org/abs/2611.36871'>Confidently Wrong: How False Certainty Shields Against Model Inversion, and a Cheaper Alternative</a></td><td>15</td><td>0</td><td>Privacy</td><td>model inversion 방어임</td></tr>
<tr><td>919</td><td><a href='https://arxiv.org/abs/2611.37132'>OmniCyRisk: Reliability-oriented Multi-Consequence Forecasting of Tropical Cyclone Impacts from Limited and Partially Observed Evidence</a></td><td>15</td><td>0</td><td>Applied ML</td><td>태풍 피해 4종(인구·농경지·건물·경제 손실)을 부분 관측 증거로 함께 예측하는 지역 응용 연구임. 20개 사건으로 검증 범위가 좁음.</td></tr>
<tr><td>920</td><td><a href='https://arxiv.org/abs/2611.37404'>Solving stationary Fokker-Planck equations via adaptive sampling from solution-induced and residual-guided distributions</a></td><td>15</td><td>0</td><td>Scientific ML</td><td>KRnet 기반 stationary Fokker-Planck 풀이에서 solution·residual 분포로 collocation 점을 적응 샘플링함. 2-8차원 PDE 5개 대상의 수치 기법 개선임.</td></tr>
<tr><td>921</td><td><a href='https://arxiv.org/abs/2611.37421'>ISIC - Incremental Clustering Software Based on Stochastic Inexact Nonsmooth Optimization</a></td><td>15</td><td>0</td><td>Clustering</td><td>incremental sum-of-squares clustering에 greedy 시작점과 stochastic inexact bundle 최적화를 붙인 소프트웨어임. 고전 최적화 개선임.</td></tr>
<tr><td>922</td><td><a href='https://arxiv.org/abs/2611.37669'>BRACE: Calibrated Multi-View Tabular Ensembles for Interbank Credit Rating and Graph Anomaly Detection</a></td><td>15</td><td>0</td><td>Finance/Tabular</td><td>은행 간 신용등급·그래프 이상탐지에 tabular foundation prior와 log-score pooling을 결합한 앙상블임. 도메인 특화 engineering임.</td></tr>
<tr><td>923</td><td><a href='https://arxiv.org/abs/2611.35000'>Acoustic Sensitive Language Model Perplexity for Automatic Speech Recognition</a></td><td>15</td><td>0</td><td>Speech/LM</td><td>LM과 acoustic model의 결합을 반영해 H(W|A)를 추정하는 acoustic-sensitive perplexity 지표 제안임. 초록에 실험 결과가 없음.</td></tr>
<tr><td>924</td><td><a href='https://arxiv.org/abs/2611.35153'>Aligning Language Models for Differentially Private Text Generation: A Human-centered Pathway for Better Acceptability and Usability</a></td><td>15</td><td>0</td><td>NLP/Privacy</td><td>DP-BART 디코더를 294명 설문의 인간 선호로 정렬해 DP 텍스트의 수용성을 개선함. 응용 중심이며 로보틱스 무관함.</td></tr>
<tr><td>925</td><td><a href='https://arxiv.org/abs/2611.35249'>Synthetic Longitudinal Case Notes for Human Services: A Free-Text Corpus and Utility-Centered Evaluation</a></td><td>15</td><td>0</td><td>NLP/Data</td><td>개인정보 위험 때문에 공개되지 않는 사회복지 종단 사례 노트의 합성 코퍼스를 만듦. 합성 데이터로 학습한 분류기가 실제 노트에서 상한의 83%에 달하나 도메인 한정임.</td></tr>
<tr><td>926</td><td><a href='https://arxiv.org/abs/2611.35671'>LegalScope: Measuring Exam-to-Case Transfer in LLM Legal Reasoning</a></td><td>15</td><td>0</td><td>NLP/Benchmark</td><td>중국 법률 시험 861문항과 판결 기반 276개 프롬프트로 시험-사례 전이를 평가하는 LegalScope임. 도메인 벤치마크임.</td></tr>
<tr><td>927</td><td><a href='https://arxiv.org/abs/2611.36012'>CHiLLER: Calibrated Human-in-the-Loop Short-Answer Grading with Grounded Feedback</a></td><td>15</td><td>0</td><td>NLP/Education</td><td>calibrated confidence 라우팅으로 불확실한 채점을 교사에게 넘기는 단답 채점 시스템 데모임. 180개 평가의 응용 시스템임.</td></tr>
<tr><td>928</td><td><a href='https://arxiv.org/abs/2611.36170'>SBERT-InterpEVAL: A Semantic Evaluation Framework for Large Language Models in Fine-Grained Mental Health Topic Classification</a></td><td>15</td><td>0</td><td>NLP/Mental Health</td><td>RoBERTa와 Llama-2를 공유 임베딩 공간에서 공정 비교하는 정신건강 주제 분류 평가 틀임. 평가 위주임.</td></tr>
<tr><td>929</td><td><a href='https://arxiv.org/abs/2611.36191'>GPTKB Studio: Building Disambiguated Knowledge Bases from Any Language Model, on Any Topic, On the Fly</a></td><td>15</td><td>0</td><td>NLP/Tools</td><td>LLM에서 지식베이스를 즉석에서 추출·정규화하는 웹 시스템 GPTKB Studio임. 시스템 데모임.</td></tr>
<tr><td>930</td><td><a href='https://arxiv.org/abs/2611.36255'>Investigating the Role of Reasoning Augmentation in Parameter-Efficient Fine-Tuning for Implicit Sentiment Analysis</a></td><td>15</td><td>0</td><td>NLP/Sentiment</td><td>Gemma-7B LoRA에 GPT-4o 추론 rationale을 증강해 암시적 감성 분석을 개선함. 도메인에 따라 소음이 되는 점 외에 새로움이 낮음.</td></tr>
<tr><td>931</td><td><a href='https://arxiv.org/abs/2611.36312'>METC: Multilingual Error Type Classifier for Grammatical Error Correction</a></td><td>15</td><td>0</td><td>NLP/GEC</td><td>언어별 도구 없이 42개 라벨로 문법 오류 유형을 주석하는 다국어 분류기 METC임. 도구 기여임.</td></tr>
<tr><td>932</td><td><a href='https://arxiv.org/abs/2611.36822'>Scout: A Game-Based Framework for Teaching Token, Energy, and Water Awareness in AI-Assisted Programming</a></td><td>15</td><td>0</td><td>Education</td><td>AI 코딩 보조의 토큰/에너지/물 인식을 가르치는 게임 프레임워크임. 로보틱스 무관함</td></tr>
<tr><td>933</td><td><a href='https://arxiv.org/abs/2611.37304'>EEG-Based Biometric verification in Epilepsy: A Baseline Evaluation Across Multiple Stimulus Conditions</a></td><td>15</td><td>0</td><td>Biometrics</td><td>간질 환자 EEG 생체 인증 baseline 평가임. 로보틱스 무관함</td></tr>
<tr><td>934</td><td><a href='https://arxiv.org/abs/2611.37475'>Eye laterality classification from retinal laser Doppler holography images using YOLO</a></td><td>14</td><td>0</td><td>Medical</td><td>망막 영상 laterality 분류로 무관함</td></tr>
<tr><td>935</td><td><a href='https://arxiv.org/abs/2611.37347'>How many prompts, models, and runs? A generalizability theory tutorial for large language model ratings of L2 pragmatic appropriateness</a></td><td>14</td><td>0</td><td>NLP</td><td>L2 화용 평가 LLM 점수의 신뢰도를 generalizability theory로 분석한 튜토리얼</td></tr>
<tr><td>936</td><td><a href='https://arxiv.org/abs/2611.37415'>A linguistic evaluation of transcription errors produced by an automatic speech recognition system</a></td><td>14</td><td>0</td><td>Speech</td><td>ASR 전사 오류의 언어학적 분석. 로봇 무관</td></tr>
<tr><td>937</td><td><a href='https://arxiv.org/abs/2611.37690'>Investigating the effect of spontaneous speech features on by-speaker automatic speech recognition performance</a></td><td>14</td><td>0</td><td>Speech</td><td>자발 발화 특성이 화자별 ASR 성능에 미치는 영향 분석. 로봇 무관</td></tr>
<tr><td>938</td><td><a href='https://arxiv.org/abs/2611.37746'>HistXLS: Cross-Lingual Text Summarization of Historical Documents</a></td><td>14</td><td>0</td><td>NLP</td><td>중세 라틴어 문서의 독일어 요약 LLM 비교. 인문 응용</td></tr>
<tr><td>939</td><td><a href='https://arxiv.org/abs/2611.35183'>Silicon Formalism: Rules, Standards, and Judge AI</a></td><td>14</td><td>0</td><td>Legal AI</td><td>판사 실험을 GPT-5로 재현함. 법 사회과학 연구</td></tr>
<tr><td>940</td><td><a href='https://arxiv.org/abs/2611.35187'>Judge AI: A Case-Study of Large Language Models as Judges</a></td><td>14</td><td>0</td><td>Legal AI</td><td>연방 판사 실험을 GPT-4o로 재현함. 로봇 무관</td></tr>
<tr><td>941</td><td><a href='https://arxiv.org/abs/2611.35608'>Automated Grading of Handwritten Assessments with Multimodal Large Language Models: Methodology and Empirical Evaluation</a></td><td>14</td><td>0</td><td>Multimodal App</td><td>손글씨 답안을 MLLM으로 채점함. 교육 응용</td></tr>
<tr><td>942</td><td><a href='https://arxiv.org/abs/2611.36635'>PromitoLipi: A versatile offline dataset of handwritten Bangla words and paragraphs</a></td><td>12</td><td>0</td><td>CV</td><td>벵골어 필기 데이터셋임. 로봇 무관함</td></tr>
<tr><td>943</td><td><a href='https://arxiv.org/abs/2611.37692'>Neuro-Duo-MIL: A Dual-Branch DINOv3 Framework for Leakage-Aware Alzheimer&#x27;s Disease Classification Using 2D MRI and Clinical Data</a></td><td>12</td><td>0</td><td>Medical</td><td>알츠하이머 분류 응용임</td></tr>
<tr><td>944</td><td><a href='https://arxiv.org/abs/2611.37768'>Staged Contrastive Pretraining of Heterogeneous Pathology Cohorts: Aligning H&amp;E with IHC, Transcriptomics, and Proteomics</a></td><td>12</td><td>0</td><td>Medical</td><td>병리 대조 사전학습 응용임</td></tr>
<tr><td>945</td><td><a href='https://arxiv.org/abs/2611.37871'>Evaluating the Diagnostic Contribution of Learned Myocardial Motion Beyond Volumetric Indices in Cine MRI</a></td><td>12</td><td>0</td><td>Medical</td><td>심근 운동 진단 평가임</td></tr>
<tr><td>946</td><td><a href='https://arxiv.org/abs/2611.37877'>EchoMERIT: Unifying Clinical Experience, Tool Correction, and Deterministic Verification for Echocardiography Agents</a></td><td>12</td><td>0</td><td>Medical</td><td>심초음파 agent 응용임</td></tr>
<tr><td>947</td><td><a href='https://arxiv.org/abs/2611.37901'>Structure-Constrained Optimal Transport for Pulmonary Vessel Point Cloud Registration in Longitudinal Chest CT</a></td><td>12</td><td>0</td><td>Medical</td><td>폐 혈관 point cloud 정합임</td></tr>
<tr><td>948</td><td><a href='https://arxiv.org/abs/2611.35202'>An Edge-Computing Reference Architecture for Real-Time Structural Health Monitoring: Design and Validation on Three In-Service Bridges</a></td><td>12</td><td>0</td><td>Infra</td><td>구조물 모니터링 edge 구조임</td></tr>
<tr><td>949</td><td><a href='https://arxiv.org/abs/2611.35471'>Interpretable Compound Flood Forecasting with Evidence-Graded Explanations</a></td><td>12</td><td>0</td><td>Climate</td><td>홍수 예측 설명임</td></tr>
<tr><td>950</td><td><a href='https://arxiv.org/abs/2611.35486'>Graph Representation Learning and Its Applications to Integer-valued Parameter Estimation in Linear Models</a></td><td>12</td><td>0</td><td>Signal</td><td>그래프 표현 정수 추정임</td></tr>
<tr><td>951</td><td><a href='https://arxiv.org/abs/2611.36076'>RULix: A Synthetically Pretrained Foundation Model for Remaining Useful Life Prediction</a></td><td>12</td><td>0</td><td>Industrial</td><td>잔여 수명 예측 모델임</td></tr>
<tr><td>952</td><td><a href='https://arxiv.org/abs/2611.36333'>On approximation and estimation of Schrödinger potentials in a low-dimensional data model</a></td><td>12</td><td>0</td><td>Theory</td><td>Schrodinger potential 근사 이론임</td></tr>
<tr><td>953</td><td><a href='https://arxiv.org/abs/2611.36432'>Designing Nature Processing Units: Physical Computing Devices</a></td><td>12</td><td>0</td><td>Physical Computing</td><td>수동 물리 계산 장치 설계임</td></tr>
<tr><td>954</td><td><a href='https://arxiv.org/abs/2611.36639'>What Survives Composition? A Survey of Hyperbolic Neural Networks, Dynamics, and Evidence</a></td><td>12</td><td>0</td><td>Survey</td><td>hyperbolic 신경망 survey임</td></tr>
<tr><td>955</td><td><a href='https://arxiv.org/abs/2611.37081'>Explainable AI for Olympic Medal Prediction: A Two-Level Framework for Temporal Generalization and Sport-Specific Advantage</a></td><td>12</td><td>0</td><td>Tabular/XAI</td><td>올림픽 메달 수를 2단계 모델과 SHAP으로 예측·해석한 사례 연구임. 기존 기법의 적용에 그침.</td></tr>
<tr><td>956</td><td><a href='https://arxiv.org/abs/2611.37181'>Zero-Shot versus Fine-Tuned Transformers for Sentence-Level Media Bias Detection</a></td><td>12</td><td>0</td><td>NLP</td><td>미디어 편향 문장 분류에서 zero-shot NLI와 QLoRA fine-tuning을 비교한 벤치마크성 연구임. 새로운 원리 없음.</td></tr>
<tr><td>957</td><td><a href='https://arxiv.org/abs/2611.35127'>Spectral Boundary Failures in Voiceless Obstruents Across Modern Neural TTS Architectures</a></td><td>12</td><td>0</td><td>Speech/TTS</td><td>8개 TTS에서 무성 마찰음·파열음의 CV·VC 경계 음향 편차를 분석한 진단 연구임. 음성 도메인 한정이며 방법 기여 없음.</td></tr>
<tr><td>958</td><td><a href='https://arxiv.org/abs/2611.35227'>&quot;Please Reach Out&quot;: Evaluating LLM Referrals to Professional Support After Mental Health Disclosures</a></td><td>12</td><td>0</td><td>NLP/Safety</td><td>정신건강 고백에 대한 LLM의 전문가 연계 권유를 840개 프롬프트로 평가한 데이터셋임. 평가 위주이며 로보틱스 무관함.</td></tr>
<tr><td>959</td><td><a href='https://arxiv.org/abs/2611.35646'>Tone Generation in an Unsupported Language: Evaluating English-to-Limbum Translation with NLLB-200</a></td><td>12</td><td>0</td><td>NLP/Low-resource</td><td>NLLB-200을 Limbum으로 fine-tuning해 성조 표기 정확도를 분석함. 데이터 인코딩 문제 발견이 실용적이나 로보틱스 무관함.</td></tr>
<tr><td>960</td><td><a href='https://arxiv.org/abs/2611.35810'>Detecting Churn Intent in Customer Chatbots: Typed Decision Models Compared with Language Models and Trained Classifiers</a></td><td>12</td><td>0</td><td>NLP/Application</td><td>고객 챗봇 이탈 의도 탐지에서 typed decision model 16종과 LLM·분류기를 비교한 평가임. 방법 기여 없음.</td></tr>
<tr><td>961</td><td><a href='https://arxiv.org/abs/2611.36104'>Prominence and Boundary Strength Modulation in Speech Synthesis</a></td><td>12</td><td>0</td><td>Speech/TTS</td><td>FastSpeech2에서 prominence와 boundary strength 운율 제어 전략을 프랑스어로 비교함. 소규모 비교 연구임.</td></tr>
<tr><td>962</td><td><a href='https://arxiv.org/abs/2611.35373'>Customer Segmentation and Purchase Prediction Using Explainable AI</a></td><td>12</td><td>0</td><td>ML Application</td><td>시뮬레이션 고객 데이터로 군집이 예측을 개선하는지 평가함. 로봇 무관</td></tr>
<tr><td>963</td><td><a href='https://arxiv.org/abs/2611.35492'>AI writing on social media is associated with greater engagement and productivity</a></td><td>12</td><td>0</td><td>Social</td><td>LinkedIn AI 글쓰기와 참여도의 상관 분석. 로봇 무관</td></tr>
<tr><td>964</td><td><a href='https://arxiv.org/abs/2611.37167'>&quot;Not Used Elsewhere&quot; Is Not &quot;Unused&quot; in a Lean Formalization of the Riemann Hypothesis: Reverse Lookup Against the Compiled Index, Based on Eduinformatics</a></td><td>12</td><td>0</td><td>Misc</td><td>리만 가설 Lean 증명의 미사용 선언 판별 사례 분석임. 로보틱스 무관함</td></tr>
<tr><td>965</td><td><a href='https://arxiv.org/abs/2611.34981'>Temporary Adaptation with Partial Feedback for Long-Term Value Prediction in Live Streaming</a></td><td>10</td><td>0</td><td>Recsys</td><td>라이브 방송 추천 가치 예측임</td></tr>
<tr><td>966</td><td><a href='https://arxiv.org/abs/2611.34989'>ERA5-Derived Data and Resources for Generative Modeling of 2-m Air Temperature over South Asia</a></td><td>10</td><td>0</td><td>Climate</td><td>기온 데이터셋임</td></tr>
<tr><td>967</td><td><a href='https://arxiv.org/abs/2611.35049'>Absolute or squared shortfalls, or a likelihood? Fitting criteria for value-based sorting compared on small reference sets</a></td><td>10</td><td>0</td><td>MCDA</td><td>UTADIS fitting 기준 비교임</td></tr>
<tr><td>968</td><td><a href='https://arxiv.org/abs/2611.35133'>Hit Expansion via Localized Exploration of Synthesizable Chemical Space</a></td><td>10</td><td>0</td><td>Chemistry</td><td>약물 합성 공간 탐색임</td></tr>
<tr><td>969</td><td><a href='https://arxiv.org/abs/2611.35304'>Reward-Guided Survival Data Generation</a></td><td>10</td><td>0</td><td>Tabular</td><td>생존 데이터 생성임</td></tr>
<tr><td>970</td><td><a href='https://arxiv.org/abs/2611.35357'>Data-Augmented State-Space Modelling for Fertiliser-Aware Decision Support in Precision Agricultural Automation</a></td><td>10</td><td>0</td><td>Agri</td><td>비료 N2O 예측임</td></tr>
<tr><td>971</td><td><a href='https://arxiv.org/abs/2611.35607'>Don&#x27;t Handcraft, Learn: Generalizable Monitor Functions for Adaptive Mesh Movement via Variational Information Bottleneck</a></td><td>10</td><td>0</td><td>PDE</td><td>mesh 이동 monitor 학습임</td></tr>
<tr><td>972</td><td><a href='https://arxiv.org/abs/2611.35619'>MARO: Multi-Agent Retrieval-Augmented Question Answering over Korean Policy Reports and Its Protocol-Sensitive Evaluation</a></td><td>10</td><td>0</td><td>NLP</td><td>한국어 정책 보고서 RAG임</td></tr>
<tr><td>973</td><td><a href='https://arxiv.org/abs/2611.36138'>Variational Mode Decomposition as Weighted Fuzzy $c$-Means</a></td><td>10</td><td>0</td><td>Signal</td><td>VMD fuzzy c-means 해석임</td></tr>
<tr><td>974</td><td><a href='https://arxiv.org/abs/2611.36383'>DAMi: RL Fine-Tuning of the MiAD Crystal Diffusion Model</a></td><td>10</td><td>0</td><td>Materials</td><td>결정 diffusion RL fine-tuning임</td></tr>
<tr><td>975</td><td><a href='https://arxiv.org/abs/2611.36441'>CEFIRA: Modular Correlation-Aware Ensemble for VNF Performance Forecasting in Computing Continuum</a></td><td>10</td><td>0</td><td>Network</td><td>VNF 성능 예측임</td></tr>
<tr><td>976</td><td><a href='https://arxiv.org/abs/2611.36486'>Token-Level Diagnostics for Name-Bias Audits in Late-Interaction Retrieval</a></td><td>10</td><td>0</td><td>NLP</td><td>검색 이름 편향 감사임</td></tr>
<tr><td>977</td><td><a href='https://arxiv.org/abs/2611.36493'>Jevidence: Evidence for System One Model Decisions</a></td><td>10</td><td>0</td><td>NLP</td><td>System One 모델 근거임</td></tr>
<tr><td>978</td><td><a href='https://arxiv.org/abs/2611.35185'>What Is in a WER? Reproducible Evaluation of Whisper for Sudanese Arabic</a></td><td>10</td><td>0</td><td>Speech/ASR</td><td>수단 아랍어 Whisper 평가에서 정규화가 WER에 미치는 영향을 재현 가능하게 점검함. 평가 방법론 수준임.</td></tr>
<tr><td>979</td><td><a href='https://arxiv.org/abs/2611.35679'>On Applications of Natural Language Processing and Artificial Intelligence in Intelligent Tutoring Systems</a></td><td>10</td><td>0</td><td>NLP/Education</td><td>지능형 튜터링 시스템에 대한 박사학위 논문 요약임. 교육 응용이며 새 원리가 뚜렷하지 않음.</td></tr>
<tr><td>980</td><td><a href='https://arxiv.org/abs/2611.37478'>A Scopus-Based Scoping Review of Semantic Web Technologies for Transport Decarbonisation</a></td><td>10</td><td>0</td><td>Review</td><td>교통 탈탄소화를 위한 semantic web 문헌 리뷰임. 로보틱스 무관함</td></tr>
<tr><td>981</td><td><a href='https://arxiv.org/abs/2611.35118'>Shot-budgeted Gibbs objective function-based training for QAOA as a sampler</a></td><td>8</td><td>0</td><td>Quantum</td><td>QAOA 학습임</td></tr>
<tr><td>982</td><td><a href='https://arxiv.org/abs/2611.35545'>EnzDecomp: Disentangling background reactivity from active-site selectivity in enzyme screens</a></td><td>8</td><td>0</td><td>Bio</td><td>효소 반응 분해임</td></tr>
<tr><td>983</td><td><a href='https://arxiv.org/abs/2611.35567'>GEM-x: Exploration-driven Materials Discovery using Gaussian Mixtures and Ensemble Learning</a></td><td>8</td><td>0</td><td>Materials</td><td>재료 발견 생성임</td></tr>
<tr><td>984</td><td><a href='https://arxiv.org/abs/2611.35652'>Attribution-Based Compensation Is Incentive-Incompatible for LLMs</a></td><td>8</td><td>0</td><td>Econ</td><td>귀속 보상 인센티브 이론임</td></tr>
<tr><td>985</td><td><a href='https://arxiv.org/abs/2611.36185'>Effects of Structural Reward Shaping on Biophysical Properties in RL-Trained Plasmid Generators</a></td><td>8</td><td>0</td><td>Bio</td><td>플라스미드 생성 reward shaping임</td></tr>
<tr><td>986</td><td><a href='https://arxiv.org/abs/2611.36611'>Iris Content Guard: Conversation Review at Scale</a></td><td>8</td><td>0</td><td>NLP</td><td>대화 검토 분류기임</td></tr>
<tr><td>987</td><td><a href='https://arxiv.org/abs/2611.36708'>Revive What Pays: Evidence-Weighted Net-Gain Revival for Mini-Batch k-Means</a></td><td>8</td><td>0</td><td>Clustering</td><td>mini-batch k-means 부활 규칙임</td></tr>
<tr><td>988</td><td><a href='https://arxiv.org/abs/2611.36758'>Compressing Collections of Trees with Decision Equivalence</a></td><td>8</td><td>0</td><td>ML</td><td>decision tree 압축임</td></tr>
<tr><td>989</td><td><a href='https://arxiv.org/abs/2611.36759'>Benchmarking EEG Foundation Models for Decoding Alzheimer&#x27;s Disease-Relevant Neural Dynamics</a></td><td>8</td><td>0</td><td>Medical</td><td>EEG foundation 벤치마킹임</td></tr>
<tr><td>990</td><td><a href='https://arxiv.org/abs/2611.36782'>Label Geometry and Certified Kernel Subset Refitting</a></td><td>8</td><td>0</td><td>Theory</td><td>kernel subset refitting 이론임</td></tr>
<tr><td>991</td><td><a href='https://arxiv.org/abs/2611.36810'>ESFM: Reconstructing Unbalanced Dynamics via Reduction and Extended-Space Flow Matching</a></td><td>8</td><td>0</td><td>Bio</td><td>unbalanced flow matching임</td></tr>
<tr><td>992</td><td><a href='https://arxiv.org/abs/2611.36924'>Direction-Adaptive Haar Framelets on Graphs</a></td><td>8</td><td>0</td><td>Graph</td><td>그래프 Haar framelet임</td></tr>
<tr><td>993</td><td><a href='https://arxiv.org/abs/2611.34956'>Explanations from ChatGPT: Targeted Task Improvements but No Generalized Gains in Metacognitive Abilities for Intermediate Language Learners</a></td><td>8</td><td>0</td><td>NLP/Education</td><td>설명형 ChatGPT 피드백이 EFL 학습자 메타인지에 주는 영향을 50명으로 본 준실험임. 일반화된 이득 없음이라는 부정 결과이며 AI 연구 기여가 작음.</td></tr>
<tr><td>994</td><td><a href='https://arxiv.org/abs/2611.36007'>Avatar-Based Conversational AI Assistants in Engineering Education: Towards Process Automation in Chemical Engineering</a></td><td>8</td><td>0</td><td>Education</td><td>화학공학 교육의 아바타 대화 AI 효과 연구. 로봇 무관</td></tr>
<tr><td>995</td><td><a href='https://arxiv.org/abs/2611.35576'>A New Generalised Three-Dimensional Failure Criterion for In-Situ Stress Conditions</a></td><td>5</td><td>0</td><td>Geo</td><td>암석 파괴 기준임</td></tr>
<tr><td>996</td><td><a href='https://arxiv.org/abs/2611.35969'>Towards an environmental balance for nature</a></td><td>5</td><td>0</td><td>Environment</td><td>환경 균형 논의임</td></tr>
<tr><td>997</td><td><a href='https://arxiv.org/abs/2611.36648'>The Label Is Not the Disease: Recognition Delay in Diagnosis Codes and Its Cost to EHR Case Finding</a></td><td>5</td><td>0</td><td>Medical</td><td>진단 코드 지연 문제임</td></tr>
<tr><td>998</td><td><a href='https://arxiv.org/abs/2611.36884'>HINT-AD: Hierarchical and Interpretable Transformer for Speech-Based Alzheimer&#x27;s Disease Staging and Marker Discovery</a></td><td>5</td><td>0</td><td>Medical</td><td>음성 알츠하이머 단계 분류임</td></tr>
</tbody></table>

</details>
