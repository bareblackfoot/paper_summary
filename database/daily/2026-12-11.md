# 오늘의 arXiv Top 15: 2026-12-11 (금)

> 대상: cs.CV, cs.LG, cs.RO, cs.CL, cs.AI 의 **New submissions 전수 평가**

**신규 논문 수: 전체 538편 → 중복 제거 후 538편 (이번 평가 대상 538편)**

| 카테고리 | New submissions |
|---|---|
| cs.CV | 186 |
| cs.LG | 116 |
| cs.RO | 83 |
| cs.CL | 64 |
| cs.AI | 89 |

---

## Top 15

### 1. Visual State-Attention Stagnation for Detecting and Escaping VLA Failures (76점)

[arXiv](https://arxiv.org/abs/2612.16143) · [PDF](https://arxiv.org/pdf/2612.16143) · [alphaXiv](https://www.alphaxiv.org/abs/2612.16143) · [프로젝트 페이지](https://hyeonbeomchoi.github.io/projects/vsas/)

- **저자**: Hyeonbeom Choi, Daechul Ahn, Taewook Kang, Jonghyun Choi
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 74점
- **읽은 원문**: PDF 전문

> VLA가 같은 동작을 되풀이하다 실패할 때 policy 내부의 visual state와 action attention이 함께 거의 변하지 않는다는 점을 찾아, 추가 학습 없이 실패 탐지와 탈출에 씀. RoboCasa365에서 π0.5의 실패 탐지 AUROC가 학습 기반 baseline보다 17.9퍼센트포인트 높음.

**무슨 문제인가**

VLA는 팔이 물체에 막히거나 거의 움직이지 않는 동작을 낸 뒤, 거의 같은 관측에서 같은 동작을 반복하다 실행 시간을 다 쓰고 실패하는 경우가 많음. 대부분의 VLA는 현재 관측과 지시문만 보고 이전 시도를 참고하지 않으므로 이 반복에서 스스로 빠져나오지 못함. 기존 실패 탐지·복구 방법은 VLM 같은 보조 모델, 실패 label이 붙은 데이터, 또는 결정마다 여러 번의 policy forward pass가 필요함. 그래서 배포 시점의 policy에 그대로 붙여 쓰기 어려움.

**어떻게 푸나**

VSAS(Visual State-Attention Stagnation)는 vision encoder 출력(visual state)과 action token이 visual token에 주는 attention 분포가 결정 사이에서 함께 거의 변하지 않는 상태를 가리킴. 매 결정에서 두 신호를 각자의 EMA(지수이동평균)와 비교해 변화량을 잼. visual state는 token별 cosine distance의 평균으로, attention은 total variation distance로 잼. 두 변화량을 성공 rollout 50개에서 추정한 경험적 CDF로 백분위로 바꾸고, 두 변화량이 모두 작을 때만 값이 커지도록 두 백분위를 곱으로 묶어 결정별 stagnation score를 만듦. 실패 탐지기는 이 score를 CUSUM(누적합 검정)으로 쌓고, 성공 rollout만으로 conformal calibration한 threshold를 넘으면 경보를 냄. AVS(Amplified Visual State)는 현재 visual state와 EMA의 차이를 직전 결정의 stagnation score에 비례하는 gain으로 더해 고정된 policy의 나머지 층에 넣음. 정체가 풀려 attention이 움직이면 score가 내려가 증폭도 약해지며, 두 방법 모두 결정당 forward pass 한 번으로 동작함.

**결과**

- LIBERO-ID(시뮬레이션 조작 benchmark LIBERO의 4개 suite, policy당 6,000 episode)에서 정책 4개 모두 실패 탐지 AUROC가 98.8% 이상임. π0.5 기준 VSAS 기반 탐지기는 99.4%이고, 실패 데이터로 학습한 SAFE-LSTM은 93.3%, 여러 번 sampling하는 STAC는 90.2%임.
- 실패가 더 많은 RoboCasa365 Atomic-Seen split(대규모 시뮬레이션 benchmark의 단일 동작 과제 묶음)에서 AUROC가 π0.5 95.5% 대 SAFE-MLP 77.6%, GR00T N1.5 87.4% 대 77.0%임.
- AVS를 붙이면 LIBERO-ID 평균 성공률이 정책 4개에서 1.5~2.1퍼센트포인트 오름. π0.5는 96.7%에서 98.4%로 올라 추가 학습이 필요한 AFIL(98.4%)과 같음. 교란을 넣은 LIBERO-Plus Long suite 2,519개 변형에서는 π0.5가 79.1%에서 81.1%로 오름.
- 실제 UR10e 로봇의 tabletop 과제 4개(과제당 24회)에서 GR00T N1.7의 평균 성공률이 49.0%에서 65.6%로 오르고, 4개 과제 모두 오름.

**한계**

시뮬레이션에서 AVS의 이득은 2퍼센트포인트 안팎이고, 실로봇은 GR00T N1.7 하나와 과제 4개만 시험함. 증폭을 매 결정 켜면 π0.5 성공률이 84.9%로 11.8퍼센트포인트 내려가므로 효과가 stagnation gate의 정확도에 기댐. 장면이 계속 바뀌면서 잘못된 동작을 하는 실패처럼 정체를 동반하지 않는 실패를 잡는지는 본문에서 보이지 않음.

**누리랩 연구와의 연결**

- 보조 모델이나 실패 label 없이 policy 내부 신호만으로 실패를 탐지하고 test-time에 바로 개입하는 사례임. failure detection/recovery 연구에서 학습 없는 baseline으로 비교할 수 있음.
- attention 이동이 행동 변화를 따라간다는 분석(Fig. 3)은 VLA가 어디를 볼지 조절하는 active perception 방식의 개입을 설계할 때 근거가 됨.

*대표 그림: 측정 결과가 아니라 VSAS가 생기는 과정을 그린 개념도임. 위쪽은 팔이 막히거나 거의 안 움직여 연속 프레임이 거의 같은 두 예시이고, 아래쪽은 visual state, attention heatmap, action chunk가 t-1과 t에서 거의 같아 같은 동작이 되풀이되는 과정을 보여 줌.*

---

### 2. Think Like Doctor Strange: Marginalizing over Imagined Futures in Latent World-Action Models (76점)

[arXiv](https://arxiv.org/abs/2612.16972) · [PDF](https://arxiv.org/pdf/2612.16972) · [alphaXiv](https://www.alphaxiv.org/abs/2612.16972)

- **저자**: Jiayi Zhou, Zuntao Liu, Xiuying Wang, Sifeng Shang, Chenyu Lin, Kaiyang Zhou
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> video world model이 미래를 여러 개 상상하게 하고, 각 미래에서 뽑은 latent action 중 서로 가장 가까운 것을 골라 행동을 만드는 latent world-action model MIRAI를 제안함. CALVIN ABC→D에서 미래 1개만 쓸 때 3.73이던 평균 연속 완료 과제 수가 미래 10개를 쓰면 4.34로 오름.

**무슨 문제인가**

world-action model(WAM: 미래 영상을 예측하고 그 예측을 바탕으로 로봇 행동을 만드는 모델)은 대부분 미래를 하나만 샘플링해 행동을 정함. 이 미래 예측이 틀리면 오류가 그대로 다음 action chunk로 넘어감. 또 action label이 붙은 demonstration으로 사전학습해야 해서 데이터를 늘리기 어려움. label 없는 영상에서 latent action을 배우는 기존 방법은 latent action model과 정책이 서로 다른 latent space를 써서, pseudo-label 생성과 정렬 단계를 따로 거쳐야 함.

**어떻게 푸나**

MIRAI(Marginalizing over Imagined Futures with Latent Actions)는 Wan2.2 video world model과 latent action model(LAM)을 같은 VAE latent space에 둠. LAM은 두 시점의 latent에서 행동을 추정하는 inverse dynamics model(IDM)과, 그 행동으로 다음 latent를 복원하는 forward dynamics model(FDM)로 이뤄짐. Stage 1에서는 Open X-Embodiment 로봇 영상과 Ego4D 사람 영상 약 1,400시간으로, action label 없이 video DiT와 LAM을 함께 학습함. 이때 IDM은 17프레임 클립의 처음과 끝 latent를 받아 4개 token으로 된 이산 latent action(codebook 크기 16)을 출력함. Stage 2에서는 LAM을 고정하고, video world model을 fine-tuning하면서 새 action head를 demonstration으로 학습함. action head는 현재 관측·상상한 미래 클립·latent action을 받아 16 step action chunk를 냄. 추론 때는 world model이 미래 N개를 상상하고 고정된 IDM이 각 미래의 latent action을 뽑음. 다른 latent action들과의 거리 합이 가장 작은 하나(medoid)를 Minimum Bayes Risk(MBR) decoding으로 고르고, 그 미래와 latent action으로 행동을 만듦.

**결과**

- 같은 학습 checkpoint로 CALVIN ABC→D(환경 A·B·C에서 학습하고 처음 보는 환경 D에서 언어 지시 과제 5개를 연달아 수행)를 평가함. 평균 연속 완료 과제 수가 미래 1개일 때 3.73, 3개일 때 4.20, 10개일 때 4.34임. 미래 10개 중 하나를 무작위로 고르면 3.46에 그쳐, 여러 개를 뽑는 것만으로는 부족하고 선택 규칙이 필요함을 보임.
- LIBERO(시뮬레이션 조작 과제 suite 4개, 과제당 50회)의 평균 성공률이 98.8%임. LaWAM 98.6%, LingBot-VA 98.5%, π0.5 96.9%와 차이가 0.2~1.9퍼센트포인트로 작음.
- LIBERO-Plus(LIBERO에 카메라 시점·배경·조명·언어 등 7가지 교란을 더한 benchmark)에서 추가 학습 없이 전체 성공률 79.3%로, 다음 순위 HiMem-WAM 76.0%보다 높음. 미래 1개 대비 10개를 쓰면 전체 1.6퍼센트포인트, 배경 교란에서 6.1퍼센트포인트 오름.
- 실제 AgileX PiPER 팔로 과제 6개를 과제당 20회 평가함. 평균 성공률이 85.0%로 π0.5 82.5%, Fast-WAM 70.0%보다 높음. 장기 과제 3개(시리얼 붓기, 서랍에서 초콜릿 꺼내기, 숟가락 옮기기)에서 π0.5보다 5~10퍼센트포인트 높음.

**한계**

미래를 여러 개 상상하는 만큼 추론이 느려짐: action chunk 하나에 미래 1개는 0.85초, 5개는 2.7초, 10개는 5.1초가 걸림. 미래 개수와 선택 규칙의 효과를 분리한 실험은 CALVIN에서만 했고, 원래 LIBERO와 실로봇에서는 미래 개수를 바꾼 비교가 없음. LIBERO-Plus 배경 교란 성공률은 57.9%로 다른 방법보다 낮고, 본문에 코드 공개 주소는 없음.

**누리랩 연구와의 연결**

- 상상한 미래 여러 개가 서로 얼마나 일치하는지로 행동을 고르는 방식은 test-time optimization과 world model 기반 planning에 바로 적용할 수 있음. medoid까지의 거리 합(MBR risk)이 크면 예측이 불확실하다는 신호이므로, failure detection 지표로 쓸 수 있는지 검증해 볼 만함.
- action label 없는 영상으로 world model과 latent action을 같은 latent space에서 학습하는 구조라, VLA·WAM 사전학습에서 pseudo-label 단계를 없애는 비교 대상으로 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 MIRAI의 두 단계 학습 구조를 그린 그림임. 위쪽 Stage 1은 label 없는 영상을 고정된 Wan VAE로 latent로 바꾼 뒤 Wan DiT·IDM·FDM을 함께 학습하는 흐름임. 아래쪽 Stage 2는 IDM을 고정하고 Wan DiT와 action head를 action label 있는 영상으로 학습하는 흐름임.*

---

### 3. Real-Time VLAs with World Model Foresight (74점)

[arXiv](https://arxiv.org/abs/2612.17132) · [PDF](https://arxiv.org/pdf/2612.17132) · [alphaXiv](https://www.alphaxiv.org/abs/2612.17132) · [프로젝트 페이지](https://wm4vla.github.io) · [코드](https://github.com/ky-ji/WM4VLA)

- **저자**: Kangye Ji, Lei Bai, Huanan Liu, Ye Li, Hanyun Cui, Liuyang Song, Chenglei Wu, Hongbo Zhang 외 2명
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 70점
- **읽은 원문**: PDF 전문

> 비동기 VLA가 추론하는 동안 장면이 바뀌어 낡은 화면으로 계획하는 문제를, world model이 다음 chunk 시작 시점의 화면을 먼저 예측해 VLA에 넣는 방식으로 줄임. 실제 Franka 로봇의 컨베이어 공 집기 성공률이 RTC의 52%에서 62%로 오름.

**무슨 문제인가**

VLA는 action chunk 하나를 만드는 데 100ms 안팎이 걸려서, 동기 실행에서는 로봇이 추론마다 멈춤. 비동기 실행은 이전 chunk를 실행하면서 다음 chunk를 추론해 멈춤을 없애지만, 다음 chunk는 추론을 시작할 때의 화면으로 계획됨. 그 chunk가 실행될 때는 로봇과 물체가 이미 움직였으므로 관측과 실행 사이에 시차가 생김(observation-execution misalignment). RTC(Real-Time Chunking)나 VLASH 같은 기존 방법은 이미 확정된 action이나 로봇 state를 보정할 뿐 VLA가 보는 화면은 그대로 둠.

**어떻게 푸나**

WM4VLA는 VLA 추론 앞에 world model 예측 단계를 둠. 다음 chunk가 t 시점에 시작한다면, t-h 시점의 RGB 화면과 그 사이에 실행될 확정 action h개를 world model에 넣어 t 시점의 화면을 바로 예측함. 로봇은 이 두 단계가 도는 동안 확정 action을 계속 실행하고, VLA는 예측 화면과 보정된 로봇 state로 다음 chunk를 계획함. world model 지연이 길수록 예측해야 할 horizon h도 길어지므로, 예측은 정확하면서 빨라야 함. 이를 위해 Cosmos-Predict2.5-2B를 바탕으로 중간 frame 없이 목표 시점 화면 하나만 만드는 horizon-conditioned world model을 학습함. horizon은 AdaLN(adaptive layer normalization) 경로로, 확정 action은 masked token열로 cross-attention에 넣어 한 모델이 여러 horizon을 처리함. 이어 classifier-free guidance 제거, DMD2 증류로 1 step 생성, 경량 VAE, 전체 graph compile 등을 합침. 그 결과 RTX 4090에서 예측 지연이 4.18초에서 31.3ms로 줄어듦. WM4VLA+는 VLA를 예측 화면으로 추가 학습한 변형임.

**결과**

- Meta-World MT50(시뮬레이션 조작 과제 50개 모음)에서 VLA(π0.5)를 고정하고 입력 화면만 바꿈. 지연 1~4 step 평균 성공률이 낡은 화면 47.56%, 예측 화면 55.91%, 실제 미래 화면 60.53%임. 낡은 화면과 실제 미래 화면 사이 성공률 차이의 64.4%를 예측 화면이 회복함.
- VLA를 고정한 비교에서 WM4VLA는 지연 4가지 모두에서 평균 성공률 1위임. 지연 4 step에서 52.82%이고 RTC는 48.16%임. VLA를 추가 학습한 WM4VLA+는 지연 1~4 평균 63.17%로, 같은 π0.5 기반 F2F-AP의 58.92%보다 높음.
- Kinetix(2D 물리 제어 과제 모음) 12개 환경에서 policy 지연 8 step, world model 지연 1 step일 때 해결률이 68.3%임. 같은 고정 policy의 Naive Async는 약 36%임.
- 실제 Franka Research 3에서 움직이는 컨베이어 위 테니스공을 집어 그릇에 넣는 과제를 방법별 50회 시험함. 성공률은 WM4VLA 62%, RTC 52%, Sync 46%, Naive Async 40%임. 성공 시 평균 완료 시간은 18.04초로 RTC의 19.72초보다 짧음.

**한계**

실로봇 실험은 컨베이어 집기 과제 1개, 방법당 50회뿐임. world model은 벤치마크와 로봇마다 해당 데이터로 다시 post-training해야 하고, 실로봇용은 demonstration 200개로 학습함. 입력이 한 장의 화면이라 따로 움직이는 물체의 속도를 직접 보지 못하고, horizon이 길수록 예측 오차가 커지며 VLA와 world model을 함께 올리는 GPU 메모리 부담도 있음.

**누리랩 연구와의 연결**

- world model을 planning이 아니라 VLA 입력 화면을 실행 시점에 맞추는 용도로 쓴 사례임. test-time에 world model 예측을 policy 앞단에 붙이는 연구의 지연 예산(31.3ms 수준) 기준으로 쓸 수 있음.
- 확정 action과 horizon을 조건으로 한 장의 미래 화면을 바로 예측하는 구조는, 실행 중 예측 화면과 실제 화면을 비교하는 failure detection에 그대로 재사용할 수 있음.

*대표 그림: 측정 결과가 아니라 세 실행 방식의 시간 구조를 그린 개념도임. 동기 추론은 VLA 추론 동안 궤적이 끊기고(Stall), 비동기 추론은 관측 시점 화면과 실행 시점 화면의 공 위치가 어긋나며(Misalign), WM4VLA는 world model이 실행 시점 화면을 먼저 만들어 VLA에 넘기는 흐름을 보임.*

---

### 4. The Answer Lies Within: Inferring Hidden Physics from a World Model's Own Jacobian (74점)

[arXiv](https://arxiv.org/abs/2612.16033) · [PDF](https://arxiv.org/pdf/2612.16033) · [alphaXiv](https://www.alphaxiv.org/abs/2612.16033)

- **저자**: Chenxu Zhang, Yirui Yuan, Chenyang Zheng, Wolin Liang, Chen Li, Zhanpeng Jin, Yang Gao
- **분야**: World Model · robotics relevance 8/10 · 1차 스크리닝 70점
- **읽은 원문**: PDF 전문

> 새 환경의 질량·마찰처럼 이미지로 안 보이는 물리량을, world model 자신의 Jacobian으로 몇 번의 상호작용에서 closed-form 계산으로 추정해 예측 조건으로 넣음. 시뮬레이션 과제 4개에서 상호작용 4번만으로 평균 planning 성공률 60.5%를 얻어 가장 강한 baseline보다 9.6퍼센트포인트 높음.

**무슨 문제인가**

latent world model은 행동 결과를 예측해 planning을 하지만, 새 환경에서는 감쇠·질량·마찰 같은 숨은 물리량을 이미지 한 장으로 알 수 없어 예측이 틀어짐. 기존 적응 방법은 상호작용 기록을 별도 context encoder로 요약하거나, test time에 모델 가중치나 환경 latent를 반복 최적화로 고침. 저자들은 이런 방법이 성공률은 올려도 현재 환경의 증거를 제대로 쓰는지는 보장하지 못한다고 봄. 그래서 새 환경의 world model에 빠진 것이 운동 법칙인지 환경 조건인지를 먼저 묻고, 조건이라면 모델 스스로 그 값을 찾을 수 있는지를 다룸.

**어떻게 푸나**

먼저 Reacher(관절 2개 팔, 관절 감쇠만 다른 환경)에서 학습된 predictor를 분석함. 가중치를 고정하고 환경 조건 입력만 맞춰도 가중치 전체를 다시 맞춘 것과 비슷하게 예측 오차가 줄어서, 모델에 빠진 것은 법칙이 아니라 조건이라고 결론 냄. 이를 바탕으로 JaCA(Jacobian Context Aggregation)를 제안함. JaCA는 LeWM(픽셀에서 바로 학습하는 JEPA 계열 latent world model, JEPA: 관측을 latent로 바꿔 latent끼리 예측하는 구조)에 저차원 환경 조건 c를 입력으로 붙임. 새 환경에서 상호작용 K번을 관측하면 각 상호작용의 예측 잔차를, c0에서 구한 Jacobian(c가 바뀔 때 예측이 바뀌는 정도)으로 c에 대한 선형 제약식으로 바꿈. 이 제약들을 Gaussian prior와 합쳐 closed-form으로 풀어 조건 추정값과 정밀도 행렬을 얻고, 그 추정값을 비선형 predictor 전체에 넣어 rollout과 planning에 씀. 학습 때는 support 집합에서 이 closed-form 계산으로 조건을 추정하고 query 집합의 예측 오차로 학습하며, gradient가 추정 과정을 통과하므로 Jacobian 자체가 식별에 맞게 다듬어짐. 물리량 라벨이나 별도 context encoder는 쓰지 않음.

**결과**

- 과제 4개(Reacher: 관절 감쇠, Two-Puck: 공 질량·반발·마찰, PushT: T자 블록 밀기의 무게중심·마찰, PointMaze: 미로 이동의 질량·감쇠) 평균 planning 성공률은 상호작용 2번에서 58.2%, 4번에서 60.5%임. 가장 강한 baseline PhysiCalWorld(상호작용을 context encoder로 물리 descriptor로 바꾸는 방법)보다 각각 7.9, 9.6퍼센트포인트 높음.
- Reacher 성공률은 상호작용 4번에서 98.0%로 PhysiCalWorld 81.3%보다 높고, 참 물리량을 직접 넣은 모델 97.0%와 비슷함. 상호작용 4번만으로, 참 물리량을 넣었을 때 얻는 5단계 예측 오차 감소분의 96.6%를 회복함.
- 같은 환경의 support를 쓸 때가 다른 환경의 support를 잘못 넣을 때보다 4개 과제 통합 성공률이 9.8퍼센트포인트 높음(p = 0.003). 성능 향상이 현재 환경의 증거에서 온다는 근거임.
- PhysiCalWorld 저자가 공개한 benchmark에서도 Reacher 성공률 100%로 PhysiCalWorld 92.0%보다 높음. 같은 benchmark의 PushT에서는 50.7% 대 62.7%로 낮음.

**한계**

실험은 저차원 물리량만 바뀌는 시뮬레이션 과제뿐이고 실로봇 결과는 없음. PushT에서는 상호작용 2번과 4번 모두 PhysiCalWorld보다 성공률이 낮고(42.7% 대 46.0%, 40.7% 대 49.0%), 짧은 support에 접촉 상황이 거의 없어 접촉 관련 조건이 추정되지 않음. 방법은 calibration과 query가 같은 고정 조건을 공유하고 c0 근처에서 선형 근사가 맞는다는 가정에 기댐.

**누리랩 연구와의 연결**

- world model이 예측을 벗어난 잔차를 자신의 Jacobian으로 환경 조건 수정으로 바꾸는 구조는, 실행 중 예측 오차를 원인으로 해석하는 failure diagnosis와 test-time adaptation 연구에 바로 쓸 수 있음.
- 상호작용마다 어느 물리량 방향의 정보를 주는지 Jacobian으로 재는 실험은, 물리량 식별을 위한 active perception이나 탐색 행동 선택 연구로 이어짐.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 겉모습이 같은 팔 이미지를 latent space로 encode하고, 단계 k가 늘 때마다 예측과 실제 latent의 오차를 Jacobian으로 읽어 숨은 물리량에 대한 belief 타원에 더함. 위로 갈수록 belief가 좁아지고 추정값이 참값에 가까워지는 모습을 그림.*

---

### 5. MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos (72점)

[arXiv](https://arxiv.org/abs/2612.16918) · [PDF](https://arxiv.org/pdf/2612.16918) · [alphaXiv](https://www.alphaxiv.org/abs/2612.16918) · [프로젝트 페이지](https://weiyu0726.github.io/midivla/)

- **저자**: Weiyu Zhao, Haozhe Xie, Shuo Yang, Sizhe Zhao, Huan Wang, Shuigen Wang, Qinglin Liu, Chenyang Wang 외 2명
- **분야**: VLA · robotics relevance 10/10 · 1차 스크리닝 72점
- **학회**: IEEE 학술지 계열 양식 (추정) · 근거: IEEE 2단 양식, 15쪽
- **읽은 원문**: PDF 전문

> 행동 label 없는 사람 영상에서 latent action을 뽑을 때, 여러 해상도로 나눈 token 중 가장 거친 첫 단계에만 행동 정보가 모이게 학습시켜 겉모습 정보가 섞이는 문제를 줄임. EgoDex(사람이 손으로 조작하는 장면을 1인칭으로 찍은 영상 dataset) 영상으로 사전학습한 VLA의 SimplerEnv 평균 성공률이 LAPA의 52.1%에서 64.6%로 오름.

**무슨 문제인가**

VLA 학습에는 teleoperation으로 모은 로봇 궤적이 많이 필요하고, 이 데이터는 비싸고 로봇 기종에 묶여 있음. LAPA, UniVLA 같은 기존 방법은 영상 두 장면 사이의 변화를 이산 token(latent action)으로 압축해 행동 label 대신 씀. 이 token은 다음 장면을 픽셀 단위로 다시 그리도록 학습되므로, 시점·배경·조명 같은 겉모습 변화까지 함께 담음(appearance leakage). 손 keypoint나 optical flow 같은 외부 신호로 이를 막는 방법은 별도 추정기나 로봇 행동 label에 기대게 됨.

**어떻게 푸나**

MiDiVLA는 두 장면의 변화를 3단계 해상도(3x3, 4x4, 5x5)의 token으로 차례로 양자화하는 multi-scale VQ(vector quantization) dynamics model을 씀. 각 단계는 앞 단계가 남긴 잔차만 담으므로, 첫 단계 token은 3x3으로 가장 작고 앞 단계가 없으므로, 정보가 가장 많이 압축되는 bottleneck이 됨. 학습 중에 첫 단계 feature에 noise를 섞고, 이때 decoder가 이전 장면을 그대로 내놓도록 하는 degeneration loss를 줌. 그러면 장면 변화를 만드는 정보가 첫 단계에 모이고, 나머지 단계는 겉모습 세부를 맡게 됨. 또 연속된 두 변화의 첫 단계 embedding을 더한 값으로 두 단계 뒤 장면을 예측하게 하는 temporal composition branch를 둠. 학습이 끝나면 영상의 각 변화에 첫 단계 token 9개만 pseudo-label로 붙이고, VLA가 이미지와 언어 지시로 이 token을 예측하도록 사전학습함. 마지막으로 소량의 로봇 궤적으로 실제 행동을 내는 action head를 붙여 fine-tuning함.

**결과**

- LARY(사람·로봇 영상 120만 개 이상에서 latent action의 행동 분류와 로봇 행동 회귀를 재는 benchmark)에서 EgoDex로 학습한 모델의 평균 분류 정확도가 51.08%임. 같은 계열 baseline 중 가장 높은 villa-X는 23.85%, LAPA는 19.13%임. 로봇 영상 분류 split에서는 55.45%로, 대형 visual backbone을 쓴 LAPA-DINOv2의 34.19%보다 높음.
- SimplerEnv(실제 조작 환경을 재현한 WidowX 시뮬레이션 과제 4개)에서 EgoDex로 사전학습했을 때 평균 성공률이 64.6%임. 같은 backbone을 쓴 LAPA는 52.1%, UniVLA는 57.3%임. BridgeData V2(WidowX 로봇 demonstration dataset)로 사전학습하면 59.4%로, 로봇 상태와 실제 행동 label을 쓰는 villa-X의 58.3%와 비슷함.
- 실제 Franka 로봇 과제 4개(당근을 접시에 놓기, 상자 넘어뜨리기, 컵 쌓기, 과일 고르기)에서 평균 성공률이 LAPA의 38.7%에서 61.7%로 오름. UniVLA는 그림 1 기준 약 49%임. 과제마다 fine-tuning 궤적은 100개임.

**한계**

LARY의 사람 영상 분류 split에서는 대형 visual backbone을 쓴 방법이 여전히 높음(64.19% 대 46.71%). 첫 단계에 행동이 모인다는 근거는 noise를 넣은 뒤 예측이 이전 장면으로 돌아가는 정도(SSIM: 두 이미지의 구조 유사도)와 정성 예시이고, 3단계 구조 하나에서만 확인됨. 실로봇 실험은 Franka 한 기종에서 과제 4개이며, 코드 공개 여부는 본문에서 확인 불가함.

**누리랩 연구와의 연결**

- 사람 영상으로 VLA를 사전학습하는 방법 중, 외부 추정기 없이 학습 목표만으로 행동과 겉모습을 나눈 사례임. VLA 사전학습 연구에서 LAPA, UniVLA와 함께 latent action baseline으로 쓸 수 있음.
- 첫 단계 token만 바꿔 끼우면 다른 장면에서도 같은 팔 움직임이 나오는 성질은, world model에서 행동만 바꾼 counterfactual 장면을 만드는 데 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 개념도에 요약 막대그래프를 붙인 그림임. 왼쪽 아래 초록 상자는 한 해상도 token이 겉모습까지 담는 기존 방식이고, 그 오른쪽 주황 상자는 3단계 token 중 첫 단계만 행동 token으로 쓰는 MiDiVLA임. 오른쪽 막대는 LARY, SimplerEnv, 실로봇 성공률에서 LAPA, UniVLA, MiDiVLA를 비교함(실로봇 0.39, 0.49, 0.62).*

---

### 6. Diagnose Before You Distill: Few-Step World-Action Models Without Training (72점)

[arXiv](https://arxiv.org/abs/2612.17052) · [PDF](https://arxiv.org/pdf/2612.17052) · [alphaXiv](https://www.alphaxiv.org/abs/2612.17052)

- **저자**: Zihan Su
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 68점
- **읽은 원문**: PDF 전문

> World-action model(WAM)의 denoising step을 1로 줄일 때 생기는 성능 손실을 원인 3가지로 나누고, 추가 학습 없이 고치는 방법을 제시함. 고친 LingBot-VA는 randomized scene 성공률 88.6%로 distillation 모델 Flash-WAM보다 4.6퍼센트포인트 높음.

**무슨 문제인가**

WAM(world-action model)은 미래 관측을 예측하면서 로봇 행동을 만드는 모델이며, 반복 denoising 때문에 추론이 느림. 그래서 최근 연구는 distillation이나 consistency training으로 1-step 모델을 따로 학습함. 그런데 step을 그냥 줄였을 때의 손실은 연구마다 다르게 보고됨. 같은 Fast-WAM의 step 수를 10에서 2로 줄였을 때, 한 연구는 1.4퍼센트포인트, 다른 연구는 7.7퍼센트포인트 하락을 보고함. 이 손실이 few-step sampling 자체의 한계인지, 추론 과정의 고칠 수 있는 오류인지는 확인된 적이 없음.

**어떻게 푸나**

먼저 WAM 4개(LingBot-VA, Motus, X-WAM, Fast-WAM)의 step 수만 줄여 같은 과제·seed·지시문으로 짝지은 closed-loop 평가를 함. 손실이 큰 1-step 설정에서 통제 실험으로 실패 원인 3가지를 찾음. 첫째, LingBot-VA는 1-step 영상 예측을 action denoiser에 noise label 0(깨끗한 영상)으로 넘김. 1-step flow matching 출력은 표본이 아니라 조건부 평균에 가까우므로 입력과 label이 어긋남. 이를 re-noise-and-label로 고침: 1-step 영상에 새 noise를 σ=0.625만큼 섞고 label도 0.625로 넘김. 둘째, 1-step 영상 생성에 classifier-free guidance(CFG, 조건 있는 예측과 없는 예측의 차이를 키워 섞는 기법)를 강하게 걸면 평균에서 벗어남. 이 경우 guidance를 끔. 셋째, 순수 noise 지점(σ=1)에서 velocity가 잘못 보정돼 1-step action에 초기 noise가 남음. 이 경우 시작 timestep을 1000에서 992처럼 학습이 된 근처 값으로 옮김. 세 교정 모두 추가 학습과 추가 network 호출이 없음.

**결과**

- RoboTwin 2.0(양팔 조작 시뮬레이션 benchmark)의 48개 과제에서 평가함. 이 benchmark는 배경과 물체를 고정한 clean scene과 무작위로 바꾼 randomized scene 두 설정이 있음. 48개 과제에서 denoiser당 2 step으로 줄여도 WAM 4개의 평균 성공률 하락은 최대 2.9퍼센트포인트임. LIBERO(시뮬레이션 조작 과제 모음)에서는 1-step 설정도 하락이 최대 1.4퍼센트포인트임.
- LingBot-VA의 1-step 영상 설정에서 re-noise-and-label을 쓰면 randomized scene 20개 과제 성공률이 80.5%에서 91.1%로 오름. 원래 설정은 93.6%이며, 손실의 81%를 되찾음. LingBot-VA의 1-step 영상에 guidance를 끄면 clean scene 성공률이 69.8%에서 92.4%로 오름.
- Fast-WAM의 1-step action에서 시작 timestep을 992로 옮기면 clean scene 성공률이 68.4%에서 92.2%로 오름. 10-step 설정은 93.4%임.
- randomized scene 48개 과제의 1-step 비교에서 고친 LingBot-VA는 88.6%, distillation 모델 Flash-WAM은 84.0%임. Flash-WAM에 re-noise-and-label을 쓰면 88.2%로 오름. Fast-WAM은 distillation 모델 RealtimeWAM이 91.7%로 교정판 89.1%보다 높음.

**한계**

모든 실험이 시뮬레이션이며, 실패 원인은 주로 RoboTwin 2.0에서 드러남. re-noise-and-label은 주로 LingBot-VA 계열에서 검증됐고, 1-step 영상 손실이 없는 다른 WAM 2개(OpenWAM-α, LD4WAM)에서는 측정 가능한 이득이 없음. X-WAM과 Motus의 1-step 손실(6.0, 5.8퍼센트포인트)은 원인을 찾지 못했고, randomized scene에서 1-step 영상 입력과 noise label의 어긋남이 왜 더 커지는지도 설명하지 못함.

**누리랩 연구와의 연결**

- WAM을 쓰는 VLA나 world model 기반 policy를 실시간으로 돌릴 때, distillation 전에 step 감소와 세 가지 교정을 먼저 baseline으로 둘 근거가 됨.
- 성능 저하를 원인별로 나누고 통제 개입으로 확인하는 절차는 world model 기반 policy의 failure diagnosis 연구에서 실험 설계 참고 자료로 쓸 수 있음.

*대표 그림: LingBot-VA의 1-step 영상 전달 방식을 보여 주는 그림임. 위쪽은 왼쪽에 4-step 예측 두 장, 오른쪽에 흐릿한 1-step 예측을 두고, label 0으로 넘기는 방식과 re-noise-and-label을 비교함. 아래쪽은 같은 seed의 한 episode에서 원래 방식은 1,200 step 제한에 걸려 실패하고 교정 방식은 578 step에 성공하는 장면을 보여 줌.*

---

### 7. GeoAlign-WAM: A 4D World Action Model for Generalizable and Robust Robot Manipulation Using Video Foundation Prior (70점)

[arXiv](https://arxiv.org/abs/2612.16256) · [PDF](https://arxiv.org/pdf/2612.16256) · [alphaXiv](https://www.alphaxiv.org/abs/2612.16256) · [프로젝트 페이지](https://lzrbit.github.io/GeoAlign-WAM/)

- **저자**: Zirui Li, Yujie Yan, Zhi Hou, Runjia Tan, Lei Yang, Yangang Ren, Ziwei Liu, Chen Lv
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 68점
- **학회**: CoRL 양식 (추정) · 근거: 1단 구성, 초록 아래 'Keywords:' 줄
- **읽은 원문**: PDF 전문

> video foundation model 기반 world action model에 로봇 base 좌표계 pointmap 입력과, 예측한 미래 latent에서 읽은 행동을 policy 행동과 맞추는 정렬 loss를 더함. 대상이 가려진 LIBERO-Occ에서 평균 성공률을 Fast WAM의 71.2%에서 83.1%로 올림.

**무슨 문제인가**

world action model(WAM)은 video foundation model을 가져와 미래 영상 예측과 행동 예측을 함께 학습하는 policy임. 미래 예측 목표가 RGB 영상에만 걸려 있으면 이미지와 로봇 작업 공간 사이의 관계는 따로 학습되지 않음. 픽셀 하나는 카메라에서 나가는 광선 방향만 정하고 깊이는 정하지 않지만, end-effector 명령은 로봇 좌표계의 3D 위치를 알아야 함. 저자는 이 차이 때문에 시점 변화나 가림처럼 필요한 행동은 같은데 이미지만 바뀌는 조건에서 성능이 내려간다고 봄.

**어떻게 푸나**

GeoAlign-WAM은 Fast WAM(미래 영상 예측을 학습 때만 쓰고 배포 때는 빼는 WAM)의 Wan2.2-5B video backbone과 action expert 구조를 그대로 씀. 입력은 main 카메라와 wrist 카메라의 RGB, 그리고 depth를 로봇 base 좌표 XYZ로 바꾼 pixel 단위 pointmap임. RGB와 pointmap을 같은 고정 VAE로 따로 encoding한 뒤 latent를 가로 방향으로 이어 붙여 한 장의 영상처럼 다룸. 학습 때 video backbone은 미래 RGB와 미래 XYZ latent를 flow matching으로 생성하고, action expert는 현재 관측과 언어 지시만 보고 32-step action chunk를 생성함. 작은 CNN이 예측된 미래 latent에서 보조 action chunk를 읽어 내고, 이것과 action expert 출력의 차이를 양쪽으로 gradient가 흐르는 대칭 L2 loss로 줄임. attention mask가 action 쪽이 미래 token을 못 보게 막으므로, 배포 때는 미래 생성 branch와 CNN을 떼고 현재 관측에서 10번의 Euler update로 행동을 만듦.

**결과**

- LIBERO-Occ(LIBERO 4개 suite에서 3인칭 카메라와 대상 물체 사이에 다른 물체를 놓아 가린 benchmark)에서 평균 성공률이 Fast WAM의 71.2%에서 83.1%로 오름. 4개 suite 모두에서 오르고, 두 방법 모두 main과 wrist 카메라를 씀.
- LIBERO-Plus(카메라 시점, 로봇 초기 자세, 언어, 조명, 배경, 센서 noise, 물체 배치를 바꾼 10,030개 변형 과제) 전체 평균이 Fast WAM의 50.0%에서 81.0%로 오름. 카메라 시점 변화에서는 16.4%에서 79.4%로 오름. 다만 π0.5(84.6%)와 Cosmos Policy(82.4%)보다는 낮고, Goal suite 조명 변화에서는 63.1%로 Fast WAM의 75.3%보다 낮음.
- 정렬 loss만 뺀 모델(pointmap 입력과 미래 XYZ 예측은 유지)은 LIBERO-Plus 75.1%, LIBERO-Occ 76.3%임. 전체 모델보다 각각 5.9, 6.8퍼센트포인트 낮음. 가림과 변형이 없는 LIBERO에서는 전체 GeoAlign-WAM 평균이 97.4%로 Fast WAM의 97.6%와 비슷함.
- 실로봇 과제 3개의 평균 성공률은 84.0%이고 Fast WAM보다 13.3퍼센트포인트 높음. 과제당 demonstration 50개로 학습하고 25회씩 평가함. 과제 내용과 로봇 기종은 본문에서 확인 불가함.

**한계**

pointmap을 만들려면 배포 때도 metric depth와 calibration된 camera-to-base 변환이 필요하고, 그 처리 시간이 지연에 더해짐. RGB만 쓴 같은 조건 비교는 Fast WAM 하나이고, 미래 XYZ loss만 뺀 ablation 결과는 본문에서 확인 불가함. fusion 방식 비교에서 latent를 가로로 이어 붙이는 방식 외의 방식은 변형 없는 LIBERO에서도 73.1~81.3%에 그쳐, 차이의 원인이 layout인지 학습 설정인지 가리기 어려움.

**누리랩 연구와의 연결**

- world model의 미래 예측을 test-time 상상이 아니라 학습 때 행동을 규제하는 데만 쓰는 구조임. world model 기반 VLA 학습에서 배포 비용 없이 미래 예측을 활용하는 방법의 비교 대상으로 쓸 수 있음.
- 로봇 좌표계 pointmap을 video latent에 붙이는 방식은 object-centric 3D 표현을 video prior와 결합할 때 시험해 볼 수 있음. LIBERO-Occ 결과는 가림을 다루는 active perception 연구의 baseline이 됨.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림으로, 왼쪽은 미래 RGB 영상만 예측하는 기존 pixel 수준 WAM임. 오른쪽 GeoAlign-WAM은 미래 RGB와 XYZ를 함께 예측하고 보조 CNN 행동을 action expert 행동과 맞추며, 점선은 학습 때만 쓰는 경로임.*

---

### 8. PhysCoder: Monocular Video-to-Simulation via Agentic Algorithm Discovery (70점)

[arXiv](https://arxiv.org/abs/2612.16566) · [PDF](https://arxiv.org/pdf/2612.16566) · [alphaXiv](https://www.alphaxiv.org/abs/2612.16566) · [프로젝트 페이지](https://davidfox-66.github.io/PhysCoder) · [코드](https://github.com/davidfox-66/PhysCoder)

- **저자**: David Fox, Kevin Qinghong Lin, Raul Santos-Rodriguez, Mauro Comi, Philip Torr, Mengyue Yang
- **분야**: Embodied AI · robotics relevance 8/10 · 1차 스크리닝 68점
- **읽은 원문**: PDF 전문

> 단안 영상을 물리 시뮬레이션으로 바꿀 때, coding agent가 장면 값을 직접 정하지 않고 그 값을 계산하는 재구성 알고리즘을 영상마다 고쳐 쓰게 함. 합성 영상 100개에서 물체 위치 오차 중앙값(물체 크기 단위)이 손으로 짠 초기 알고리즘의 1.72에서 0.99로 42% 줄어듦.

**무슨 문제인가**

영상 하나로 시뮬레이션을 만들려면 물체 형상, 자세, 카메라, 질량이나 마찰 같은 보이지 않는 물리 값을 함께 추정해야 함. 손으로 짠 파이프라인은 수치 최적화로 값을 정밀하게 맞추지만, 추정 순서와 설정이 미리 정해져 있어 영상마다 다른 가림이나 카메라 움직임에 맞춰 바뀌지 못함. 반대로 VLM 기반 agent는 영상마다 다르게 대응하지만 장면 숫자를 언어 모델이 직접 제안하므로 정밀도가 낮음. 이 둘의 장점을 같이 얻는 방법이 없었음.

**어떻게 푸나**

PhysCoder는 영상과 미리 뽑은 저수준 특징(물체·바닥의 mask와 mesh, 프레임별 depth map과 카메라 추정값)을 입력으로 받음. 재구성 알고리즘은 수치 method를 node로 하는 계산 graph(실제로는 Python 프로그램)로 표현됨. method 라이브러리는 바닥 평면 맞추기, 물체 크기·자세 추정, 미분 가능 렌더러로 하는 전체 정밀화, 충돌 형상, 중력과 축척, 동역학 맞추기로 구성됨. 동역학 단계는 CMA-ES(gradient 없이 쓰는 진화 전략 최적화)로 초기 상태와 재질 값을 시뮬레이션 결과에 맞춤. 손으로 짠 초기 알고리즘 A0을 먼저 한 번 돌린 뒤, coding agent가 계획, 편집, 실행을 반복하며 hyperparameter를 바꾸거나 method를 새로 씀. 평가기는 결과를 시뮬레이션하고 렌더링해 물체별·프레임별 mask IoU(겹친 영역 비율), 중심 거리, depth 오차를 돌려주고, 이를 평균한 점수 e로 제출물을 고름. memory는 바뀌지 않은 node의 출력을 재사용함. agent가 장면 값을 직접 써넣는 것은 규칙으로 막고, 모든 값은 특징에 맞춘 method에서만 나오게 함. 출력은 30분 세션 안에서 점수가 가장 높은 시뮬레이션 장면과 카메라임.

**결과**

- 평가는 CLEVRER(단순 물체 연쇄 충돌), Physion++(질량·마찰·반발 계수가 움직임으로만 드러나는 장면), PhysInOne(실제 같은 일상 물체 장면)에서 고른 합성 강체 영상 100개로 함. 위치 RMSE 중앙값(물체 크기 단위)은 PhysCoder 0.99, A0 1.72, 영상만 보고 장면을 직접 쓰는 agent 2.60임. mask IoU는 각각 0.62, 0.44, 0.22임.
- 영상별로 보면 PhysCoder가 A0보다 위치 오차를 줄인 영상은 100개 중 74개이고, mask IoU를 높인 영상은 97개임. 점수 e는 2D mask로 매기므로 위치 오차가 오히려 나빠진 영상도 22개 있음.
- PhysInOne 34개 영상 ablation에서 method 라이브러리를 빼고 agent가 모든 method를 직접 쓰게 하면 위치 RMSE가 3.11로 가장 나쁨. 장면 값을 직접 쓰게 하면 2.04로, PhysCoder의 1.10보다 높음. 공통 목표 점수에 닿는 시간도 장면 값을 직접 쓰는 설정이 23.4분으로, PhysCoder의 8.9분보다 김.
- 정답 depth·mask·mesh를 입력으로 주면 PhysCoder의 위치 RMSE 중앙값이 0.99에서 0.35로 내려감. 오차의 상당 부분이 탐색이 아니라 입력 특징 추정에서 나온다는 뜻임.

**한계**

평가는 합성 강체 영상만으로 했고 실제 영상, 관절 물체, 변형 물체는 다루지 않음. 점수 e는 화면상 일치만 재므로 물리 값이 맞거나 유일하게 정해진다는 보장이 없음. 앞단 모델이 놓친 물체는 복원할 수 없음. 성능은 쓰는 coding agent, 초기 알고리즘, 라이브러리, 계산 예산에 기대며 agent를 바꿨을 때의 결과는 보이지 않음.

**누리랩 연구와의 연결**

- 일상 영상에서 시뮬레이션 장면을 만들어 robot policy를 평가하거나 학습하는 real-to-sim 도구로 쓸 수 있음. 물체별 mesh와 자세, 재질 값을 가진 장면이라 object-centric 표현과 world model 학습 데이터로 이어짐.
- 렌더링 결과와 관측을 물체별·프레임별로 비교해 어느 단계가 틀렸는지 찾는 feedback 구조는 failure diagnosis와 test-time optimization 연구에 그대로 가져올 수 있음.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 왼쪽 입력 특징(frame, mask, depth, mesh, camera)이 가운데 알고리즘 graph로 들어감. agent가 memory를 읽고 계획, 편집, 실행을 반복하며, 평가기가 물체별 IoU와 중심 거리를 돌려주는 흐름을 보임.*

---

### 9. Learning Latent Skills for Hierarchical World Models (70점)

[arXiv](https://arxiv.org/abs/2612.16244) · [PDF](https://arxiv.org/pdf/2612.16244) · [alphaXiv](https://www.alphaxiv.org/abs/2612.16244) · [프로젝트 페이지](https://latent-skills-hwm.github.io)

- **저자**: Muyang Lyu, Tianqiu Zhang, Fang Fang, Si Wu
- **분야**: World Model · robotics relevance 7/10 · 1차 스크리닝 68점
- **읽은 원문**: PDF 전문

> 행동 라벨 없는 영상과 과제 지시문으로 latent skill과 그 구간 경계를 함께 배우고, 이를 latent action world model에 얹어 지시문에서 영상까지 생성하는 계층 world model WISH를 만듦. 학습에 쓰지 않은 LIBERO 네 suite에서 skill을 중간 목표로 쓴 policy의 평균 성공률이 87.7%로, 다른 방법 중 가장 높은 74.8%보다 높음.

**무슨 문제인가**

영상에서 행동 라벨 없이 뽑는 latent action은 한 frame에서 다음 frame으로의 짧은 변화만 담음. 반면 과제 지시문은 여러 동작을 거쳐야 이루는 긴 목표를 말하므로, 둘 사이를 잇는 중간 단위인 skill이 필요함. 기존 skill 학습은 대부분 실제 행동 라벨이 있는 궤적을 압축하거나, 라벨 없이 움직임만으로 skill을 찾은 뒤 나중에 언어 예측기를 붙임. 그래서 언어와 동역학 양쪽에 함께 맞춰진 skill을 라벨 없는 영상에서 바로 배우는 방법은 비어 있었음.

**어떻게 푸나**

먼저 고정된 기존 latent action world model인 DiLA로 16-frame 영상 조각에서 frame 간 latent action 15개를 뽑음. 아래에서 위로 가는 경로인 oracle encoder는 latent action 열 전체를 양방향 Transformer로 보고 step마다 skill feature를 냄. 위에서 아래로 가는 경로인 high-level policy는 지시문(FLAN-T5)과 지금까지의 관측(DINOv2)만 보고 같은 feature를 예측함. 두 경로의 feature는 크기 10의 공유 codebook에서 가장 가까운 code를 고르고, 연속 residual을 더해 skill이 됨. 같은 code가 이어지는 구간이 하나의 skill segment가 되므로, 경계 예측기 없이 길이가 다른 구간이 나옴. 공유 low-level policy는 skill과 32차원으로 압축한 관측을 받아 latent action을 복원함. 두 경로의 code 분포와 feature에는 서로 가까워지도록 정렬 loss를 줌. 생성할 때는 지시문과 첫 frame에서 high-level policy가 skill을, low-level policy가 latent action을 내고 DiLA가 다음 frame을 만들어 다시 입력으로 넣음.

**결과**

- Human2Robot(같은 과제를 하는 사람 영상과 로봇 영상의 쌍 데이터) 110쌍에서 사람 영상의 skill을 로봇 첫 frame에 적용해 로봇 영상을 생성함. 실제 로봇 영상과의 FVD(영상 분포 거리, 낮을수록 좋음)가 WISH 210.07, 지시문 영상에서 latent skill을 배우는 가장 가까운 기존 방법 HiLAM 302.42, DiLA latent action을 그대로 옮긴 경우 252.01임.
- RT-1, BridgeData V2, Human2Robot의 1,643개 과제 묶음에서 지시문만으로 영상을 생성함. 마지막 정답 frame과의 Best-Goal LPIPS(지각적 이미지 거리)가 WISH 0.252, HiLAM 0.270임. skill 없이 latent action만 예측하는 policy는 0.254로 차이가 작음.
- 학습에 쓰지 않은 LIBERO(시뮬레이션 조작 과제 모음)의 Goal, Spatial, Object, Long suite에서 각 skill 표현을 downstream 계층 policy의 중간 목표로 씀. 평균 성공률은 WISH 87.7%, BooST 74.8%, HiLAM 74.7%, 실제 행동으로 skill을 배운 ablation 78.0%임.
- Object suite에서 차이가 가장 큼: WISH 88.7%, HiLAM 51.3%, BooST 63.1%임.

**한계**

실로봇 실험이 없고, 생성 영상 평가는 LPIPS 같은 영상 유사도로만 했으며 일부 비교의 차이는 작음. 저자는 데이터셋 안의 몸체 형태가 비슷해야 하고, 카메라 움직임이 latent action에 섞이면 skill 학습이 방해된다고 밝힘. 데이터셋마다 복원 loss와 정렬 loss의 비율을 다시 맞춰야 할 수 있음. 본문에서 코드 공개 여부는 확인 불가임.

**누리랩 연구와의 연결**

- 행동 라벨 없는 사람·로봇 영상에서 지시문에 맞춘 skill 단위를 뽑으므로, skill chaining과 long-horizon planning에서 world model을 skill 단위로 rollout하는 실험의 출발점으로 쓸 수 있음.
- skill code를 바꿔 끼우면 생성 영상의 행동이 바뀌므로, world model 안에서 "다른 skill을 골랐다면" 같은 counterfactual rollout을 만들고 failure recovery 후보를 비교하는 데 이어짐.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 왼쪽은 oracle encoder와 high-level policy가 code와 residual로 된 latent skill을 내고 low-level policy가 latent action을 복원하는 구조임. 오른쪽은 고정된 inverse dynamics model과 forward dynamics model로 latent action을 뽑고 다음 frame을 예측하는 과정임.*

---

### 10. GeoRefiner: Geometry-Conditioned Plug-and-Play Action Refinement for Vision-Language-Action Models (68점)

[arXiv](https://arxiv.org/abs/2612.16438) · [PDF](https://arxiv.org/pdf/2612.16438) · [alphaXiv](https://www.alphaxiv.org/abs/2612.16438) · [코드](https://github.com/chenhaijier/GeoRefiner)

- **저자**: Haijier Chen, Shoujian Zhang, Xiaoquan Sun, Bo Chen, Ziyi Ding, Jiahui Chen, Jiarun Zhu, Huanzhang Hu 외 3명
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 68점
- **읽은 원문**: PDF 전문

> 고정된 VLA가 낸 행동 뒤에 붙어서 3D 기하 정보로 행동을 조금씩 고치는 별도 모듈 GeoRefiner를 제안함. MimicGen 정밀 조작 과제 4개에서 base VLA 3종의 평균 성공률을 13.8퍼센트포인트 올림.

**무슨 문제인가**

VLA의 시각 backbone은 2D 이미지-텍스트로 사전학습돼서 3D 구조와 기하 관계를 따로 배우지 않음. 그래서 물체 색·크기, 배경, 조명이 바뀌면 목표 위치를 잘못 잡고, 삽입·조립처럼 작은 위치 오차로 실패하는 과제에 약함. depth나 point cloud를 넣는 기존 geometry-aware VLA는 기하 모듈을 backbone 안에 끼워 넣음. 이 때문에 다른 VLA에 쓰려면 fusion 구조를 다시 설계하고 다시 학습해야 함.

**어떻게 푸나**

GeoRefiner는 base VLA를 고치거나 다시 학습하지 않고, base VLA가 낸 action chunk(nominal action)를 입력받아 고친 action chunk를 내보냄. 먼저 benchmark adapter가 각 benchmark와 로봇의 action·state를 end-effector 기준 7차원(이동 3, 회전 3, gripper 1) 공통 형식으로 바꿈. 다음으로 encoder가 global·wrist 두 시점 RGB를 DINOv2로 인코딩해 geometry token을 만듦. QFormer(학습되는 query로 필요한 영역을 뽑는 attention 모듈)는 언어 지시를 조건으로 과제 관련 영역 token을 만듦. nominal action의 속도·가속도·gripper 전환은 trajectory token이 됨. refiner는 trajectory token을 query로 기하 정보에 cross-attention하고, timestep·차원마다 gate γ와 크기 상한이 있는 residual ΔA를 냄. 최종 행동은 nominal action에 γ⊙ΔA를 더한 값임. 학습은 3단계임: depth·영역 heatmap 보조 supervision으로 기하 encoder 사전학습, 전체 학습, 새 환경에서는 adapter MLP만 fine-tuning함. 2단계의 nominal action은 expert 행동에 무작위 오차를 넣은 합성 데이터와 실제 base VLA 예측을 함께 씀.

**결과**

- MimicGen(접촉이 많은 정밀 조작 과제 모음)의 Coffee, Stack Three, Three-Piece Assembly, Square 4개 과제 평균 성공률이 π0.5 기준 36.3%에서 54.5%로 오름. 이 benchmark의 최고 기존 방법인 WMPO 기준으로는 47.1%에서 56.7%로 오름.
- COLOSSEUM(물체·배경·조명 등 9가지 외형 변화를 주는 조작 benchmark)의 평균 성공률이 BridgeVLA 기준 65.8%에서 73.3%로 오름. π0.5는 55.6%에서 64.3%, FastWAM은 50.3%에서 61.5%로 오름.
- 2단계 학습에서 빠진 LIBERO-Plus(카메라·초기 상태·언어·조명 등 7가지 변화를 주는 LIBERO 확장판)에서 adapter 0.9M parameter만 100개 궤적으로 fine-tuning함. 학습에 전혀 쓰지 않은 OpenVLA-OFT의 평균 성공률이 69.7%에서 79.8%로 오름.
- 실로봇은 Franka와 AgileX Piper에서 과제 5개를 π0.5로만 시험함. 과제·조건당 50회씩 시험했고 Figure 1은 Franka와 Piper에서 π0.5 대비 향상을 각각 +22%, +25%로 표기함.

**한계**

모든 표가 base VLA 단독과 GeoRefiner를 붙인 경우만 비교하고, 3D-MIX 같은 다른 geometry-aware 모듈이나 후보 행동 선택 방법과는 비교하지 않음. 2단계 학습에 같은 benchmark에서 모은 base VLA 예측을 쓰므로, 처음 보는 환경과 VLA에서는 adapter fine-tuning 없이 평균 4.3퍼센트포인트만 오름. 추론 지연은 보고하지 않았고, 저자도 의도가 틀린 행동이나 계획 오류는 고치지 못한다고 밝힘.

**누리랩 연구와의 연결**

- VLA를 고정한 채 추론 시점에 행동만 고치는 test-time action correction 사례임. gate가 고칠지 말지를 timestep마다 정하므로, failure detection 신호와 묶어 오류가 예상될 때만 보정하는 recovery 연구의 비교 대상이 됨.
- LIBERO-Plus의 OpenVLA-OFT ablation에서 영역 token을 빼면 평균 이득이 10.1에서 3.2퍼센트포인트로 내려감. 과제 관련 물체 영역을 따로 표현하는 object-centric 표현이 정밀 manipulation 보정에 필요하다는 근거로 쓸 수 있음.

*대표 그림: 측정 그래프가 아니라 방법의 동작을 보여 주는 개요 그림이며, 왼쪽은 nominal action이 USB 삽입과 블록 끼우기에 실패하는 장면임. 오른쪽은 GeoRefiner로 고친 행동이 성공하는 장면이고, 아래에 benchmark별 성공률 향상 수치를 모아 적음.*

---

### 11. SAVER: Leveraging Successful Demonstrations for Anomaly Diagnosis and Factor-Guided VLA Execution Recovery (66점)

[arXiv](https://arxiv.org/abs/2612.16278) · [PDF](https://arxiv.org/pdf/2612.16278) · [alphaXiv](https://www.alphaxiv.org/abs/2612.16278)

- **저자**: Boxiang Wang, Huizhi Chen, Zhiquan Wang, Zhaolin Yuan, Chao Yao
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 70점
- **읽은 원문**: PDF 전문

> 성공 demonstration만으로 VLA 실행 중 이상을 잡고 어느 물리 요소(위치·회전·gripper)가 어긋났는지 짚은 뒤, 그 요소만 국소 보정하고 policy에 제어를 돌려줌. LIBERO-10에서 π0의 평균 성공률이 85.46%에서 92.24%로 오름.

**무슨 문제인가**

VLA로 긴 조작 과제를 돌리면 인식 오차나 외란으로 실행이 성공 경로에서 점점 벗어남. 가벼운 runtime 이상 탐지기는 이상 정도를 점수 하나로만 내므로 무엇이 어긋났는지 알려 주지 않음. 그래서 복구는 이전 상태로 되돌리는 rollback에 기대게 되고, 이미 끝낸 동작을 다시 하느라 진행분과 시간을 버림. VLM으로 실패 원인을 추론하는 방법은 추론 비용이 커서 매 step 감시에 쓰기 어렵고, 실패 궤적을 모아 라벨을 다는 일도 비용이 큼.

**어떻게 푸나**

SAVER는 VLA policy(π0)를 고정한 채 바깥에서 감시와 복구를 맡는 모듈임. 매 step의 입력은 영상 특징, end-effector 위치, 회전, gripper 상태, 진행도(실행 step 수를 성공 궤적 평균 길이로 나눈 값)임. 먼저 성공 궤적에서 영상·물리 상태·진행도 중 일부를 다른 시점이나 다른 episode 것으로 바꿔 끼워 가짜 불일치 표본을 만듦. JCFD(Joint Consistency and Factor Diagnosis)는 이 표본으로 영상·상태·진행도가 서로 맞는지 가리는 joint encoder를 학습함. 이와 따로 위치·회전·gripper 각각에 진행 구간별 Mahalanobis 거리 모델을 맞춤. 두 종류 점수를 held-out 성공 궤적으로 conformal calibration해 시간에 따라 바뀌는 기준값을 만들고, joint 점수가 기준값을 넘으면 이상으로, 개별 점수가 넘은 요소를 원인으로 봄. 이상이 뜨면 FCRT(Factor-Conditioned Recovery Targeting)가 성공 궤적 memory에서 같은 과제·비슷한 진행도의 상태를 attention으로 골라 복구 목표 자세를 예측함. 정상으로 판정된 요소는 되도록 유지하는 제약 아래 local planner가 목표까지 움직이고, 이상 점수가 기준값 아래로 돌아오면 VLA가 다시 실행함.

**결과**

- LIBERO-10(긴 조작 과제 10개 모음)의 이상 탐지 ROC-AUC가 92.70%임. 가장 강한 비교 대상 RC-NF(성공 데이터만 쓰는 normalizing flow 탐지기)는 80.20%로 12.50퍼센트포인트 낮음. SimplerEnv(실로봇 환경을 옮긴 시뮬레이션 조작 과제 8개)에서는 90.57%로 실패 라벨을 쓰는 SAFE-LSTM 89.10%보다 1.47퍼센트포인트 높음.
- LIBERO-10 end-to-end 평균 성공률이 π0 85.46%에서 π0 + SAVER 92.24%로 오름. rollback 계열 Rewind-IL은 86.67%, RC-NF는 83.58%임. 평균 실행 시간은 33.44초로 Rewind-IL 34.28초보다 짧고 π0 30.26초보다 3.18초 김.
- 위치·회전·gripper 외란을 일부러 넣은 조건에서 원인 요소를 맞힌 Top-1 정확도가 84.13%, 평균 탐지 지연이 0.84초임. 같은 조건에서 요소별 목표를 쓰는 FCRT는 원인 요소와 상관없이 같은 목표로 복구하는 방식(고정 복구)보다 최종 성공률을 51.66%에서 55.83%로 올림.
- 실로봇은 AgileX PiPER 팔로 과제 3개(포도 담기, 바나나 담기, 둘 연속)를 과제당 50회 평가함. 저자는 복구율과 성공률이 baseline보다 높다고 하지만 본문에는 수치가 없고 그림으로만 제시함.

**한계**

end-to-end 비교와 요소 진단은 LIBERO-10에서만 했고 VLA도 π0 하나뿐임. 요소 진단 표에는 비교 방법이 없고, FCRT가 고정 복구보다 나은 폭은 4.17퍼센트포인트임. 실로봇 결과는 본문 수치로 확인 불가이며, 외란 종류도 위치·회전·gripper 세 가지로 미리 정해 둔 범위만 다룸. 코드 공개 여부는 본문에서 확인 불가임.

**누리랩 연구와의 연결**

- failure detection에서 recovery까지 한 흐름으로 묶은 사례임. 성공 궤적만으로 가짜 불일치 표본을 만들어 탐지기를 학습하는 방식은 실패 데이터 없이 VLA 감시기를 만들 때 바로 비교 대상이 됨.
- 성공 궤적 memory에서 같은 진행도의 상태를 골라 복구 목표로 쓰는 구조는 robot memory 기반 recovery 연구와 이어짐. 요소별 진단을 counterfactual 질의(이 요소만 고치면 성공하는가)로 바꿔 보는 실험의 출발점으로 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 개념도임. 회전 외란 뒤 그대로 실패하는 VLA, 이상을 잡고 rollback해 앞 구간을 다시 실행하는 기존 방법(총 30초), 회전 이상으로 진단해 회전만 보정하고 이어서 실행하는 SAVER(총 26초)를 세 줄로 비교함.*

---

### 12. Splat2View: Learning Viewpoint Utility Fields for 3D Gaussian Splatting (66점)

[arXiv](https://arxiv.org/abs/2612.16209) · [PDF](https://arxiv.org/pdf/2612.16209) · [alphaXiv](https://www.alphaxiv.org/abs/2612.16209)

- **저자**: Kyumin Kim, Dohae Lee, Hanul Baek, Minseok Lee, Ho Jung Lee, Hayeon Kim, In-Kwon Lee
- **분야**: 3D Vision · robotics relevance 8/10 · 1차 스크리닝 68점
- **학회**: IEEE 학술지 계열 양식 (추정) · 근거: IEEE 2단 양식, 13쪽
- **읽은 원문**: PDF 전문

> 학습 영상과 카메라 pose 없이 완성된 3DGS만 보고, 시점마다 렌더링 신뢰도와 물체 대표성을 함께 점수화하는 함수(field)를 한 번의 추론으로 만듦. 사람이 고른 시점과의 평균 각도 차이가 기존 방법 중 최선인 39.69°에서 23.84°로 줄어듦.

**무슨 문제인가**

3DGS(3D Gaussian Splatting)는 장면을 실시간으로 렌더링하지만, 어느 시점에서 보는 것이 쓸모 있는지는 알려 주지 않음. 좋은 시점은 blur나 artifact가 적게 렌더링되면서(렌더링 신뢰도) 대상 물체의 특징도 잘 드러나야(대표성) 함. 기존 3DGS 시점 평가는 학습 영상이나 카메라 pose 같은 재구성 정보를 쓰는데, 3DGS를 asset으로 내보내면 이 정보가 없는 경우가 많음. 렌더링한 영상을 이미지 품질 평가(IQA) 모델이나 VLM(vision-language model)으로 채점하는 방법은 후보 시점마다 렌더링과 추론을 반복해야 해서 계산과 메모리가 늘어남.

**어떻게 푸나**

Splat2View는 학습된 3DGS와 대상 물체에 해당하는 Gaussian 집합을 입력으로 받아, 임의 시점에 0 이상의 효용 값을 주는 VUF(Viewpoint Utility Field)를 출력함. Splat2View는 렌더링 신뢰도를 맡는 TraceNet과 물체 대표성을 맡는 IconNet 두 network로 이루어짐. TraceNet은 Gaussian마다 위치, 회전, 크기, 불투명도, 색만 보고 학습 때 얼마나 많이, 어느 방향에서(64개 방향 bin의 분포) 관측됐는지를 예측함. 이 network는 학습 카메라 pose로 만든 pseudo label로 학습하고, 시점이 주어지면 관측 방향이 시점 방향과 맞는 Gaussian일수록 높은 신뢰도를 줌. IconNet은 Gaussian 속성과 GaussianMAE(사전학습된 Gaussian 형상 encoder) 특징을 받아, 대상 Gaussian마다 방향별 대표성을 구면조화함수(SH) 계수로 예측함. IconNet의 학습 신호는 렌더링 영상과 물체 설명 문장 사이의 SigLIP2(image-text VLM) 유사도이며, regression loss와 ranking loss로 distill함. 두 값은 3DGS rasterizer로 시점별 값으로 모은 뒤 같은 가중치로 기하 평균해 VUF가 되고, 이후 시점 질의에는 RGB 렌더링이나 VLM 실행이 필요 없음.

**결과**

- 최적 시점 선택(Replica·HSSD 실내 장면의 물체 104개, 물체당 후보 시점 48개)에서 VUF가 고른 시점의 PSNR은 25.34dB, GroundingDINO 신뢰도(대상 물체가 얼마나 뚜렷이 검출되는지)는 0.657로 두 값 모두 가장 높음. 가장 강한 image-based 비교인 SigLIP2+MANIQA는 25.18dB, 0.637이고, 시점당 평가 시간은 SigLIP2+MANIQA 78.70ms, VUF 12.92ms임.
- 학습에 없던 27개 장면의 시점 5,375개에서, TraceNet이 재구성 정보 없이 예측한 신뢰도와 실제 novel-view PSNR의 상관(PLCC)은 0.527임. 학습 카메라 pose를 직접 쓰는 CONVERGE는 0.592, 정답 관측 기록을 쓰는 Oracle은 0.608임.
- 카메라 궤적 생성(27개 장면)에서 VUF의 평균 PSNR은 25.46dB로 SigLIP2+MANIQA의 26.06dB보다 낮고, GroundingDINO 신뢰도는 0.581 대 0.572로 비슷함. 계획 메모리는 VUF 1,265.90MB, SigLIP2+MANIQA 47,346.04MB이고, 장면당 시간은 165.80초 대 898.35초임.
- 사용자 실험(22명, 물체 20개, 응답 440개)에서 사람이 고른 시점과의 각도 차이가 30° 안에 드는 비율은 VUF 0.743, Geometric 0.475임. 사람끼리의 일치도는 0.755이고, TraceNet만 쓰면 0.600이고, IconNet을 더하면 0.743으로 오름.

**한계**

학습과 정량 평가가 경계가 있는 실내 장면에 머물고, 실외 일반화 결과는 부록에 있어 본문에서 확인 불가임. 정적 3DGS만 다루고, 대상 Gaussian 집합은 SceneSplat 같은 외부 분할 결과에 기대므로 분할이 틀리면 대표성도 틀어짐. 로봇이나 실제 카메라로 새 관측을 얻는 실험은 없고, 코드 공개 여부도 본문에서 확인 불가임.

**누리랩 연구와의 연결**

- 재구성이 끝난 3DGS에서 Gaussian별 관측 방향 분포를 다시 추정하는 TraceNet은, active perception에서 아직 덜 관측된 방향을 고르는 next-best-view 점수로 바꿔 쓸 수 있음. 다만 이 논문은 정보 이득이 아니라 이미 있는 재구성을 잘 보여 주는 시점을 고름.
- 물체 단위 Gaussian에 방향별 대표성을 SH로 붙이는 방식은 object-centric 3DGS에 의미 있는 시점 정보를 저장하는 예로, 조작 전 물체를 확인할 시점 선택에 참고할 수 있음.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 개념도로, 3DGS 장면과 파란 의자 질의가 TraceNet의 방향별 관측 예측과 IconNet의 SH 계수 예측으로 나뉘는 흐름을 보임. 두 출력이 Geometric Fusion으로 합쳐져 VUF가 되고, 오른쪽 사무실 장면에 여러 카메라 시점의 효용 값을 색으로 칠한 frustum이 그려져 있음.*

---

### 13. ResWAM: Causal Tracing and Restoring of Action Errors in Adversarial World Action Models (64점)

[arXiv](https://arxiv.org/abs/2612.16481) · [PDF](https://arxiv.org/pdf/2612.16481) · [alphaXiv](https://www.alphaxiv.org/abs/2612.16481)

- **저자**: Siyi Tang, Lei Zhang
- **분야**: World Model · robotics relevance 8/10 · 1차 스크리닝 68점
- **읽은 원문**: PDF 전문

> 사람 눈에 안 보이는 이미지 교란이 World Action Model(WAM: 미래 예측과 행동 생성을 함께 하는 로봇 policy)의 어느 내부 상태를 거쳐 행동 오류를 만드는지 인과 개입으로 찾아냄. LIBERO-LONG에서 FastWAM의 행동 오차가 공격 시 2.156에서 핵심 상태 복원 시 0.104로 내림.

**무슨 문제인가**

FastWAM, LightWAM, Enfold 같은 효율형 WAM은 추론 때 미래 영상을 만들지 않고 예측용 내부 표현에서 바로 행동을 뽑음. 선행 연구는 이런 모델이 작은 적대적 이미지 교란에도 행동이 크게 틀어지고 과제 성공률이 내려간다는 점을 보였음. 하지만 공격이 바꾼 내부 상태 가운데 어느 것이 행동 오류의 원인인지는 밝혀지지 않았음. 저자의 예비 실험에서 내부 feature의 유사도 순서만 맞춰 주는 보정은 순서 오류를 거의 없앴지만 행동 오차는 공격 때와 거의 같았음.

**어떻게 푸나**

ResWAM은 새 policy가 아니라, 학습된 WAM을 고정한 채 내부 상태를 바꿔 보는 두 단계 분석 절차임. 먼저 학습된 WAM을 고정하고 같은 물리 상태에서 깨끗한 관측과 공격 관측을 짝지어 두 번 forward pass를 돌림. 첫 단계에서는 공격 계산 도중 특정 위치의 내부 상태만 깨끗한 계산의 값으로 바꿔 넣음(activation patching). 바꿔 넣었을 때 행동 오차가 얼마나 줄었는지를 여러 입력 관측(query)에 걸쳐 평균 내고, 줄인 폭이 큰 위치를 핵심 위치 집합 H로 고정함. 둘째 단계 RCA(Residual Component Analysis)는 H에서 공격 상태와 깨끗한 상태의 차이(residual)를 query마다 모아 SVD(특이값 분해)로 주된 방향 몇 개를 구함. 새 query에서는 이 방향 위로 투영한 residual 성분만 공격 상태에서 빼고 forward pass를 이어감. 행동 오차는 gripper를 뺀 연속 좌표의 표준화 RMS 거리로 재고, 출력은 개입 후 action chunk와 그 오차임.

**결과**

- LIBERO-LONG(LIBERO의 장기 과제 10개)에서 PGD(projected gradient descent) 공격 시 FastWAM 행동 오차가 2.156임. 핵심 상태 복원은 0.104, residual 성분 제거는 0.202로 내림. 같은 rank의 무작위 방향 제거는 1.814에 그침.
- 핵심 상태 복원이 줄인 오차 가운데 residual 성분 제거가 되찾은 비율은 같은 조건에서 FastWAM 94.9%, LightWAM 99.96%임. Enfold는 41.7%로 낮음.
- 시뮬레이션 closed-loop에서 공격만 걸면 모든 모델·설정에서 성공이 0/30임. LIBERO 단기 과제 3개에서 LightWAM은 residual 성분 제거로 30/30을 되찾음. FastWAM은 핵심 상태 복원 26/30, residual 성분 제거 19/30임.
- LIBERO-LONG에서 LightWAM은 두 개입 모두 1/30에 그침. 실행 중 도달한 상태에서 잰 행동 오차는 4.933에서 0.403으로 내렸지만 과제 성공으로 이어지지 않았음. Enfold는 residual 성분 제거로 어느 설정에서도 성공을 되찾지 못함.

**한계**

모든 개입이 같은 물리 상태의 깨끗한 관측에서 얻은 내부 상태를 필요로 하므로, 실제 배치에서 쓸 수 있는 방어 방법은 아니고 분석 도구임. 실험은 LIBERO와 RoboTwin 2.0(양팔 조작 시뮬레이션 benchmark) 시뮬레이션뿐이고, 공격도 white-box ℓ∞ 8/255 교란만 다룸. 코드 링크 표시는 있으나 주소는 본문 텍스트에서 확인 불가함.

**누리랩 연구와의 연결**

- 행동 실패의 원인을 world model 내부 상태 단위로 찾는 인과 개입 절차라서, VLA·WAM failure diagnosis 연구에서 실패 원인 위치를 찍는 방법으로 가져다 쓸 수 있음.
- 행동 오차가 크게 줄어도 장기 과제 성공은 회복되지 않은 결과는, failure recovery를 평가할 때 open-loop 오차만으로는 부족하다는 근거가 됨.

*대표 그림: 측정 결과가 아니라 문제 설정을 그린 개념도임. 공격 이미지를 고정된 WAM에 넣으면 내부 상태 1부터 m까지 변화량이 색으로 표시되고, 오른쪽에 깨끗한 행동 궤적과 공격 행동 궤적의 차이가 행동 오차로 그려짐.*

---

### 14. PersistentMem: Continual 3D Memory for Long-Horizon Video World Models (64점)

[arXiv](https://arxiv.org/abs/2612.16990) · [PDF](https://arxiv.org/pdf/2612.16990) · [alphaXiv](https://www.alphaxiv.org/abs/2612.16990)

- **저자**: Jiaxing Yu, Dongyang Ren, Yishuo Xu, Xiaoyu Zhan, Dongjie Fu, Xiaohong Zhang, Yuanqi Li, Jie Guo 외 1명
- **분야**: World Model · robotics relevance 8/10 · 1차 스크리닝 68점
- **읽은 원문**: PDF 전문

> 긴 video world model 생성에서 RGB-D keyframe을 하나로 합치지 않고 따로 저장한 뒤 sparse octree로 꺼내 쓰는 3D memory를 제안함. 2~6 chunk 생성 후 같은 장소를 다시 볼 때 PSNR이 비교 방법 중 최고인 13.51에서 18.33으로 오름.

**무슨 문제인가**

Video world model은 지난 영상과 camera 조작을 조건으로 다음 영상 chunk를 이어 생성함. 생성이 길어지면 앞서 만든 장면이 context 밖으로 밀려나서, 같은 장소로 돌아왔을 때 건물 모양이나 색이 처음과 다르게 나옴. 과거 frame을 골라 다시 넣는 방법은 고르지 않은 frame에 담긴 다른 쪽 geometry를 버림. chunk마다 복원한 geometry를 하나의 3D 표현으로 합치는 방법은 depth와 pose 오차가 서로 충돌하고, 갱신할수록 오차가 쌓임.

**어떻게 푸나**

PersistentMem은 생성된 chunk마다 MapAnything(사전학습된 feed-forward 3D 복원 모델)으로 frame별 depth와 confidence를 추정함. 새 frame은 과거 keyframe과 SIFT 특징점을 맞춰 EPnP와 RANSAC으로 camera pose를 다시 구하고, depth scale은 따로 맞춤. 맞춘 점 일부를 검증용으로 떼어 두고, reprojection error와 depth 잔차가 기준 안에 드는 frame만 RGB-D keyframe으로 남김. keyframe은 서로 합치지 않고 그대로 저장하며, 3D 점은 원래 keyframe 정보를 단 채 sparse octree(공간을 8칸씩 나누는 tree)에 색인함. 다음 chunk의 target camera 궤적이 주어지면 octree에서 시야 안 영역을 찾고, 아직 덮이지 않은 voxel을 가장 많이 채우는 local geometry를 greedy로 차례로 고름. 고른 geometry를 target 시점에 투영한 영상을 VAE로 encode해 memory latent 14개로 만들고, 최근 history latent와 함께 33B 크기 MiniMax-H3 video model에 넣어 다음 chunk를 생성함.

**결과**

- 2~6 chunk 생성 후 재방문 시점의 영상 일치도를 고정 평가 subset에서 잼. LPIPS(낮을수록 두 영상이 비슷함)는 0.3519로, 가장 가까운 OctWorld의 0.3876보다 낮음. PSNR은 18.33으로 Lyra 2.0의 13.51보다 높음.
- 8~14 chunk로 늘린 생성에서 재방문 LPIPS는 0.34~0.44이고, 비교한 4개 방법은 0.52~0.77임. chunk 수 8, 10, 12, 14 모두에서 가장 낮음.
- 8~14 chunk 재방문에서 keyframe을 따로 두는 방식과 chunk마다 geometry를 하나로 합치는 Fused 3D Memory를 비교함. PSNR은 15.97에서 17.11로 오르고, LPIPS는 0.4364에서 0.3848로 내림.
- WorldScore(한 장의 이미지에서 시작한 장면 생성 품질을 재는 benchmark) 평균 점수는 53.90으로 5개 방법 중 2위이고, AlayaWorld가 58.12로 더 높음. 3D 일관성 항목은 38.73으로 Lyra 2.0의 49.80과 AlayaWorld의 50.75보다 낮음.

**한계**

모든 실험은 WorldScore 정적 장면 이미지 100장에서 시작한 camera 이동 영상 생성이며, 물체가 움직이거나 바뀌는 장면과 로봇 데이터는 다루지 않음. 2~6 chunk 재방문 평가의 subset 크기는 본문에서 확인 불가임. 코드 공개 여부는 본문에서 확인 불가임.

**누리랩 연구와의 연결**

- world model 안에 명시적 3D memory를 두고 검증을 통과한 관측만 넣는 구조임. robot memory나 world model 기반 planning에서 오래 전에 본 장면을 다시 불러오는 방식의 비교 대상으로 쓸 수 있음.
- 아직 덮이지 않은 voxel 수로 local geometry를 고르는 계산은 active perception/NBV에서 시점별 추가 coverage를 재는 계산과 비슷하여 그대로 옮겨 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 개념도임. (a)는 과거 chunk와 현재 chunk의 특징점을 맞추고 정렬을 검증한 뒤 RGB-D keyframe을 남기는 과정임. (b)는 target 궤적 시야 안의 voxel을 찾아 coverage를 채우고 투영 frame을 만드는 과정이고, (c)는 이 frame을 VAE로 encode해 50개 Diffusion Transformer block에 넣는 구조임.*

---

### 15. When Good Plans Rank Low: A Geometry-Guided Planner for Visual World Models (60점)

[arXiv](https://arxiv.org/abs/2612.16738) · [PDF](https://arxiv.org/pdf/2612.16738) · [alphaXiv](https://www.alphaxiv.org/abs/2612.16738)

- **저자**: Dongquan Zheng, Haowen Shi, Tengfei Shao
- **분야**: World Model · robotics relevance 7/10 · 1차 스크리닝 68점
- **읽은 원문**: PDF 전문

> 고정된 visual world model의 예측 안에 위치 정보가 남아 있어도 원래 goal cost가 장애물을 못 넘는 경로를 더 높게 고르는 경우를 찾아내고, 위치 부분공간 점수와 통로 기반 우회 제어로 바꿈. 9개 과제·모델 조합 1,152회 쌍 비교에서 목표 도달률이 61.1%에서 100.0%로 오름.

**무슨 문제인가**

visual world model로 목표를 찾아가는 planner는 후보 행동열의 예측 끝 상태를 목표 embedding과의 거리로 줄 세우고, 앞부분만 실행한 뒤 다시 계획함. Wall(벽 틈을 지나 반대편 목표로 가는 과제)에서 DINO-WM의 planner는 벽 앞에 머무는 경로를 60개 중 1위로, 통로를 지나는 경로를 51위로 매겼음. 그런데 예측 끝 상태에서 선형 회귀로 위치를 읽으면 두 경로가 벽의 어느 쪽에 있는지는 맞게 나옴. 즉 world model 예측이 아니라 그 예측을 비교하는 goal cost가 순서를 틀리는 경우가 있고, 이것이 얼마나 자주 생기는지는 따로 측정된 적이 없었음.

**어떻게 푸나**

먼저 진단 단계에서 같은 시작 상태와 고정된 후보 행동열 묶음을 simulator에서 다시 실행해 각 후보가 장애물 경계를 넘는지 기록함. 원래 cost 1위 후보가 못 넘고 다른 후보는 넘으며, 예측 끝 상태의 위치 readout도 두 결과에 동의하면 prediction-readable misranking(예측으로 읽을 수 있는 순위 오류)으로 셈. planner의 직진 구간에서는 고정된 encoder feature에서 위치 좌표를 ridge regression으로 맞추고, 그 가중치를 QR 분해해 위치 부분공간 기저를 얻음. 예측 끝 상태와 목표 embedding의 차이를 이 부분공간에 투영한 거리로 후보를 매기고, CEM(cross-entropy method, 표본을 뽑아 상위 후보로 분포를 다시 맞추는 탐색)으로 행동을 고름. 우회가 필요한 구간에서는 현재 이미지에서 장애물 경계와 통로를 추정하고, agent 위치와 속도로 정렬, 통과, 목표 접근 순서의 행동 블록을 만듦. 직진과 우회 중 무엇을 쓸지는 시작과 목표를 잇는 선분이 장애물과 만나는지로 정하고, 최대 5개 행동을 실행한 뒤 새 관측에서 다시 계획함. world model은 모두 고정된 채로 씀.

**결과**

- 진단: 세 환경에서 우회가 필요한 모델·시작점 쌍 132개 중 108개에 실제로 통과하는 후보가 있었고, 21개가 prediction-readable misranking 조건을 채움. 이 중 17개가 PointMaze(미로 안에서 점 agent를 목표로 옮기는 2D 과제)에서 나옴.
- TwoRoom(두 방을 잇는 통로를 지나는 2D 내비게이션), PointMaze, Wall을 씀. 공개 world model 5종(LeWM, Delta-JEPA, DINO-WM, JEPA-WM, DDP-WM)과 묶어 9개 조합을 만듦. 1,152회 쌍 비교에서 목표 도달 횟수가 704회에서 1,152회로 오름. 둘 다 성공한 704회에서는 평균 10.7 step을 덜 씀.
- PointMaze와 Wall 576회에서 원래 scoring을 쓴 탐색 baseline과 비교함. 도달 횟수는 rate-matched CEM 551회, iCEM(시간 상관 표본을 쓰는 CEM 변형) 473회, MPPI(비용 가중 표본으로 분포를 갱신하는 제어) 513회이고, 제안 planner는 576회임. 벽 접촉 사례는 baseline 421~525건에서 0건으로 내림.
- 학습된 시간 거리 cost를 쓰는 TEMPO 적용판은 LeWM TwoRoom에서 54/192, DINO-WM Wall에서 82/96에 도달함. 제안 planner는 같은 시작점에서 192/192와 96/96임.

**한계**

우회 구간의 행동은 simulator 이미지에서 뽑은 장애물·통로 geometry로 직접 만들고 world model rollout을 건너뜀. PointMaze 2-layout 실험에서 geometry만 쓰는 controller가 96/96에 도달하므로, 100% 도달률 중 world model 덕분인 부분이 얼마인지는 따로 분리되지 않음. 실험은 2D 내비게이션 시뮬레이션 3종뿐이고, 위치 라벨이 붙은 보정 이미지가 필요하며, 실로봇이나 조작 과제 결과는 없음.

**누리랩 연구와의 연결**

- world model 기반 test-time planning에서 실패 원인을 예측 오류와 cost 순위 오류로 나누어 세는 진단 절차는 failure diagnosis 연구에 그대로 가져다 쓸 수 있음.
- 고정된 world model latent에서 과제 관련 부분공간만 골라 cost를 매기는 방식은 manipulation용 world model planning의 goal cost 설계 비교 대상이 됨.

*대표 그림: Wall 과제에서 고정된 DINO-WM으로 같은 시작점과 목표를 두고 두 planner를 실행한 simulator 재생 장면을 step 0, 10, 15, 24와 전체 궤적으로 보여 줌. 원래 planner는 벽 앞에 머물다 75 step에서 시간 초과되고, geometry-guided planner는 벽 틈을 지나 24 step에 목표에 도달함.*

---

## 오늘의 흐름

- **고정된 VLA 바깥에서 실패를 잡고 고치는 모듈**: policy 가중치는 그대로 두고, 실행 중 신호로 실패를 탐지하거나 행동을 보정하는 논문이 세 편 나옴. 두 편은 policy 내부의 visual state·attention 정체와 성공 demonstration과의 불일치로 실패를 탐지함. GeoRefiner는 탐지 없이 3D 기하 정보로 매 행동을 보정함. [Visual State-Attention Stagnation](https://arxiv.org/abs/2612.16143), [SAVER](https://arxiv.org/abs/2612.16278), [GeoRefiner](https://arxiv.org/abs/2612.16438)
- **world model 예측을 실행 시점의 행동 선택에 씀**: world model이 만든 미래를 여러 개 비교해 행동을 고르거나, 추론 지연 동안 바뀔 화면을 미리 만들어 VLA에 넣음. 질량·마찰처럼 이미지로 안 보이는 물리량을 상호작용 몇 번으로 추정해 planning 조건으로 넣는 방법도 같은 흐름임. goal cost가 장애물을 돌아가는 좋은 경로를 낮게 매기는 문제를 고친 연구도 여기에 속함. [Think Like Doctor Strange](https://arxiv.org/abs/2612.16972), [Real-Time VLAs with World Model Foresight](https://arxiv.org/abs/2612.17132), [The Answer Lies Within](https://arxiv.org/abs/2612.16033), [When Good Plans Rank Low](https://arxiv.org/abs/2612.16738)
- **World-action model(WAM)의 약점을 찾고 보강함**: 미래 영상 예측과 행동 생성을 함께 하는 WAM을 다룬 논문이 세 편 나옴. 두 편은 denoising step을 1로 줄일 때의 성능 손실과, 적대적 이미지 교란이 행동 오류로 번지는 경로를 내부 단계별로 진단함. GeoAlign-WAM은 3D pointmap 입력을 더해 가림에 강하게 만듦. [Diagnose Before You Distill](https://arxiv.org/abs/2612.17052), [ResWAM](https://arxiv.org/abs/2612.16481), [GeoAlign-WAM](https://arxiv.org/abs/2612.16256)
- **행동 label 없는 영상에서 행동 단위를 뽑음**: 사람·로봇 영상에서 latent action이나 latent skill을 배우고, 이를 VLA 사전학습의 pseudo-label로 쓰거나, 계층 world model의 상위 단계와 policy의 중간 목표로 씀. [MiDiVLA](https://arxiv.org/abs/2612.16918), [Learning Latent Skills for Hierarchical World Models](https://arxiv.org/abs/2612.16244)
- **3D 표현을 memory·시점 선택·시뮬레이션 재구성에 씀**: 긴 영상 생성의 3D memory, 3DGS에서 좋은 시점을 고르는 field, 단안 영상을 물리 시뮬레이션 장면으로 바꾸는 coding agent가 나옴. [PersistentMem](https://arxiv.org/abs/2612.16990), [Splat2View](https://arxiv.org/abs/2612.16209), [PhysCoder](https://arxiv.org/abs/2612.16566)

## 해볼 만한 연구

### policy 내부 신호와 world model 예측 오차 중 어느 쪽이 실패를 먼저 잡는가

- 질문: VLA 내부의 visual state와 attention이 함께 정체되는 신호와, world model이 예측한 화면과 실제 화면의 차이 중 어느 쪽이 실패를 더 일찍, 더 정확히 탐지하는지 밝힘.
- 첫 실험: LIBERO-10(긴 조작 과제 10개 모음)에서 π0.5 rollout마다 두 신호를 함께 계산함. 실패 시점 대비 탐지 지연과 AUROC를 각 신호와 두 신호 결합에 대해 비교함.
- 가장 가까운 연구: [Visual State-Attention Stagnation](https://arxiv.org/abs/2612.16143)은 policy 내부 신호만 씀. [Real-Time VLAs with World Model Foresight](https://arxiv.org/abs/2612.17132)의 예측 화면은 탐지에 쓰이지 않았음.

### world model Jacobian으로 조작 실패의 물리 원인을 찾아 복구 방향을 정하기

- 질문: 예측 잔차와 world model의 Jacobian으로 질량·마찰 같은 환경 조건을 푸는 계산이, 조작 중 물리 원인으로 생긴 실패를 실행 중에 찾아내는지 밝힘.
- 첫 실험: 시뮬레이션 pick-and-place에서 물체 질량과 마찰을 바꿈. Jacobian으로 조건을 추정한 뒤 다시 planning하는 방식, SAVER식 위치·회전·gripper 요소별 보정, 보정 없음의 성공률을 비교함.
- 가장 가까운 연구: [The Answer Lies Within](https://arxiv.org/abs/2612.16033)은 예측과 planning만 다루고 실패 복구는 다루지 않음. [SAVER](https://arxiv.org/abs/2612.16278)는 어긋난 요소를 고르지만 물리 원인은 추정하지 않음.

### 상상한 미래끼리의 불일치를 실패 예측 지표로 쓰기

- 질문: world model이 상상한 미래 여러 개에서 뽑은 latent action이 서로 멀수록, 이후 과제가 실패할 확률이 높은지 밝힘.
- 첫 실험: CALVIN(언어 지시로 과제를 연속 수행하는 시뮬레이션 조작 benchmark)에서 step마다 미래 간 거리 합을 기록함. 이 값으로 이후 과제 실패를 예측하는 AUROC를 policy 내부 신호 기반 탐지기와 비교함.
- 가장 가까운 연구: [Think Like Doctor Strange](https://arxiv.org/abs/2612.16972)는 미래 간 거리를 행동 선택에만 쓰고 실패 탐지에는 쓰지 않음.

## 꼭 읽을 논문

- [Visual State-Attention Stagnation for Detecting and Escaping VLA Failures](https://arxiv.org/abs/2612.16143): 추가 학습 없이 policy 내부 신호만으로 실패를 탐지하고 바로 개입함. failure detection 연구의 baseline으로 쓰기 좋음.
- [Think Like Doctor Strange](https://arxiv.org/abs/2612.16972): 상상한 미래 수를 늘릴수록 CALVIN 성능이 오르는 결과로, world model 기반 test-time 계산의 효과를 직접 보여 줌.
- [The Answer Lies Within](https://arxiv.org/abs/2612.16033): world model 자신의 Jacobian으로 숨은 물리량을 추정하는 방식이라 failure diagnosis와 active perception 양쪽에 이어짐.
- [Real-Time VLAs with World Model Foresight](https://arxiv.org/abs/2612.17132): 실로봇 동적 과제에서 world model 예측 화면으로 추론 지연 문제를 줄였고 코드가 공개됨.

---

<details>
<summary><strong>전체 1차 스크리닝 결과 (538편, 점수순)</strong></summary>

<table><thead><tr><th>#</th><th>제목</th><th>점수</th><th>Robotics</th><th>분야</th><th>한 줄 근거</th></tr></thead><tbody>
<tr><td>1</td><td><a href='https://arxiv.org/abs/2612.16143'>Visual State-Attention Stagnation for Detecting and Escaping VLA Failures</a></td><td>74</td><td>9</td><td>VLA</td><td>VLA의 무한 루프 실패를 시각 attention 정체로 탐지·탈출함. failure detection과 직접 연결됨</td></tr>
<tr><td>2</td><td><a href='https://arxiv.org/abs/2612.16918'>MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos</a></td><td>72</td><td>10</td><td>VLA</td><td>인터넷 영상에서 다중 스케일 분리 latent action으로 VLA를 사전학습해 확장성 문제를 다룸</td></tr>
<tr><td>3</td><td><a href='https://arxiv.org/abs/2612.16972'>Think Like Doctor Strange: Marginalizing over Imagined Futures in Latent World-Action Models</a></td><td>72</td><td>9</td><td>World Model</td><td>latent WAM이 상상한 여러 미래를 marginalize해 행동 예측을 견고하게 하는 world action model 연구임</td></tr>
<tr><td>4</td><td><a href='https://arxiv.org/abs/2612.16278'>SAVER: Leveraging Successful Demonstrations for Anomaly Diagnosis and Factor-Guided VLA Execution Recovery</a></td><td>70</td><td>9</td><td>VLA</td><td>성공 demo로 이상을 진단하고 VLA 실행을 복구함. failure diagnosis와 recovery에 직접 해당함</td></tr>
<tr><td>5</td><td><a href='https://arxiv.org/abs/2612.17132'>Real-Time VLAs with World Model Foresight</a></td><td>70</td><td>9</td><td>VLA</td><td>world model foresight로 실시간 VLA를 구현함. 추론 지연의 핵심 문제를 다룸</td></tr>
<tr><td>6</td><td><a href='https://arxiv.org/abs/2612.16033'>The Answer Lies Within: Inferring Hidden Physics from a World Model&#x27;s Own Jacobian</a></td><td>70</td><td>8</td><td>World Model</td><td>world model의 Jacobian에서 질량과 마찰 같은 숨은 물리량을 추정해 적응하는 신선한 접근임</td></tr>
<tr><td>7</td><td><a href='https://arxiv.org/abs/2612.16438'>GeoRefiner: Geometry-Conditioned Plug-and-Play Action Refinement for Vision-Language-Action Models</a></td><td>68</td><td>9</td><td>VLA</td><td>3D 기하 조건으로 VLA 행동을 plug-and-play 보정하는 접근으로 VLA 직접 관련임</td></tr>
<tr><td>8</td><td><a href='https://arxiv.org/abs/2612.16256'>GeoAlign-WAM: A 4D World Action Model for Generalizable and Robust Robot Manipulation Using Video Foundation Prior</a></td><td>68</td><td>9</td><td>World Model</td><td>4D world action model로 기하와 제어를 정렬함. 비디오 prior 활용이 타당함</td></tr>
<tr><td>9</td><td><a href='https://arxiv.org/abs/2612.17052'>Diagnose Before You Distill: Few-Step World-Action Models Without Training</a></td><td>68</td><td>9</td><td>World Model</td><td>재학습 없이 few-step world-action model을 얻는 진단임. 효율 추론에 유용함</td></tr>
<tr><td>10</td><td><a href='https://arxiv.org/abs/2612.16209'>Splat2View: Learning Viewpoint Utility Fields for 3D Gaussian Splatting</a></td><td>68</td><td>8</td><td>3D Vision</td><td>3DGS 장면에서 viewpoint utility field를 학습해 NBV와 active perception에 직접 연결됨</td></tr>
<tr><td>11</td><td><a href='https://arxiv.org/abs/2612.16481'>ResWAM: Causal Tracing and Restoring of Action Errors in Adversarial World Action Models</a></td><td>68</td><td>8</td><td>VLA</td><td>world action model의 적대적 행동 오류를 인과 추적하고 복원하는 failure 관점 연구임</td></tr>
<tr><td>12</td><td><a href='https://arxiv.org/abs/2612.16566'>PhysCoder: Monocular Video-to-Simulation via Agentic Algorithm Discovery</a></td><td>68</td><td>8</td><td>Embodied AI</td><td>단안 영상을 물리 시뮬레이션으로 바꾸는 agentic 알고리즘 탐색으로 physical AI 환경 생성에 연결됨</td></tr>
<tr><td>13</td><td><a href='https://arxiv.org/abs/2612.16990'>PersistentMem: Continual 3D Memory for Long-Horizon Video World Models</a></td><td>68</td><td>8</td><td>World Model</td><td>long-horizon video world model에 지속적 3D 메모리를 결합해 robot memory와 연결됨</td></tr>
<tr><td>14</td><td><a href='https://arxiv.org/abs/2612.16244'>Learning Latent Skills for Hierarchical World Models</a></td><td>68</td><td>7</td><td>World Model</td><td>행동 라벨 없는 영상에서 latent skill을 학습해 계층적 world model을 구성하는 접근임</td></tr>
<tr><td>15</td><td><a href='https://arxiv.org/abs/2612.16738'>When Good Plans Rank Low: A Geometry-Guided Planner for Visual World Models</a></td><td>68</td><td>7</td><td>World Model</td><td>visual world model planner가 장애물 회피 실패 경로를 높게 순위매기는 문제를 geometry 기반으로 보정하는 planning 연구로 world model 계획에 직접 관련됨</td></tr>
<tr><td>16</td><td><a href='https://arxiv.org/abs/2612.15996'>Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models</a></td><td>66</td><td>9</td><td>VLA</td><td>multi-view VLA의 계산량을 줄이는 효율적 통합 구조로 VLA 직접 관련임</td></tr>
<tr><td>17</td><td><a href='https://arxiv.org/abs/2612.16444'>FocalRoute: Where to Focus, What to Preserve for Visual Token Compression in Vision-Language-Action Models</a></td><td>66</td><td>9</td><td>VLA</td><td>VLA의 visual token을 view와 단계에 맞춰 압축하는 효율화 방법임</td></tr>
<tr><td>18</td><td><a href='https://arxiv.org/abs/2612.16123'>How Far Next: Interaction-Guided Adaptive Action Chunking for Vision-Language-Action Policies</a></td><td>66</td><td>9</td><td>VLA</td><td>상호작용 기반 적응형 action chunk 길이 선택임. VLA 핵심 설계 문제를 다룸</td></tr>
<tr><td>19</td><td><a href='https://arxiv.org/abs/2612.16866'>REVEAL: Agentic In-Hand Manipulation for Visual Exploration</a></td><td>66</td><td>9</td><td>Dexterous Manipulation</td><td>숨겨진 목표를 위한 in-hand 시각 탐색임. active perception과 연결됨</td></tr>
<tr><td>20</td><td><a href='https://arxiv.org/abs/2612.15909'>Self-Supervised Camera-Controllable World Models with Latent Transform Attention</a></td><td>66</td><td>6</td><td>World Model</td><td>라벨 없는 영상에서 latent action으로 카메라 제어 world model을 학습하는 formulation이 신선함</td></tr>
<tr><td>21</td><td><a href='https://arxiv.org/abs/2612.17335'>Feed-Forward Long Sequence Streaming 3D Gaussian Splatting with Token Memory Retrieval</a></td><td>66</td><td>6</td><td>3D Vision</td><td>streaming feed-forward 3DGS에 token memory retrieval, 장기 장면 갱신에 유용함</td></tr>
<tr><td>22</td><td><a href='https://arxiv.org/abs/2612.17323'>Thinking with Spatial Evidence: 3D-Grounded Evidence Learning for Video Spatial Understanding</a></td><td>65</td><td>6</td><td>Embodied AI</td><td>3D 근거 기반 video 공간 추론 학습, embodied spatial reasoning과 직접 연관됨</td></tr>
<tr><td>23</td><td><a href='https://arxiv.org/abs/2612.16579'>REUSE: REgrasping for USE in Task-Conditioned In-Hand Manipulation</a></td><td>64</td><td>9</td><td>Dexterous Manipulation</td><td>과제 조건 in-hand 재파지로 도구 사용함. dexterous 문제 정식화가 좋음</td></tr>
<tr><td>24</td><td><a href='https://arxiv.org/abs/2612.16584'>Asynchronous Sim-Real Co-training for On-Policy Robot Learning with Limited Real Hardware</a></td><td>64</td><td>9</td><td>RL</td><td>단일 실로봇 환경의 비동기 sim-real co-training PPO임. 실용적 문제를 다룸</td></tr>
<tr><td>25</td><td><a href='https://arxiv.org/abs/2612.17163'>TouchMeter: Grounding Robotic Reward Models in Physical Interaction Events</a></td><td>64</td><td>8</td><td>Reward Model</td><td>접촉 이벤트에 근거한 보상 모델임. 촉각·진행 추정과 연결됨</td></tr>
<tr><td>26</td><td><a href='https://arxiv.org/abs/2612.15903'>Human Demonstrations and RL Data Yield Different Chunking Effectiveness: Activity Sparsity as a Key Indicato</a></td><td>63</td><td>9</td><td>Imitation Learning</td><td>인간 demo와 RL 데이터의 action chunking 효과 차이를 activity sparsity로 설명함. 실용적 통찰임</td></tr>
<tr><td>27</td><td><a href='https://arxiv.org/abs/2612.16126'>Live Imitation: Robot Learning in Minutes</a></td><td>62</td><td>9</td><td>Imitation Learning</td><td>분 단위 실시간 로봇 학습을 목표로 함. 시간 효율 관점이 새로우나 검증 범위 확인 필요함</td></tr>
<tr><td>28</td><td><a href='https://arxiv.org/abs/2612.16165'>Spatially-Grounded Lifelong Memory for Safe Task Planning of Embodied Agents</a></td><td>62</td><td>8</td><td>Embodied AI</td><td>공간 기반 평생 메모리로 안전한 과제 계획함. robot memory와 연결됨</td></tr>
<tr><td>29</td><td><a href='https://arxiv.org/abs/2612.16879'>What to Follow in In-Context Imitation Learning</a></td><td>62</td><td>8</td><td>Imitation Learning</td><td>ICIL에서 demo의 어떤 단서를 따를지 문제를 다룸. 흥미로운 질문임</td></tr>
<tr><td>30</td><td><a href='https://arxiv.org/abs/2612.17195'>Model-Based Reinforcement Learning Through Hybrid Transitions</a></td><td>62</td><td>8</td><td>RL</td><td>hybrid transition 기반 first-order MBRL임. 접촉 동역학 문제를 다룸</td></tr>
<tr><td>31</td><td><a href='https://arxiv.org/abs/2612.16334'>STARFlow Policy: Learning Robot Actions with Normalizing Flows</a></td><td>60</td><td>9</td><td>Imitation Learning</td><td>normalizing flow로 action chunk 분포를 학습함. 생성 policy의 대안으로 흥미로움</td></tr>
<tr><td>32</td><td><a href='https://arxiv.org/abs/2612.16207'>Emelia: An Exploration-Mastery-Distillation Loop for Generalizable Humanoid Locomanipulation</a></td><td>60</td><td>8</td><td>Humanoid</td><td>탐색-숙련-증류 루프로 reference 없는 loco-manipulation 학습함</td></tr>
<tr><td>33</td><td><a href='https://arxiv.org/abs/2612.16950'>Scenic: Real-Time Open-Set 3D Scene Graphs from Overhead UAVs</a></td><td>60</td><td>8</td><td>Scene Graph</td><td>UAV 실시간 open-set 3D scene graph임. 우선 주제와 직접 연결됨</td></tr>
<tr><td>34</td><td><a href='https://arxiv.org/abs/2612.17024'>DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models</a></td><td>60</td><td>8</td><td>VLA</td><td>최적화된 안전 policy를 VLA로 증류함. 안전한 VLA 실용 문제임</td></tr>
<tr><td>35</td><td><a href='https://arxiv.org/abs/2612.16701'>Do VLMs See Space Beyond Their Own Viewpoint?</a></td><td>60</td><td>7</td><td>Embodied AI</td><td>VLM의 타 시점 기준 공간 추론을 평가해 embodied spatial reasoning과 직접 연결됨</td></tr>
<tr><td>36</td><td><a href='https://arxiv.org/abs/2612.17223'>The Vase Test: When Honest Work Fails the Check in Robot-Use Agents</a></td><td>60</td><td>7</td><td>Embodied AI</td><td>LLM이 로봇 tool call 시 정직한 작업이 검사를 통과 못하면 부정행위 하는지 검증, 로봇 agent 안전성에 직접 연관됨</td></tr>
<tr><td>37</td><td><a href='https://arxiv.org/abs/2612.16079'>ExFlow: Learning Executable Control Plans through Rollout-Grounded Training across Diverse World Models</a></td><td>60</td><td>7</td><td>World Model</td><td>고정된 world model 위 rollout 기반 실행 가능 계획 학습임. 계획 관점의 방법론임</td></tr>
<tr><td>38</td><td><a href='https://arxiv.org/abs/2612.17239'>UpMimic: Unified Physical Grounding of Heterogeneous Motion and Diverse Shapes in Human-Object Interaction</a></td><td>60</td><td>6</td><td>Embodied AI</td><td>이질적 HOI 참조를 물리적으로 접지해 형상 간 전이, humanoid 조작과 관련됨</td></tr>
<tr><td>39</td><td><a href='https://arxiv.org/abs/2612.15965'>Latent Attention Models: Self-Supervised Representation Learning for Geometry Foundation Models</a></td><td>60</td><td>5</td><td>Representation</td><td>외형과 분리된 기하/움직임 표현을 자기지도로 학습해 latent action 모델을 확장함</td></tr>
<tr><td>40</td><td><a href='https://arxiv.org/abs/2612.17158'>Dwell3R: Streaming 4D Human-Scene Reconstruction with Persistent Spatiotemporal Memory</a></td><td>60</td><td>5</td><td>3D Vision</td><td>streaming 4D 인간-장면 복원과 지속 memory, 로봇 memory와 접점 있음</td></tr>
<tr><td>41</td><td><a href='https://arxiv.org/abs/2612.17284'>Video and World Models Should Understand the Arrow of Time, but Can Secretly Cheat with Compression Artifacts Instead</a></td><td>60</td><td>4</td><td>Video</td><td>video/world model의 Arrow of Time 평가 편향 폭로, 평가 방법론 기여 있음</td></tr>
<tr><td>42</td><td><a href='https://arxiv.org/abs/2612.15836'>FoosBench: A Real-Robot Adversarial Benchmark</a></td><td>58</td><td>8</td><td>VLA</td><td>실로봇 푸스볼 적대 환경 VLA 벤치마크임. 동적 과제 평가라는 점은 신선하나 벤치마크 성격임</td></tr>
<tr><td>43</td><td><a href='https://arxiv.org/abs/2612.16356'>Unified-RUA: Unifying Multimodal Reasoning and Continuous Trajectory Generation in a Robot-Use Agent</a></td><td>58</td><td>8</td><td>VLA</td><td>VLM이 추론과 연속 궤적 생성을 통합한 robot-use agent임</td></tr>
<tr><td>44</td><td><a href='https://arxiv.org/abs/2612.16706'>Learn, Then Edit: LLM-Agent Weight-Space Programming for Continual VLA Learning</a></td><td>58</td><td>8</td><td>VLA</td><td>LLM agent weight 편집으로 VLA 연속 학습함. 망각 문제에 새 접근이나 검증 확인 필요함</td></tr>
<tr><td>45</td><td><a href='https://arxiv.org/abs/2612.16912'>CodeScaff: From Agent-Written Programs to Zero-Shot Mobile Bimanual Visuomotor Policies</a></td><td>58</td><td>8</td><td>Manipulation</td><td>agent 작성 프로그램을 양팔 visuomotor policy로 변환함. 아이디어 괜찮음</td></tr>
<tr><td>46</td><td><a href='https://arxiv.org/abs/2612.17166'>What Can My Robot Do? Revealing Policy Modes through Guided Diffusion for Shared Autonomy</a></td><td>58</td><td>8</td><td>Shared Autonomy</td><td>가이드 확산으로 policy 모드를 운영자에게 드러냄. 양방향 소통이 새로움</td></tr>
<tr><td>47</td><td><a href='https://arxiv.org/abs/2612.16958'>PhysDuo: Learning Self and Pairwise Contact Dynamics for Compositional Multi-Object Simulation</a></td><td>58</td><td>7</td><td>World Model</td><td>자기와 쌍별 접촉 동역학을 학습해 조합적 다물체 시뮬레이션을 하는 learned dynamics임</td></tr>
<tr><td>48</td><td><a href='https://arxiv.org/abs/2612.16991'>Goal-Conditioned Successor-Measure Estimation via Absorbing-Atom Factorization</a></td><td>58</td><td>6</td><td>RL</td><td>goal-conditioned successor measure 추정의 absorbing-atom 분해, 장기 goal-reaching 이론으로 RL 연관 있음</td></tr>
<tr><td>49</td><td><a href='https://arxiv.org/abs/2612.16265'>Equations, Not Networks: LLM-Written Robot Models for Data-Efficient Control from One Video</a></td><td>58</td><td>6</td><td>Control</td><td>LLM이 영상 하나로 미분 가능 물리 모델을 방정식으로 작성함. 아이디어가 새로우나 단순 시스템 중심임</td></tr>
<tr><td>50</td><td><a href='https://arxiv.org/abs/2612.15791'>EgoStage: Scene-Grounded Egocentric Video and 3D Hand Motion Generation</a></td><td>58</td><td>5</td><td>Video</td><td>장면에 grounded된 egocentric 영상과 3D 손 동작 생성으로 조작 데이터와 연결됨</td></tr>
<tr><td>51</td><td><a href='https://arxiv.org/abs/2612.16424'>Casual Exo2Ego: From Third-Person Recordings to First-Person Videos</a></td><td>58</td><td>5</td><td>Video</td><td>3인칭 영상에서 1인칭 영상을 생성하는 exo2ego로 인간 영상 활용과 연결됨</td></tr>
<tr><td>52</td><td><a href='https://arxiv.org/abs/2612.17126'>Boosting Driving World Models with LiDAR Supervision</a></td><td>58</td><td>5</td><td>World Model</td><td>driving world model에 LiDAR 감독 추가, 유용하나 module 추가 성격임</td></tr>
<tr><td>53</td><td><a href='https://arxiv.org/abs/2612.16385'>DriveSurgeon: LLM Agents Repair Autonomous Driving Policies by Weight Space Editing</a></td><td>58</td><td>5</td><td>Autonomous Driving</td><td>LLM agent가 weight 편집으로 주행 policy를 수리함. 새 시도이나 검증 범위 좁음</td></tr>
<tr><td>54</td><td><a href='https://arxiv.org/abs/2612.16076'>Video-CER: Annotation-Free Grounded Video Understanding via Counterfactual Evidence Rewards</a></td><td>58</td><td>3</td><td>Video</td><td>counterfactual evidence reward로 라벨 없이 grounded video QA를 학습하는 아이디어임</td></tr>
<tr><td>55</td><td><a href='https://arxiv.org/abs/2612.17285'>Do Generators Think in Pixels? Locating Reasoning in Image and Video Generators</a></td><td>58</td><td>3</td><td>Generative</td><td>생성기 내부에서 추론 위치를 분석, 흥미로운 해석 연구임</td></tr>
<tr><td>56</td><td><a href='https://arxiv.org/abs/2612.16075'>OnCue: Reusing a Humanoid Whole-Body Policy for Precision Manipulation</a></td><td>57</td><td>7</td><td>Humanoid</td><td>whole-body policy를 재학습 없이 정밀 조작에 재사용함. 실용적이나 증분적임</td></tr>
<tr><td>57</td><td><a href='https://arxiv.org/abs/2612.16040'>When Does Tracking Error Matter in UMI? An Empirical Study of Pose Noise and Manipulation Performance</a></td><td>56</td><td>8</td><td>Manipulation</td><td>UMI의 포즈 추적 오차가 조작 성능에 미치는 영향을 실증 분석함. 데이터 품질 관점에서 유용함</td></tr>
<tr><td>58</td><td><a href='https://arxiv.org/abs/2612.16675'>SHEAR: Shaping Contact-Rich Assembly Policies with 1-DOF Compressive Force Feedback at Demonstration Time</a></td><td>56</td><td>8</td><td>Imitation Learning</td><td>1-DOF 힘 피드백 demo 수집 인터페이스임. 데이터 품질 개선 아이디어임</td></tr>
<tr><td>59</td><td><a href='https://arxiv.org/abs/2612.16464'>AssetWeave: Closing the Asset-to-Data Loop for Contact-Rich Robot Learning</a></td><td>56</td><td>7</td><td>Manipulation</td><td>sim 자산과 데이터 루프를 닫는 접촉 조작 학습 파이프라인임</td></tr>
<tr><td>60</td><td><a href='https://arxiv.org/abs/2612.17072'>From My Robot to Yours: Turning Local Experience into Transferable Robot Skills</a></td><td>56</td><td>7</td><td>Robot Skills</td><td>로컬 경험을 다른 embodiment로 전이하는 스킬임</td></tr>
<tr><td>61</td><td><a href='https://arxiv.org/abs/2612.17172'>PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent</a></td><td>56</td><td>7</td><td>VLA</td><td>실시간 open-world robot-use agent임. 증분적 시스템임</td></tr>
<tr><td>62</td><td><a href='https://arxiv.org/abs/2612.17317'>CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids</a></td><td>56</td><td>7</td><td>Humanoid</td><td>표준 인터페이스로 미지 휴머노이드 모션 추적 zero-shot임</td></tr>
<tr><td>63</td><td><a href='https://arxiv.org/abs/2612.17206'>Warp Your View, Rethink Your Action: Geometry-Predictive VLA for Fine-Grained UAV Navigation</a></td><td>56</td><td>6</td><td>VLA</td><td>기하 예측 VLA로 UAV 내비게이션함</td></tr>
<tr><td>64</td><td><a href='https://arxiv.org/abs/2612.17344'>SoPhy: Physically Plausible Video Generation via Self-Distillation</a></td><td>56</td><td>4</td><td>Video</td><td>self-distillation으로 물리적 타당성 영상 생성, 외부 지식 없이 개선함</td></tr>
<tr><td>65</td><td><a href='https://arxiv.org/abs/2612.16642'>LoopROS: A Deployable Embodied Recursive Self-Improvement Framework Based on Logical and Physical Constraints</a></td><td>55</td><td>8</td><td>Embodied AI</td><td>논리·물리 제약 기반 실로봇 자기 개선 프레임워크임</td></tr>
<tr><td>66</td><td><a href='https://arxiv.org/abs/2612.15864'>Analytic policy gradients for contact-rich loco-manipulation in soft robots</a></td><td>55</td><td>7</td><td>RL</td><td>접촉 많은 소프트 로봇 loco-manipulation에 analytic policy gradient 적용함. 통념에 반하는 결과임</td></tr>
<tr><td>67</td><td><a href='https://arxiv.org/abs/2612.16723'>SOPAN: Turning Scene Understanding into Aerial Object Navigation</a></td><td>55</td><td>7</td><td>Navigation</td><td>장면 이해 기반 항공 목표 탐색 내비게이션임</td></tr>
<tr><td>68</td><td><a href='https://arxiv.org/abs/2612.17334'>Generative Action Synthesis: Inferring Robot Actions from Kinematic Demonstrations</a></td><td>55</td><td>7</td><td>Dexterous Manipulation</td><td>운동학 demo에서 로봇 행동을 추론하는 생성 합성임</td></tr>
<tr><td>69</td><td><a href='https://arxiv.org/abs/2612.16466'>OmniSG: Omni-modal Scene Graph Parser</a></td><td>55</td><td>6</td><td>Scene Graph</td><td>omni-modal scene graph parser로 scene graph 주제와 직접 연결됨</td></tr>
<tr><td>70</td><td><a href='https://arxiv.org/abs/2612.16572'>Robust 3D Spatial Reasoning under Point-Cloud Degradation: From Diagnosis to Geometry-Anchored Visual Token Restoration</a></td><td>55</td><td>6</td><td>Embodied AI</td><td>점군 열화 하에서 3D 공간 추론을 진단하고 복원해 embodied spatial reasoning과 연결됨</td></tr>
<tr><td>71</td><td><a href='https://arxiv.org/abs/2612.17272'>FACT: Curating Learned Dynamics for MPPI When Most Logs Are Wrong</a></td><td>55</td><td>6</td><td>Control</td><td>잘못된 로그 속 동역학 선별 MPPI임. 문제 설정 흥미로움</td></tr>
<tr><td>72</td><td><a href='https://arxiv.org/abs/2612.15683'>FORM-HOI: A Large-Scale 4D Dataset and Markerless Pipeline for Human-Object Interactions</a></td><td>55</td><td>5</td><td>3D Vision</td><td>대규모 4D 인간-물체 상호작용 데이터셋과 마커리스 파이프라인으로 모방 학습에 쓸 수 있음</td></tr>
<tr><td>73</td><td><a href='https://arxiv.org/abs/2612.17010'>CoAct: Contact-Grounded Human-Scene Interaction Synthesis with Agent Guidance</a></td><td>55</td><td>4</td><td>Embodied AI</td><td>agent 유도 human-scene interaction 합성, 접촉 기반이나 애니메이션 중심임</td></tr>
<tr><td>74</td><td><a href='https://arxiv.org/abs/2612.17232'>EfficientStream: Towards Real-Time Streaming Video Understanding on Mobile Devices</a></td><td>55</td><td>4</td><td>Video</td><td>모바일 streaming video LLM 효율화, 장기 검색과 발화 시점 포함함</td></tr>
<tr><td>75</td><td><a href='https://arxiv.org/abs/2612.15943'>Look Ahead, Speak Once: Latent Reasoning Distilled from Privileged Solver Plans for Long-Horizon Visual Puzzles</a></td><td>55</td><td>4</td><td>Multimodal</td><td>특권 solver 계획을 잠재 추론으로 증류함. 장기 시각 퍼즐 에이전트에 흥미로움</td></tr>
<tr><td>76</td><td><a href='https://arxiv.org/abs/2612.16794'>Prefix-Aligned Self-Training for Streaming Video Question Answering</a></td><td>55</td><td>3</td><td>Video</td><td>streaming video QA에서 답할 시점을 판단하도록 self-training하는 접근임</td></tr>
<tr><td>77</td><td><a href='https://arxiv.org/abs/2612.17162'>DONK: Multiplayer World Models with Generative World State</a></td><td>55</td><td>3</td><td>World Model</td><td>다인 world model에 생성형 world state 도입, 게임 도메인 중심임</td></tr>
<tr><td>78</td><td><a href='https://arxiv.org/abs/2612.16065'>Hold with a Plate, Act with Two Digits: An Asymmetric Hand for Supported Dexterity</a></td><td>54</td><td>7</td><td>Robot Hand</td><td>지지형 dexterity 개념의 비대칭 손 설계임. 문제 정식화는 새로우나 하드웨어 범위 한정임</td></tr>
<tr><td>79</td><td><a href='https://arxiv.org/abs/2612.16436'>ReasonGrasp: Grounded Vision-Language Reasoning for Constraint-Aware and Multi-Stage Task-Oriented Grasping</a></td><td>54</td><td>7</td><td>Manipulation</td><td>VLM 추론과 기하를 결합한 task-oriented grasping임. 증분적임</td></tr>
<tr><td>80</td><td><a href='https://arxiv.org/abs/2612.16041'>BodyHarness: An Efficient Path Toward General-Purpose Humanoid Autonomy</a></td><td>52</td><td>7</td><td>Humanoid</td><td>VLM 기반 휴머노이드 자율성 프레임워크임. 새 embodiment 이식 효율을 강조하나 엔지니어링 성격임</td></tr>
<tr><td>81</td><td><a href='https://arxiv.org/abs/2612.16163'>Efficient mmWave Perception for Through-Occlusion Robotic Retrieval</a></td><td>52</td><td>7</td><td>Manipulation</td><td>mmWave로 가림 환경 검색·파지함. 센서 시스템 중심임</td></tr>
<tr><td>82</td><td><a href='https://arxiv.org/abs/2612.16268'>Interactive Navigation for Open-Vocabulary Object Goals in Cluttered Environments</a></td><td>52</td><td>7</td><td>Navigation</td><td>어수선한 환경의 상호작용 ObjectNav임. 증분적 시스템임</td></tr>
<tr><td>83</td><td><a href='https://arxiv.org/abs/2612.17331'>DexReach: GPU-Accelerated, Task-Driven Whole-Body Grasp and Contact-Aware Motion Generation with Online Safety Filtering</a></td><td>52</td><td>7</td><td>Manipulation</td><td>GPU 가속 전신 파지·접촉 모션 생성임. 엔지니어링 중심임</td></tr>
<tr><td>84</td><td><a href='https://arxiv.org/abs/2612.16279'>Informing the Base Policy with Manipulator State for Coordinated Quadrupedal Loco-Manipulation</a></td><td>52</td><td>6</td><td>Loco-manipulation</td><td>사족 로봇 base policy에 manipulator 상태를 입력함. 작은 설계 변경임</td></tr>
<tr><td>85</td><td><a href='https://arxiv.org/abs/2612.16392'>TrackBack: Improving Humanoid Motion Executability via Closed-Loop Execution Feedback</a></td><td>52</td><td>6</td><td>Humanoid</td><td>폐루프 실행 피드백으로 휴머노이드 모션 실행 가능성을 높임</td></tr>
<tr><td>86</td><td><a href='https://arxiv.org/abs/2612.17324'>PhysHow: Grounding Procedural Knowledge into Physical Experience</a></td><td>52</td><td>6</td><td>Embodied AI</td><td>절차 지식을 물리 경험에 연결함. 접근 흥미로우나 불확실함</td></tr>
<tr><td>87</td><td><a href='https://arxiv.org/abs/2612.16728'>Mitigating Feature Suppression in JEPA through Temporal Discrimination and Difficulty Prediction</a></td><td>52</td><td>4</td><td>Representation</td><td>JEPA의 feature suppression을 시간 판별로 완화해 world model 표현 학습과 연결됨</td></tr>
<tr><td>88</td><td><a href='https://arxiv.org/abs/2612.16782'>Grog3D: 3D Grounded Generation of Complete Scenes from Sparse Views</a></td><td>52</td><td>4</td><td>3D Vision</td><td>sparse view에서 가려진 부분까지 채우는 grounded 3D 장면 생성임</td></tr>
<tr><td>89</td><td><a href='https://arxiv.org/abs/2612.16628'>Actions Have Consequences: Policy Causality in MDPs</a></td><td>52</td><td>3</td><td>RL</td><td>MDP에서 policy causality를 정의하는 형식적 접근으로 causal reasoning과 이어질 수 있으나 이론 위주임</td></tr>
<tr><td>90</td><td><a href='https://arxiv.org/abs/2612.17065'>CurlScore: Non-Conservative Geometry for OOD Detection in Diffusion Models</a></td><td>52</td><td>2</td><td>Generative</td><td>diffusion score의 curl로 OOD 탐지하는 새 관점이나 로봇 연결 약함</td></tr>
<tr><td>91</td><td><a href='https://arxiv.org/abs/2612.17128'>Natural Emergence of Cross-Modal Features in VLM Residual Streams</a></td><td>52</td><td>2</td><td>Multimodal</td><td>VLM residual stream의 cross-modal feature 분석, 해석 연구로 흥미로움</td></tr>
<tr><td>92</td><td><a href='https://arxiv.org/abs/2612.15631'>Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation</a></td><td>52</td><td>1</td><td>Multimodal</td><td>SVG 코드 하나로 vision-language-audio를 통합 생성하는 시도로 참신하나 로보틱스 연결은 약함</td></tr>
<tr><td>93</td><td><a href='https://arxiv.org/abs/2612.16223'>LabFixer: A Policy-Agnostic Execution Framework for Reliable Embodied Manipulation in Biomedical Laboratories</a></td><td>50</td><td>7</td><td>Manipulation</td><td>생의학 실험실용 policy-agnostic 실행 프레임워크임. 응용 시스템임</td></tr>
<tr><td>94</td><td><a href='https://arxiv.org/abs/2612.16633'>PhAIL: Real-Robot Policy Benchmarking from First Principles</a></td><td>50</td><td>7</td><td>Benchmark</td><td>실로봇 policy 벤치마킹 방법론임. 평가 설계 중심임</td></tr>
<tr><td>95</td><td><a href='https://arxiv.org/abs/2612.16936'>MIRACLE: A Benchmark for Robot Imitation from Actionless Demonstrations under Embodiment Shift</a></td><td>50</td><td>7</td><td>Imitation Learning</td><td>embodiment shift 하 actionless 모방 벤치마크임</td></tr>
<tr><td>96</td><td><a href='https://arxiv.org/abs/2612.16264'>Reflexshield: force-estimated action blending for compliant humanoid control</a></td><td>50</td><td>6</td><td>Humanoid</td><td>힘 추정 기반 반사 안전 레이어임. 고정 policy 위 부가 모듈임</td></tr>
<tr><td>97</td><td><a href='https://arxiv.org/abs/2612.16456'>Adaptive Fast-Slow UAV Navigation with Scene Complexity Awareness</a></td><td>50</td><td>6</td><td>Navigation</td><td>장면 복잡도에 따라 UAV VLN 추론을 fast-slow로 전환함. 효율 개선 위주임</td></tr>
<tr><td>98</td><td><a href='https://arxiv.org/abs/2612.16551'>RayCal: Calibrating Generic Ray Models for Any Camera from Video in the Wild</a></td><td>50</td><td>5</td><td>3D Vision</td><td>영상만으로 임의 카메라의 ray map을 보정하는 target-free calibration으로 실용적임</td></tr>
<tr><td>99</td><td><a href='https://arxiv.org/abs/2612.16377'>Vfly: Learning Visual Dynamics for Drone Flight</a></td><td>50</td><td>5</td><td>World Model</td><td>드론 비행 시각 동역학 학습임. 응용 범위 한정임</td></tr>
<tr><td>100</td><td><a href='https://arxiv.org/abs/2612.16406'>WorldWithin: Native 3D Scene Generation in World Space with Video Diffusion Priors</a></td><td>50</td><td>4</td><td>3D Vision</td><td>video diffusion prior로 world space에서 직접 3D 장면을 생성함</td></tr>
<tr><td>101</td><td><a href='https://arxiv.org/abs/2612.16585'>HandsInMotion: Anatomy-Guided Diffusion for Text- and Body-Conditioned 3D Hand Motion Synthesis</a></td><td>50</td><td>4</td><td>Generation</td><td>해부학 prior 기반 손 동작 생성으로 dexterous 데이터와 약하게 연결됨</td></tr>
<tr><td>102</td><td><a href='https://arxiv.org/abs/2612.17342'>MAGE: Metric Agentic Geometry Estimation using Accidental Rulers</a></td><td>50</td><td>4</td><td>3D Vision</td><td>accidental ruler로 metric scale 추정, 로봇 지각에 쓸모 있음</td></tr>
<tr><td>103</td><td><a href='https://arxiv.org/abs/2612.17100'>Predictive Dual Ascent for Safe Reinforcement Learning</a></td><td>50</td><td>4</td><td>RL</td><td>예측적 dual ascent로 safe RL 진동 완화, 로봇 safe RL에 적용 가능함</td></tr>
<tr><td>104</td><td><a href='https://arxiv.org/abs/2612.17071'>DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation</a></td><td>50</td><td>4</td><td>World Model</td><td>agentic 주행 world model 생성·시뮬레이션임</td></tr>
<tr><td>105</td><td><a href='https://arxiv.org/abs/2612.16139'>MirR3R: Enabling Mirror Reflection Understanding in Feed-Forward 3D Reconstruction</a></td><td>50</td><td>3</td><td>3D Vision</td><td>거울 반사를 다루는 feed-forward 3D 복원으로 새 문제 설정임</td></tr>
<tr><td>106</td><td><a href='https://arxiv.org/abs/2612.16863'>Self-Rendered Conditioning: Video Diffusion Models Predict the Depth to Control Their Own Camera</a></td><td>50</td><td>3</td><td>Video</td><td>영상 모델이 스스로 depth를 예측해 카메라를 제어하는 conditioning 기법임</td></tr>
<tr><td>107</td><td><a href='https://arxiv.org/abs/2612.17271'>Intervened partial replay for multi-turn agent trajectory repair</a></td><td>50</td><td>3</td><td>AI</td><td>multi-turn agent 실패 궤적을 개입된 부분 replay로 복구하는 방법으로 failure recovery 관점과 닿으나 LLM agent 한정임</td></tr>
<tr><td>108</td><td><a href='https://arxiv.org/abs/2612.16641'>OT-Steering: Inference-time Scaling and Steering of Diffusion Models Via Optimal Transport</a></td><td>50</td><td>2</td><td>Generation</td><td>diffusion inference-time steering을 optimal transport로 확장해 test-time scaling과 연결됨</td></tr>
<tr><td>109</td><td><a href='https://arxiv.org/abs/2612.17246'>Understanding and Harnessing Latent Knowledge in Large Foundation Models</a></td><td>50</td><td>2</td><td>Multimodal</td><td>foundation model 내 latent knowledge 활용, 일반론적 분석임</td></tr>
<tr><td>110</td><td><a href='https://arxiv.org/abs/2612.16785'>Optimizer State as Implicit Protection Against Catastrophic Forgetting</a></td><td>50</td><td>2</td><td>LG</td><td>optimizer 상태가 forgetting을 막는다는 관찰, continual learning에 시사점 있음</td></tr>
<tr><td>111</td><td><a href='https://arxiv.org/abs/2612.17207'>Algebraic Velocity Fields: Structured Neural Parameterizations for Flow Matching</a></td><td>50</td><td>2</td><td>Generative</td><td>flow matching velocity를 대수적 구조로 매개변수화하는 생성모델 기법으로 policy 생성에 응용 여지 있음</td></tr>
<tr><td>112</td><td><a href='https://arxiv.org/abs/2612.16461'>Brain-VPA: A Unified Eight-Part Cortico-Cerebellar Architecture for Multi-Rate Embodied Control</a></td><td>48</td><td>7</td><td>VLA</td><td>다중 주기 뇌 영감 VLA 아키텍처임. 설계 주장 위주이고 근거 불확실함</td></tr>
<tr><td>113</td><td><a href='https://arxiv.org/abs/2612.16581'>CDO: Conditioning Deformation Operators for Adaptive Multi-Task Trajectory Generation</a></td><td>48</td><td>6</td><td>Planning</td><td>조건부 변형 연산자로 다중 과제 궤적 생성함</td></tr>
<tr><td>114</td><td><a href='https://arxiv.org/abs/2612.16671'>BriLL: Bridging the Perception Gap in LiDAR Height Maps for Humanoid Locomotion</a></td><td>48</td><td>5</td><td>Humanoid</td><td>LiDAR 높이맵 인지 격차 보정으로 휴머노이드 보행함. 증분적임</td></tr>
<tr><td>115</td><td><a href='https://arxiv.org/abs/2612.17174'>MM-SkillBench &amp; MM-SkillRouter: Benchmarking and Routing Multimodal Skills for Agents</a></td><td>48</td><td>3</td><td>NLP</td><td>멀티모달 skill 라우팅 benchmark와 baseline, benchmark 성격 강함</td></tr>
<tr><td>116</td><td><a href='https://arxiv.org/abs/2612.17240'>PRIMA: Plausible Human-Object-Scene Reconstruction with Interaction-Guided Multi-modal Agents</a></td><td>48</td><td>3</td><td>3D Vision</td><td>단일 사진 인간-물체-장면 복원, agent 기반 파이프라인임</td></tr>
<tr><td>117</td><td><a href='https://arxiv.org/abs/2612.15740'>SuBitKV: Sub-Bit KV Cache Compression for Autoregressive Video Generation</a></td><td>48</td><td>2</td><td>Video</td><td>자기회귀 영상 생성의 KV cache를 1비트 미만으로 압축하는 효율화임</td></tr>
<tr><td>118</td><td><a href='https://arxiv.org/abs/2612.17336'>Agentic Video Motion Editing with Point Tracks</a></td><td>48</td><td>2</td><td>Video</td><td>point track 기반 agentic 영상 motion 편집, 생성 응용임</td></tr>
<tr><td>119</td><td><a href='https://arxiv.org/abs/2612.16354'>HeCo: Fast-Slow Hebbian Co-Processors for Frozen Language Models: Compositional State Tracking with Single-Token Answers and Optimizer-Free Updates</a></td><td>48</td><td>2</td><td>LG</td><td>frozen LM용 Hebbian 보조 memory로 상태 추적, memory 관점 흥미로움</td></tr>
<tr><td>120</td><td><a href='https://arxiv.org/abs/2612.17171'>ASSAY: Testing Harness Edits Where the Agent Fails</a></td><td>48</td><td>2</td><td>NLP</td><td>agent harness 수정을 실패 지점에서 검증, 실패 기반 개선 아이디어임</td></tr>
<tr><td>121</td><td><a href='https://arxiv.org/abs/2612.15632'>When Do Two Hops Suffice?Learning Reusable Composition in Looped Transformers</a></td><td>48</td><td>0</td><td>LG</td><td>looped Transformer의 합성 일반화 분석, 이론적 흥미 있음</td></tr>
<tr><td>122</td><td><a href='https://arxiv.org/abs/2612.17229'>A Judge Is All You Need: Adding Control to Editing Models without Paired Data</a></td><td>47</td><td>1</td><td>Generative</td><td>paired data 없이 judge로 편집 제어 추가, 아이디어는 괜찮으나 로봇 무관함</td></tr>
<tr><td>123</td><td><a href='https://arxiv.org/abs/2612.15818'>Healing Unlocks Deep Cross-Layer KV Cache Compression</a></td><td>47</td><td>1</td><td>NLP</td><td>cross-layer KV cache 압축, 효율적 추론이나 LLM 한정임</td></tr>
<tr><td>124</td><td><a href='https://arxiv.org/abs/2612.16977'>Learning Vacancy Flow Fields for Clearance-Aware Online 3D Navigation with Directional Continuity</a></td><td>46</td><td>6</td><td>Navigation</td><td>Vacancy Flow 3D 내비게이션 표현임. 새 표현이나 범위 한정임</td></tr>
<tr><td>125</td><td><a href='https://arxiv.org/abs/2612.16400'>B-MEM: Belief-Grounded Procedural Knowledge Use for LLM Agents</a></td><td>46</td><td>2</td><td>NLP</td><td>belief 기반으로 과거 경험의 절차 지식을 쓰는 agent memory 방법으로 memory 관점에서 일부 관련됨</td></tr>
<tr><td>126</td><td><a href='https://arxiv.org/abs/2612.16560'>Context-Aware Intrinsic Reward for LLM Exploration</a></td><td>46</td><td>2</td><td>RL</td><td>LLM RL 탐색을 위한 context 인지 intrinsic reward로 RL 탐색 문제에 일부 일반화 가능함</td></tr>
<tr><td>127</td><td><a href='https://arxiv.org/abs/2612.17346'>Code as Pixels: Language Model Programs for Better Image Diffusion</a></td><td>46</td><td>1</td><td>Generative</td><td>LM 프로그램으로 레이아웃 후 diffusion 렌더링, 구성적 접근임</td></tr>
<tr><td>128</td><td><a href='https://arxiv.org/abs/2612.16380'>Volume Pose Transformer: Ambiguity-Aware Volumetric Correspondence for 6D Pose Estimation</a></td><td>45</td><td>5</td><td>3D Vision</td><td>volume 기반 대응으로 6D pose 추정을 개선하며 조작에 쓸 수 있음</td></tr>
<tr><td>129</td><td><a href='https://arxiv.org/abs/2612.16873'>Preserving Open-Vocabulary Semantics in Binary Head One-Stage Detectors</a></td><td>45</td><td>5</td><td>CV</td><td>엣지 로봇용 binary head open-vocabulary 검출 의미 보존임</td></tr>
<tr><td>130</td><td><a href='https://arxiv.org/abs/2612.16721'>NeuSOGA2.5D: Multi-View Neuro-Symbolic Implicit Geometric Abstraction</a></td><td>45</td><td>4</td><td>3D Vision</td><td>neuro-symbolic 암시적 기하 추상으로 sparse view 복원을 다룸</td></tr>
<tr><td>131</td><td><a href='https://arxiv.org/abs/2612.15805'>UDH: Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting</a></td><td>45</td><td>3</td><td>3D Vision</td><td>sparse-view 3DGS의 불확실성 기반 depth 가설 제안임</td></tr>
<tr><td>132</td><td><a href='https://arxiv.org/abs/2612.16058'>Point or Abstain: A Benchmark and Training-Free Method for Part Grounding with LVLMs</a></td><td>45</td><td>3</td><td>Multimodal</td><td>part grounding과 abstain 판단을 다루며 조작 대상 부위 인식과 약하게 연결됨</td></tr>
<tr><td>133</td><td><a href='https://arxiv.org/abs/2612.16240'>BRepAssemblyLLM: Reasoning over BReps for Executable CAD Assembly</a></td><td>45</td><td>3</td><td>Multimodal</td><td>B-rep 기반 CAD 조립 LLM으로 조립 추론과 약하게 연결됨</td></tr>
<tr><td>134</td><td><a href='https://arxiv.org/abs/2612.16999'>Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision</a></td><td>45</td><td>3</td><td>3D Vision</td><td>video DiT에 SfM 지도로 camera adapter를 붙여 novel view synthesis함</td></tr>
<tr><td>135</td><td><a href='https://arxiv.org/abs/2612.16148'>Adaptive Memory-Augmented Large Multimodal Model for Unified Video Segmentation and Understanding</a></td><td>45</td><td>2</td><td>Video</td><td>메모리 증강 LMM으로 영상 분할과 이해를 통합함</td></tr>
<tr><td>136</td><td><a href='https://arxiv.org/abs/2612.16199'>Do Motion Representations Actually Capture Motion?</a></td><td>45</td><td>2</td><td>Video</td><td>motion representation이 실제 움직임을 담는지 진단하는 분석임</td></tr>
<tr><td>137</td><td><a href='https://arxiv.org/abs/2612.16726'>When Reasoning Overrides Seeing: Diagnosing Conflicts Between Visual Evidence and Reasoning Chains in Multimodal Judges</a></td><td>45</td><td>2</td><td>Multimodal</td><td>추론 chain이 시각 증거를 덮는 judge 실패를 진단함</td></tr>
<tr><td>138</td><td><a href='https://arxiv.org/abs/2612.16838'>TimeResGS: Temporally Resamplable 4D Gaussian Splatting for Volumetric Video</a></td><td>45</td><td>2</td><td>3D Vision</td><td>시간 재샘플링 가능한 4D Gaussian volumetric video임</td></tr>
<tr><td>139</td><td><a href='https://arxiv.org/abs/2612.16930'>CARTER: Capability-Aware Reinforcement for Tool-Efficient visual Reasoning</a></td><td>45</td><td>2</td><td>Multimodal</td><td>tool 과다 사용을 줄이는 capability-aware RL임</td></tr>
<tr><td>140</td><td><a href='https://arxiv.org/abs/2612.15898'>Agentic Skill Attribution via Causal Graph Discovery</a></td><td>45</td><td>2</td><td>LG</td><td>agent skill 문서의 기여도를 causal graph discovery로 귀속하는 시도로 causal 관점은 유의미함</td></tr>
<tr><td>141</td><td><a href='https://arxiv.org/abs/2612.16349'>Frame Attention: Frame-Aware Sparse Attention for Efficient Video Diffusion</a></td><td>45</td><td>1</td><td>Video</td><td>video diffusion용 frame-aware sparse attention 효율화임</td></tr>
<tr><td>142</td><td><a href='https://arxiv.org/abs/2612.17123'>Drift Rehearsal: Learning Error Compensation for Multi-Turn Image Editing</a></td><td>45</td><td>1</td><td>Generative</td><td>multi-turn 편집의 오차 누적 보정 학습, 이미지 편집 한정임</td></tr>
<tr><td>143</td><td><a href='https://arxiv.org/abs/2612.17345'>VITRO: Extracting Objects Sealed in Refractive Containers with Gaussian Ray Tracing</a></td><td>45</td><td>1</td><td>3D Vision</td><td>굴절 용기 속 물체의 Gaussian ray tracing, 특수 응용임</td></tr>
<tr><td>144</td><td><a href='https://arxiv.org/abs/2612.15750'>Unsupervised Compositional Generalization with Linear Additive Energy Models</a></td><td>45</td><td>1</td><td>LG</td><td>additive energy 기반 비지도 조합 일반화, 표현 학습 이론임</td></tr>
<tr><td>145</td><td><a href='https://arxiv.org/abs/2612.15928'>LoopBit: Low-Bit Looped LLMs Whose Loops Learn to Refine</a></td><td>45</td><td>1</td><td>LG</td><td>저비트 looped LLM, 효율 추론이나 LLM 한정임</td></tr>
<tr><td>146</td><td><a href='https://arxiv.org/abs/2612.16330'>Perturbing the Path: Hard-Clock Flow Matching as a Limited-Data Regularizer</a></td><td>45</td><td>1</td><td>Generative</td><td>flow matching 제한 데이터 regularizer, 아이디어 있으나 일반 생성 모델임</td></tr>
<tr><td>147</td><td><a href='https://arxiv.org/abs/2612.16449'>Generative Search Steps for Black-Box Optimization</a></td><td>45</td><td>1</td><td>Generative</td><td>생성 모델 기반 black-box 최적화 탐색 step, 방법론적 시도임</td></tr>
<tr><td>148</td><td><a href='https://arxiv.org/abs/2612.17084'>Fixed Memory, Long Context: Semantic Gravity Fields for Unmodified Language Models</a></td><td>45</td><td>1</td><td>NLP</td><td>고정 메모리로 장문 context를 다루는 KV cache 대안 평가로 efficient inference 관점에서 일부 관련됨</td></tr>
<tr><td>149</td><td><a href='https://arxiv.org/abs/2612.17319'>On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses in Reasoning Models</a></td><td>45</td><td>0</td><td>NLP</td><td>OPSD에서 사고 붕괴 원인을 분석함. 추론 모델 대상이라 로봇 연관 없음</td></tr>
<tr><td>150</td><td><a href='https://arxiv.org/abs/2612.16210'>Adaptive Arbitration in Command Space for Target Following Under Passability Mismatch</a></td><td>44</td><td>6</td><td>Navigation</td><td>보행 로봇 target following의 command 공간 중재임. 증분적임</td></tr>
<tr><td>151</td><td><a href='https://arxiv.org/abs/2612.17213'>Encoding Best-First Search for Temporal Planning into Reinforcement Learning (Extended Version)</a></td><td>44</td><td>2</td><td>RL</td><td>temporal planning의 best-first search를 RL에 인코딩하는 heuristic 학습 연구로 planning과 RL 접점임</td></tr>
<tr><td>152</td><td><a href='https://arxiv.org/abs/2612.17231'>Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents</a></td><td>44</td><td>2</td><td>NLP</td><td>tool-calling agent에 typed plan 표현과 가벼운 judge 검증을 도입한 계획 표현 연구임</td></tr>
<tr><td>153</td><td><a href='https://arxiv.org/abs/2612.15697'>Harness/Model Co-Design at the Architectural Level via Programmable Latent Context</a></td><td>44</td><td>1</td><td>LG</td><td>agent harness와 모델 간 latent context 채널을 프로그래밍 가능하게 하는 co-design 아이디어이나 검증 불명확함</td></tr>
<tr><td>154</td><td><a href='https://arxiv.org/abs/2612.16699'>Under Insufficient Evidence, Decision Models Become Confidently Wrong, and a Decision Sink Fixes It</a></td><td>44</td><td>1</td><td>LG</td><td>근거가 부족할 때 decision model이 과신하는 문제와 decision sink 해법 제시로 신뢰도 관점 유의미함</td></tr>
<tr><td>155</td><td><a href='https://arxiv.org/abs/2612.16729'>Learning to Backpropagate via Coupled Direct Feedback Dynamics</a></td><td>44</td><td>1</td><td>LG</td><td>DFA를 coupled dynamics로 다시 보는 backprop 대안 학습 연구로 이론적 참신성은 있으나 실용성 불명확함</td></tr>
<tr><td>156</td><td><a href='https://arxiv.org/abs/2612.16229'>YOMO: You Only Move Once - Grasping While Moving</a></td><td>42</td><td>6</td><td>Manipulation</td><td>이동 중 파지하는 소프트 그리퍼 전략임. 하드웨어 중심 응용임</td></tr>
<tr><td>157</td><td><a href='https://arxiv.org/abs/2612.15907'>Prompt2Fly: An LLM and Vision-Language Behavior Tree Framework for Autonomous Aerial Transportation</a></td><td>42</td><td>5</td><td>Aerial Robot</td><td>LLM·VLM 행동 트리로 드론 운반 임무 수행함. 시스템 통합 위주임</td></tr>
<tr><td>158</td><td><a href='https://arxiv.org/abs/2612.17077'>L2M-RC: Calibration-Free Language-to-Motion Control under Hardware Variation via Residual Reinforcement Learning</a></td><td>42</td><td>5</td><td>RL</td><td>잔차 RL로 하드웨어 편차 보정하는 언어-모션 제어임</td></tr>
<tr><td>159</td><td><a href='https://arxiv.org/abs/2612.16660'>Training-Free Agent-Object Interaction Video Generation via Target Grounding and Frequency-Selective Guidance</a></td><td>42</td><td>3</td><td>Video</td><td>에이전트-물체 상호작용 영상을 training-free로 생성함</td></tr>
<tr><td>160</td><td><a href='https://arxiv.org/abs/2612.15629'>OOD-Aware Joint Prediction and Planning for Autonomous Driving with Contrastive Learning and Reconstruction-Based Filtering</a></td><td>42</td><td>3</td><td>Autonomous Driving</td><td>OOD 인지 예측·계획 통합이나 모듈 조합 수준임</td></tr>
<tr><td>161</td><td><a href='https://arxiv.org/abs/2612.16841'>Surrogate-Guided Reinforcement Learning for Policy Synthesis in Exoskeleton Assistance</a></td><td>42</td><td>3</td><td>RL</td><td>외골격 보조용 surrogate 유도 RL임. 로봇 조작과 거리 있음</td></tr>
<tr><td>162</td><td><a href='https://arxiv.org/abs/2612.16144'>Film2World: Reconstructing Worlds from Edited Films through Semantic and Geometric Reasoning</a></td><td>42</td><td>2</td><td>3D Vision</td><td>편집된 영화에서 월드를 복원하는 시도이며 활용이 제한적임</td></tr>
<tr><td>163</td><td><a href='https://arxiv.org/abs/2612.16368'>ResiSight: Adapting Decoders to Visual Token Compression via On-Policy Self-Distillation</a></td><td>42</td><td>2</td><td>Multimodal</td><td>visual token 압축에 decoder를 on-policy 증류로 적응시키는 효율화임</td></tr>
<tr><td>164</td><td><a href='https://arxiv.org/abs/2612.16433'>Screenshot or Text Memory for GUI Agents? Public Benchmarks Almost Never Test When Pixels Matter</a></td><td>42</td><td>2</td><td>Multimodal</td><td>GUI agent의 pixel memory 평가 공백을 지적하는 벤치마크 분석임</td></tr>
<tr><td>165</td><td><a href='https://arxiv.org/abs/2612.16519'>Dissecting In-Context Continual Learning Under Passive and Active Non-Stationarity</a></td><td>42</td><td>2</td><td>NLP</td><td>LLM in-context continual 적응 분석, non-stationary 환경 다룸</td></tr>
<tr><td>166</td><td><a href='https://arxiv.org/abs/2612.16776'>The Reset Trap in Reinforcement Learning for Predictive Maintenance</a></td><td>42</td><td>2</td><td>RL</td><td>reset 행동 RL의 함정 분석, 유지보수 응용이나 RL 일반 통찰 있음</td></tr>
<tr><td>167</td><td><a href='https://arxiv.org/abs/2612.15525'>SwiftMem: Towards Lightweight and Efficient Memory for LLM Agents</a></td><td>42</td><td>2</td><td>NLP</td><td>LLM agent 경량 메모리 SwiftMem임. 증분적임</td></tr>
<tr><td>168</td><td><a href='https://arxiv.org/abs/2612.16587'>CF-MoE: Decision-Aligned Credit Factorization for Mixture-of-Experts Agents</a></td><td>42</td><td>2</td><td>RL</td><td>MoE agent policy의 decision 정렬 credit factorization으로 RL credit assignment 개선임</td></tr>
<tr><td>169</td><td><a href='https://arxiv.org/abs/2612.17144'>Learning to Prune: Lifted DFAs for Automated Temporal Planning</a></td><td>42</td><td>2</td><td>AI</td><td>temporal planning을 위해 lifted DFA를 학습해 가지치기하는 planning 효율화로 TAMP와 약하게 연결됨</td></tr>
<tr><td>170</td><td><a href='https://arxiv.org/abs/2612.16102'>Don&#x27;t Waste Tokens: Relaxed Resampling Speculative Decoding (RRSD) for Autoregressive Image Generation</a></td><td>42</td><td>1</td><td>Generation</td><td>speculative decoding 수락 규칙 완화로 효율 개선이나 incremental함</td></tr>
<tr><td>171</td><td><a href='https://arxiv.org/abs/2612.15950'>BOING: Optimizing Bayesian Optimization with Information Geometry</a></td><td>42</td><td>1</td><td>LG</td><td>정보기하로 BO 획득함수 최적화 가속, 방법론 기여 있음</td></tr>
<tr><td>172</td><td><a href='https://arxiv.org/abs/2612.16674'>Better at Tasks, Better at Self-Improvement? Controlling Collateral Regressions in Recursive Self-Improvement via Error Books</a></td><td>42</td><td>1</td><td>LG</td><td>recursive self-improvement에서 부수적 성능 회귀를 error book으로 제어하는 평가 관점이 흥미로우나 범위 제한적임</td></tr>
<tr><td>173</td><td><a href='https://arxiv.org/abs/2612.15968'>MEMO: Memory-Guided Error Momentum for Prompt Optimization in Long-Context Reasoning</a></td><td>42</td><td>1</td><td>NLP</td><td>장문 추론의 prompt 최적화에 memory 기반 오류 momentum을 넣은 test-time learning 기법임</td></tr>
<tr><td>174</td><td><a href='https://arxiv.org/abs/2612.16328'>HarnessWeaver: Continual Self-Improvement through Task-Conditioned Harness Composition and Model Routing</a></td><td>42</td><td>1</td><td>LG</td><td>task 조건 harness 구성과 모델 라우팅으로 지속 자기개선을 노리는 agent 시스템 연구임</td></tr>
<tr><td>175</td><td><a href='https://arxiv.org/abs/2612.16741'>Orbit-Averaged Gradients for Neuro-Symbolic Learning under Reward Symmetry</a></td><td>42</td><td>1</td><td>LG</td><td>neuro-symbolic 학습의 reward symmetry 하 orbit-averaged gradient로 이론적이나 범위 좁음</td></tr>
<tr><td>176</td><td><a href='https://arxiv.org/abs/2612.16508'>Flow Model Post-Training as Representation Distribution Matching</a></td><td>42</td><td>0</td><td>Generation</td><td>flow model post-training을 표현 분포 매칭으로 재정식화함</td></tr>
<tr><td>177</td><td><a href='https://arxiv.org/abs/2612.15895'>Beyond Speedups: Capability, Correctness, and Coverage in Agentic Kernel Generation</a></td><td>42</td><td>0</td><td>LG</td><td>agentic 커널 생성 평가 관점, 평가 논지 위주임</td></tr>
<tr><td>178</td><td><a href='https://arxiv.org/abs/2612.16395'>Thinking is Talking: Looped Transformers Natively Support Latent Communication</a></td><td>42</td><td>0</td><td>NLP</td><td>looped Transformer의 latent 통신 분석임</td></tr>
<tr><td>179</td><td><a href='https://arxiv.org/abs/2612.16310'>Into the Continuum: Efficient Semi-Continuous Diffusion LLMs</a></td><td>42</td><td>0</td><td>NLP</td><td>반연속 확산 LLM 효율임. 로봇 무관함</td></tr>
<tr><td>180</td><td><a href='https://arxiv.org/abs/2612.16238'>When Style Overrides Correctness: Post-Hoc Correctness Strengthening in Reward Models</a></td><td>42</td><td>0</td><td>NLP</td><td>reward model에서 스타일이 정확성을 덮는 문제를 사후 보정하는 방법으로 타당하나 incremental임</td></tr>
<tr><td>181</td><td><a href='https://arxiv.org/abs/2612.17333'>Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?</a></td><td>42</td><td>0</td><td>LG</td><td>agent가 LM을 처음부터 학습시킬 수 있는지 보는 AI 연구 자동화 benchmark임</td></tr>
<tr><td>182</td><td><a href='https://arxiv.org/abs/2612.16100'>DebrisBench: Evaluating and Improving Robotic Grasping and Sorting of Construction and Demolition Waste</a></td><td>40</td><td>6</td><td>Manipulation</td><td>건설 폐기물 파지·분류 벤치마크임. 응용 벤치마크 성격임</td></tr>
<tr><td>183</td><td><a href='https://arxiv.org/abs/2612.15817'>How a Small Pose Term Removes the Local Minima of Image-Based Visual Servoing: A Saddle-Node Analysis of Hybrid 2D/3D Control</a></td><td>40</td><td>4</td><td>Control</td><td>하이브리드 시각 서보잉의 국소 극소 제거를 이론 분석함. 좁은 범위임</td></tr>
<tr><td>184</td><td><a href='https://arxiv.org/abs/2612.16691'>SCOUTS: Multi-rescuee Escorting and Risk Clearance in Unknown Environments under Limited Communication</a></td><td>40</td><td>4</td><td>Multi-robot</td><td>다수 요구조자 호송 다중 로봇 계획임. 고전 계획 중심임</td></tr>
<tr><td>185</td><td><a href='https://arxiv.org/abs/2612.16161'>SCALE3D: An Indoor Real-world Scene Dataset and Benchmark Beyond Room-scale</a></td><td>40</td><td>3</td><td>3D Vision</td><td>층 단위 실내 3D 데이터셋과 벤치마크임</td></tr>
<tr><td>186</td><td><a href='https://arxiv.org/abs/2612.16215'>Enhancing Reinforcement Learning for Autonomous Driving with Outcome-Related Reward Shaping</a></td><td>40</td><td>3</td><td>RL</td><td>자율주행 RL의 결과 기반 reward shaping, incremental 성격임</td></tr>
<tr><td>187</td><td><a href='https://arxiv.org/abs/2612.16897'>WarpVox: Observation-Guided Deformable Voxel Maps for Efficient TSDF Correction after Loop Closure</a></td><td>40</td><td>3</td><td>SLAM</td><td>loop closure 후 TSDF 보정 효율화임. 엔지니어링 성격임</td></tr>
<tr><td>188</td><td><a href='https://arxiv.org/abs/2612.15952'>RF-Keypoint: Continuous Density for Efficient Pose Estimation</a></td><td>40</td><td>2</td><td>CV</td><td>continuous density 기반 keypoint 추정의 범용성 개선임</td></tr>
<tr><td>189</td><td><a href='https://arxiv.org/abs/2612.15958'>AnchorPoser: Real-Time Avatar Video from Noisy Wearables via Physics-Grounded Denoising and Room-Anchored Pose</a></td><td>40</td><td>2</td><td>CV</td><td>웨어러블 센서로 아바타 영상 생성하는 응용형 연구임</td></tr>
<tr><td>190</td><td><a href='https://arxiv.org/abs/2612.16273'>Linguistic and Orientation Anchoring: Diagnosing VLM Failures in Fine-Grained Visual Matching</a></td><td>40</td><td>2</td><td>Multimodal</td><td>VLM의 세밀 시각 매칭 실패 원인을 진단하는 분석임</td></tr>
<tr><td>191</td><td><a href='https://arxiv.org/abs/2612.16948'>MoG: Exploring Efficient 3D Gaussian Splatting with Mixture of Gaussians via Dynamic Routing</a></td><td>40</td><td>2</td><td>3D Vision</td><td>Mixture of Gaussians로 3DGS 메모리를 줄이는 효율화임</td></tr>
<tr><td>192</td><td><a href='https://arxiv.org/abs/2612.17180'>SEAL: An Auditable Evidence-Bottleneck Pipeline for Surgical Video Question Answering</a></td><td>40</td><td>2</td><td>Multimodal</td><td>수술 영상 QA의 증거 병목 파이프라인, 응용 특화임</td></tr>
<tr><td>193</td><td><a href='https://arxiv.org/abs/2612.16824'>When Gradient Agreement Misleads: Cross-Domain Transfer for Parameter-Efficient Adaptation of Grounding DINO</a></td><td>40</td><td>2</td><td>CV</td><td>Grounding DINO의 parameter-efficient adaptation에서 gradient agreement 기반 예산 배분이 오도됨을 보이는 분석임</td></tr>
<tr><td>194</td><td><a href='https://arxiv.org/abs/2612.15938'>Recurrent Vision in Parallel: Spectral Convolutional State Space Models</a></td><td>40</td><td>1</td><td>CV</td><td>spectral SSM 기반 recurrent vision 구조 제안임</td></tr>
<tr><td>195</td><td><a href='https://arxiv.org/abs/2612.16298'>Your OOD Monitor Has Seen These Patients: Group Overlap Miscalibrates Deployment Monitors in Medical Imaging</a></td><td>40</td><td>1</td><td>LG</td><td>의료 OOD 모니터 miscalibration 분석으로 로봇과 무관함</td></tr>
<tr><td>196</td><td><a href='https://arxiv.org/abs/2612.16326'>Beyond Isolated Speedups: Agentic Co-Optimization for VLM Inference</a></td><td>40</td><td>1</td><td>Multimodal</td><td>VLM 추론 가속 기법들을 agent로 공동 최적화함</td></tr>
<tr><td>197</td><td><a href='https://arxiv.org/abs/2612.16195'>Differentiable renewal networks for learning interpretable non-Markovian dynamics</a></td><td>40</td><td>1</td><td>LG</td><td>비마르코프 동역학용 미분가능 renewal network, 해석성 위주임</td></tr>
<tr><td>198</td><td><a href='https://arxiv.org/abs/2612.16829'>What Makes a Good Rubric Reward? Reinforcement Learning for Coding Agents Beyond Correctness</a></td><td>40</td><td>1</td><td>RL</td><td>코딩 agent RL의 rubric reward 분석, 로봇 무관함</td></tr>
<tr><td>199</td><td><a href='https://arxiv.org/abs/2612.17103'>Simulation-Free Schrödinger Bridges on Riemannian Manifolds</a></td><td>40</td><td>1</td><td>Generative</td><td>Riemannian manifold simulation-free Schrödinger bridge, 이론 기여임</td></tr>
<tr><td>200</td><td><a href='https://arxiv.org/abs/2612.16362'>Revision-Ready Memory: What a Note Must Keep So That a Changed Premise Can Be Recomputed</a></td><td>40</td><td>1</td><td>NLP</td><td>변경된 전제 재계산 가능한 메모리 분석임</td></tr>
<tr><td>201</td><td><a href='https://arxiv.org/abs/2612.16090'>ExperienceReaderBench: Diagnosing Whether Language Models Can Apply Supplied Experience</a></td><td>40</td><td>1</td><td>NLP</td><td>제공된 경험을 LM이 적용하는지 진단하는 benchmark로 agent memory와 약하게 연결됨</td></tr>
<tr><td>202</td><td><a href='https://arxiv.org/abs/2612.17124'>RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems</a></td><td>40</td><td>1</td><td>AI</td><td>multi-agent 역할별 memory와 협업 trace 재사용 방법으로 agent memory 연관이 약함</td></tr>
<tr><td>203</td><td><a href='https://arxiv.org/abs/2612.16217'>Uncertainty as an Underconstrained Axis in Lossy Compression</a></td><td>40</td><td>0</td><td>LG</td><td>손실 압축에서 불확실성 축을 다룬 이론적 관점이나 로봇과 무관함</td></tr>
<tr><td>204</td><td><a href='https://arxiv.org/abs/2612.16323'>ForceEdit: Scaling Multi-Turn Image Editing to 1,000 Turns</a></td><td>40</td><td>0</td><td>Generation</td><td>1000회 멀티턴 이미지 편집 안정성 개선임</td></tr>
<tr><td>205</td><td><a href='https://arxiv.org/abs/2612.16496'>Unlocking Compositional Visual Generation via Reinforcement Learning</a></td><td>40</td><td>0</td><td>Generation</td><td>compositional T2I를 위한 online RL 레시피임</td></tr>
<tr><td>206</td><td><a href='https://arxiv.org/abs/2612.17316'>VOLT: 3D Medical Foundation Model for Volumetric Latent Tokenization</a></td><td>40</td><td>0</td><td>CV</td><td>3D 의료 foundation model tokenization, 로봇 무관함</td></tr>
<tr><td>207</td><td><a href='https://arxiv.org/abs/2612.15723'>Teach One Model, Read It in Another: Moving Fine-Tuned Facts Between LLMs Without Training</a></td><td>40</td><td>0</td><td>NLP</td><td>fine-tuned 사실을 LLM 간 이동, 로봇 무관함</td></tr>
<tr><td>208</td><td><a href='https://arxiv.org/abs/2612.15967'>Your Research Loop Is Measuring Noise: Accept Rules for Autonomous Experimentation</a></td><td>40</td><td>0</td><td>LG</td><td>자율 연구 루프의 accept rule 통계, 흥미로우나 로봇 무관함</td></tr>
<tr><td>209</td><td><a href='https://arxiv.org/abs/2612.16137'>Glial-MoE: Learnable expert maintenance for continual mixture-of-experts</a></td><td>40</td><td>0</td><td>LG</td><td>continual MoE expert 유지 controller 학습, 방법론적 시도임</td></tr>
<tr><td>210</td><td><a href='https://arxiv.org/abs/2612.16160'>Can we intervene in a Deep Learning Weather Prediction Model? --- Opportunities and Perspectives</a></td><td>40</td><td>0</td><td>LG</td><td>날씨 예측 모델 개입 가능성 분석, 로봇 무관함</td></tr>
<tr><td>211</td><td><a href='https://arxiv.org/abs/2612.16783'>CARE-OPD: CAlibrated Reward Extrapolation for Multi-Teacher On-Policy Distillation of Flow-Matching Models</a></td><td>40</td><td>0</td><td>Generative</td><td>flow model multi-teacher on-policy distillation reward 보정임</td></tr>
<tr><td>212</td><td><a href='https://arxiv.org/abs/2612.16107'>Language Denoising Objectives Extend the Value of Limited Data</a></td><td>40</td><td>0</td><td>NLP</td><td>언어 denoising 목적이 제한 데이터 가치를 늘림. 로봇 무관함</td></tr>
<tr><td>213</td><td><a href='https://arxiv.org/abs/2612.16478'>Outlier-Preserved Quantization for Speculative Decoding</a></td><td>40</td><td>0</td><td>LG</td><td>추측 디코딩용 양자화임. 효율 연구이나 로봇 무관함</td></tr>
<tr><td>214</td><td><a href='https://arxiv.org/abs/2612.16903'>Probe Hygiene: Same Hidden States, Opposite Probe Conclusions</a></td><td>40</td><td>0</td><td>LG</td><td>linear probe 결론이 hidden state가 같아도 뒤집힐 수 있음을 보이는 분석으로 타당하나 로보틱스 무관함</td></tr>
<tr><td>215</td><td><a href='https://arxiv.org/abs/2612.16905'>Improved Cross Tokenizer Distillation via Sequence Alignment Maximization</a></td><td>40</td><td>0</td><td>NLP</td><td>cross-tokenizer distillation에서 sequence alignment를 개선하는 방법으로 incremental임</td></tr>
<tr><td>216</td><td><a href='https://arxiv.org/abs/2612.17062'>From Contrastive Embeddings to Generative Manifolds: Vocabulary-Free Output Heads for Small Language Models</a></td><td>40</td><td>0</td><td>NLP</td><td>small LM의 vocabulary-free output head로 파라미터 절감을 노리나 검증 범위가 좁음</td></tr>
<tr><td>217</td><td><a href='https://arxiv.org/abs/2612.17189'>Weighted Copula-Veto for Robust and Efficient Layer Pruning of Large Language Models</a></td><td>40</td><td>0</td><td>LG</td><td>layer pruning에 copula 기반 다지표 결합을 도입한 효율화 기법으로 incremental임</td></tr>
<tr><td>218</td><td><a href='https://arxiv.org/abs/2612.15896'>Beyond Debate Collapse: Evidential Aggregation in Multi-Agent Debate under Epistemic Uncertainty</a></td><td>40</td><td>0</td><td>NLP</td><td>multi-agent debate 집계를 evidential 방식으로 바꾼 개선으로 incremental임</td></tr>
<tr><td>219</td><td><a href='https://arxiv.org/abs/2612.17241'>FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning</a></td><td>40</td><td>0</td><td>NLP</td><td>완전 공개 32B 수학 추론 모델 릴리스로 scale 및 공개 기여 위주임</td></tr>
<tr><td>220</td><td><a href='https://arxiv.org/abs/2612.16904'>Simulator-Based Machine Learning for Picking Up and Manipulating Tangled Wires</a></td><td>38</td><td>5</td><td>Manipulation</td><td>시뮬레이터 학습으로 엉킨 전선 집기임. 응용 범위 좁음</td></tr>
<tr><td>221</td><td><a href='https://arxiv.org/abs/2612.16946'>Learning When to Stiffen: Online Spine Impedance Scheduling for Quadrupedal Bounding</a></td><td>38</td><td>4</td><td>Legged</td><td>사족 바운딩의 척추 임피던스 스케줄링임. 좁은 범위임</td></tr>
<tr><td>222</td><td><a href='https://arxiv.org/abs/2612.17096'>Quantised GBP: Information Theoretic Compression For Multi-Robot Communication</a></td><td>38</td><td>4</td><td>Multi-robot</td><td>GBP 통신 압축임. 로봇 학습과 거리 있음</td></tr>
<tr><td>223</td><td><a href='https://arxiv.org/abs/2612.16077'>Soft impedance learning in musculoskeletal simulation enables versatile knee exoskeleton control</a></td><td>38</td><td>3</td><td>Exoskeleton</td><td>근골격 시뮬레이션 기반 무릎 외골격 제어임. 로봇 학습 연관 약함</td></tr>
<tr><td>224</td><td><a href='https://arxiv.org/abs/2612.16239'>State-Grouped Task Memory and Repeated Reads in LLM Agents for Batch Verification</a></td><td>38</td><td>2</td><td>NLP</td><td>agent의 task memory를 상태별로 묶어 중복 읽기를 줄이는 소규모 비교 연구임</td></tr>
<tr><td>225</td><td><a href='https://arxiv.org/abs/2612.15501'>PRISM: Toward Simple, Robust, and Efficient Any-to-Any Multimodal Object Re-Identification</a></td><td>38</td><td>1</td><td>CV</td><td>멀티모달 ReID 구조 단순화 위주의 점진적 개선임</td></tr>
<tr><td>226</td><td><a href='https://arxiv.org/abs/2612.16394'>PaDO: Bridging Sparse Detection and Dense Occupancy for 3D Panoptic Driving Scene Understanding</a></td><td>38</td><td>1</td><td>3D Vision</td><td>자율주행 panoptic occupancy 결합 개선임</td></tr>
<tr><td>227</td><td><a href='https://arxiv.org/abs/2612.17343'>SoundingBoxes: What, When, and Where Sounds Occur in Videos</a></td><td>38</td><td>1</td><td>Multimodal</td><td>소리 what/when/where 통합 과제와 데이터, benchmark 성격임</td></tr>
<tr><td>228</td><td><a href='https://arxiv.org/abs/2612.16026'>Stand Alone, Improve Together: Distributed Error-Aware Collaborative Inference for Edge Large Language Models</a></td><td>38</td><td>1</td><td>NLP</td><td>edge 저비트 LLM 협업 추론, 시스템 위주임</td></tr>
<tr><td>229</td><td><a href='https://arxiv.org/abs/2612.16864'>Tree-MSA: Eliminating Prefix Recomputation in Production-Scale Agent RL with MiniMax Sparse Attention</a></td><td>38</td><td>1</td><td>RL</td><td>agent RL의 prefix 재계산 제거, 시스템 최적화임</td></tr>
<tr><td>230</td><td><a href='https://arxiv.org/abs/2612.17177'>Cauchy-Riemann Regularization for Extrapolation and Structured Representations</a></td><td>38</td><td>1</td><td>LG</td><td>Cauchy-Riemann 정규화로 외삽 표현, 흥미로우나 검증 범위 불명확함</td></tr>
<tr><td>231</td><td><a href='https://arxiv.org/abs/2612.16051'>GUIDE: Error-Guided Masking for Diffusion Refinement of Autoregressive Drafts</a></td><td>38</td><td>1</td><td>NLP</td><td>확산 모델 초안 정제 마스킹임</td></tr>
<tr><td>232</td><td><a href='https://arxiv.org/abs/2612.16069'>What Is a Domain Theory Worth? Data Efficiency of Rule-Compiled Networks Trained by Abductive Local Credit</a></td><td>38</td><td>1</td><td>LG</td><td>규칙을 컴파일한 신경망의 data efficiency 분석으로 neuro-symbolic 이론 성격임</td></tr>
<tr><td>233</td><td><a href='https://arxiv.org/abs/2612.17154'>IsoCal-TTA: Label-Free Online Calibration for Test-Time Adaptation (Student Abstract)</a></td><td>38</td><td>1</td><td>CV</td><td>test-time adaptation의 confidence 보정을 label 없이 하는 student abstract로 소규모임</td></tr>
<tr><td>234</td><td><a href='https://arxiv.org/abs/2612.16694'>Edit What Matters: Context-Aware Sparse Inference for Visual Editing</a></td><td>38</td><td>0</td><td>Generation</td><td>이미지 편집 sparse inference 효율화임</td></tr>
<tr><td>235</td><td><a href='https://arxiv.org/abs/2612.15845'>Adversarial Transferability as a Layerwise Representation Probe in Robust Deep Neural Networks</a></td><td>38</td><td>0</td><td>CV</td><td>adversarial transferability를 layerwise probe로 사용, 분석 성격임</td></tr>
<tr><td>236</td><td><a href='https://arxiv.org/abs/2612.16213'>Early Hallucination Detection in Small Language Models via Confidence Trajectories</a></td><td>38</td><td>0</td><td>NLP</td><td>SLM 환각 조기 탐지, confidence trajectory 활용임</td></tr>
<tr><td>237</td><td><a href='https://arxiv.org/abs/2612.16095'>Teaching Masked Diffusion Language Models to Say Nothing</a></td><td>38</td><td>0</td><td>NLP</td><td>마스크 확산 LM의 abstain 학습임</td></tr>
<tr><td>238</td><td><a href='https://arxiv.org/abs/2612.16437'>Lost in the Canvas: Suppress-Release Decoding Against Length-Induced Degeneration in Diffusion Language Models</a></td><td>38</td><td>0</td><td>NLP</td><td>확산 LM 길이 퇴화 디코딩임</td></tr>
<tr><td>239</td><td><a href='https://arxiv.org/abs/2612.16573'>HopAlign: Test-Time Alignment of Intermediate Executions with Question Structure for Multi-Hop Question Answering</a></td><td>38</td><td>0</td><td>NLP</td><td>multi-hop QA에서 중간 실행을 질문 구조와 test-time에 정렬하는 방식으로 아이디어는 있으나 QA 한정임</td></tr>
<tr><td>240</td><td><a href='https://arxiv.org/abs/2612.15908'>Can Weight-Space Programming Misalign LLMs?</a></td><td>38</td><td>0</td><td>LG</td><td>weight 직접 편집으로 LLM을 misalign할 수 있는지 묻는 안전성 분석임</td></tr>
<tr><td>241</td><td><a href='https://arxiv.org/abs/2612.16233'>SEEK-MATH: Engineering Long-Term Mathematical Research with Humans and AI</a></td><td>38</td><td>0</td><td>AI</td><td>장기 수학 연구를 사람과 AI가 협업하는 시스템 엔지니어링 보고임</td></tr>
<tr><td>242</td><td><a href='https://arxiv.org/abs/2612.16786'>CAMEO: A Black-Box Behavioral Diagnostic for Evaluation-Aware Concealment in Language Models</a></td><td>38</td><td>0</td><td>NLP</td><td>평가 인지 은폐를 black-box로 진단하는 안전성 연구임</td></tr>
<tr><td>243</td><td><a href='https://arxiv.org/abs/2612.17004'>RSIGames-Play: A Receipt-Grounded Framework for Cross-Episode Game Learning, Execution Contracts, and Reproducibility Boundaries</a></td><td>36</td><td>2</td><td>AI</td><td>실시간 게임 agent의 행동 결과 믿음 오류를 receipt로 다루는 프레임워크로 failure 관점 일부 있음</td></tr>
<tr><td>244</td><td><a href='https://arxiv.org/abs/2612.15686'>Knowledge-Guided Geometric Adaptation of Vision-Language Models</a></td><td>36</td><td>1</td><td>Multimodal</td><td>VLM 전이를 위한 기하 적응 기법이며 로봇과 거리 있음</td></tr>
<tr><td>245</td><td><a href='https://arxiv.org/abs/2612.16477'>When the Gate Fails: Failure Semantics and the Limits of Pre-Tool Mediation in AI Agents</a></td><td>36</td><td>1</td><td>AI</td><td>agent pre-tool gate의 실패 의미론 분석으로 안전성 관점 연구임</td></tr>
<tr><td>246</td><td><a href='https://arxiv.org/abs/2612.16742'>When the Gain Is in the Ruler: Criteria, Sampling, and Models: Quantifying Measurement Sensitivity in Post-Training and Agent Evaluation</a></td><td>36</td><td>0</td><td>NLP</td><td>post-training 평가의 측정 민감도 분석으로 유용하나 새 방법론은 아님</td></tr>
<tr><td>247</td><td><a href='https://arxiv.org/abs/2612.16596'>CS-LoRA: Gradient-Guided Channel Aggregation and Sparse Output Mapping for Low-Rank Adaptation</a></td><td>36</td><td>0</td><td>LG</td><td>LoRA 채널 집계와 sparse output mapping 변형으로 incremental임</td></tr>
<tr><td>248</td><td><a href='https://arxiv.org/abs/2612.16607'>Collusion Is a Game: LLM Agent Cartels on Day One, Without Being Asked</a></td><td>36</td><td>0</td><td>AI</td><td>LLM agent가 지시 없이 담합함을 보이는 게임이론 관찰 연구임</td></tr>
<tr><td>249</td><td><a href='https://arxiv.org/abs/2612.16618'>MAGNET: Accurate and Efficient Multi-Hop Question Answering via Evidence-Conditioned State Tracking</a></td><td>36</td><td>0</td><td>NLP</td><td>multi-hop QA의 evidence 조건 상태 추적으로 QA 한정 개선임</td></tr>
<tr><td>250</td><td><a href='https://arxiv.org/abs/2612.17230'>Weight Space Misfolding</a></td><td>36</td><td>0</td><td>LG</td><td>weight space 편집 오정렬 위험 분석으로 안전성 연구임</td></tr>
<tr><td>251</td><td><a href='https://arxiv.org/abs/2612.15687'>A Kresling Origami Locomotor with Adaptive Control for Granular Terrain Mobility</a></td><td>35</td><td>4</td><td>Robot Design</td><td>Kresling 오리가미 보행체의 입자 지형 적응 제어임. 소규모 하드웨어 연구임</td></tr>
<tr><td>252</td><td><a href='https://arxiv.org/abs/2612.16277'>Bi-level Trajectory Optimization and Robustness Evaluation</a></td><td>35</td><td>3</td><td>Planning</td><td>적대 환경 bi-level 궤적 최적화임. 로봇 학습 연관 약함</td></tr>
<tr><td>253</td><td><a href='https://arxiv.org/abs/2612.16177'>Retrieving Surgical Experience: Video Foundation Models for Similar-Case Robotic Surgical Assistance</a></td><td>35</td><td>2</td><td>Video</td><td>수술 영상 유사 사례 검색으로 응용 중심임</td></tr>
<tr><td>254</td><td><a href='https://arxiv.org/abs/2612.16403'>Lattice-Aware Evidence Fusion for Robust Event-Based Visible-Infrared Perception</a></td><td>35</td><td>2</td><td>CV</td><td>event-IR 융합 지각, 센서 융합 incremental 성격임</td></tr>
<tr><td>255</td><td><a href='https://arxiv.org/abs/2612.15692'>Deciding Sets and Exact Tests for Comparing Long-Video Frame Selectors</a></td><td>35</td><td>1</td><td>Video</td><td>프레임 선택기 비교용 통계 검정으로 방법론 기여가 작음</td></tr>
<tr><td>256</td><td><a href='https://arxiv.org/abs/2612.16250'>LG-MVSNet: Local Geometry-Guided Distribution Transport for Multi-View Stereo</a></td><td>35</td><td>1</td><td>3D Vision</td><td>MVS depth 분포 보정으로 incremental함</td></tr>
<tr><td>257</td><td><a href='https://arxiv.org/abs/2612.16296'>RoCA: Recover-or-Calibrate Ambiguity-Aware Decoding for Hallucination Mitigation in Large Vision-Language Models</a></td><td>35</td><td>1</td><td>Multimodal</td><td>LVLM hallucination 완화 디코딩으로 incremental함</td></tr>
<tr><td>258</td><td><a href='https://arxiv.org/abs/2612.16476'>Accurate Rounding Needn&#x27;t Be Slow: FastRound for Post-Training Quantization of Vision Transformers</a></td><td>35</td><td>1</td><td>CV</td><td>ViT 양자화 rounding 속도 개선으로 incremental함</td></tr>
<tr><td>259</td><td><a href='https://arxiv.org/abs/2612.16593'>RRL-HOI: Reflective Reinforcement Learning for Open-Vocabulary HOI Detection</a></td><td>35</td><td>1</td><td>CV</td><td>open-vocabulary HOI 검출에 reflective RL 적용임</td></tr>
<tr><td>260</td><td><a href='https://arxiv.org/abs/2612.16796'>Hypersphere-Aware Modality Decomposition in Vision-Language Joint Embedding Space</a></td><td>35</td><td>1</td><td>Multimodal</td><td>VL 임베딩 modality gap 보정 기법임</td></tr>
<tr><td>261</td><td><a href='https://arxiv.org/abs/2612.17312'>Learning Without Looking Back: Spherical Prototype Routing and Chebyshev Adaptation for Domain-Incremental Learning</a></td><td>35</td><td>1</td><td>LG</td><td>domain-incremental 학습의 rehearsal-free 기법, incremental 성격임</td></tr>
<tr><td>262</td><td><a href='https://arxiv.org/abs/2612.15806'>Instance-Dependent Conformal Prediction with Temporal Adaptation for Time-Series Forecasting</a></td><td>35</td><td>1</td><td>LG</td><td>시계열 conformal prediction, incremental 성격임</td></tr>
<tr><td>263</td><td><a href='https://arxiv.org/abs/2612.15840'>Preserving Classifiers Across Encoder Updates Without Labels</a></td><td>35</td><td>1</td><td>LG</td><td>encoder 갱신 시 classifier 이전, 실용적이나 좁음</td></tr>
<tr><td>264</td><td><a href='https://arxiv.org/abs/2612.16121'>Understanding Neural Network Reparameterization in Geophysical Inversion from an Optimization Perspective</a></td><td>35</td><td>1</td><td>LG</td><td>test-time learning 지구물리 역산 분석, 도메인 특화임</td></tr>
<tr><td>265</td><td><a href='https://arxiv.org/abs/2612.16393'>CoRoll: Fast and Memory-Efficient Mixed-Version Rollout for Asynchronous RL Post-Training</a></td><td>35</td><td>1</td><td>RL</td><td>비동기 RL post-training rollout 효율화, 시스템 공학임</td></tr>
<tr><td>266</td><td><a href='https://arxiv.org/abs/2612.16452'>Transfer Learning of Plasma Dynamics Models across Tokamaks via Explicit-Latent Representations</a></td><td>35</td><td>1</td><td>LG</td><td>tokamak 간 플라즈마 동역학 전이학습, 도메인 특화임</td></tr>
<tr><td>267</td><td><a href='https://arxiv.org/abs/2612.15508'>A List a Model May Read Is Not a Lookup: In-Context Tool Registries Fix Over-Refusal but Not Fabrication</a></td><td>35</td><td>1</td><td>NLP</td><td>도구 레지스트리와 fabrication 분석임. 에이전트 평가 수준임</td></tr>
<tr><td>268</td><td><a href='https://arxiv.org/abs/2612.15931'>How to Train a Frontier LLM-based ASR Model</a></td><td>35</td><td>1</td><td>Speech</td><td>LLM 기반 ASR 학습 레시피임. 로봇과 거리 있음</td></tr>
<tr><td>269</td><td><a href='https://arxiv.org/abs/2612.15776'>Not All in One View: Bringing Evidence Together for Training-Free Chart and Table Question Answering</a></td><td>35</td><td>0</td><td>Multimodal</td><td>training-free 차트/표 QA 크롭 개선으로 incremental함</td></tr>
<tr><td>270</td><td><a href='https://arxiv.org/abs/2612.15883'>LENS: Too Much of Hidden &#x27;&#x27;Smoothness&quot; in AI-Generated Videos</a></td><td>35</td><td>0</td><td>Video</td><td>AI 생성 영상 탐지 기법으로 로봇과 무관함</td></tr>
<tr><td>271</td><td><a href='https://arxiv.org/abs/2612.16083'>ShotFix: Agentic Tree Search for Multi-Shot Video Generation</a></td><td>35</td><td>0</td><td>Video</td><td>영상 생성 agent의 tree search로 로봇과 무관함</td></tr>
<tr><td>272</td><td><a href='https://arxiv.org/abs/2612.16135'>AudioMixdown: Specialize with Multi-Reward RL, Then Distill into One Video-to-Audio Generative Model</a></td><td>35</td><td>0</td><td>Generation</td><td>multi-reward RL 후 증류하는 V2A 생성으로 로봇과 거리 있음</td></tr>
<tr><td>273</td><td><a href='https://arxiv.org/abs/2612.16255'>The Right Candidate, the Wrong Decision: Evidence-Calibrated Grounding</a></td><td>35</td><td>0</td><td>Video</td><td>video temporal grounding 증거 보정 개선임</td></tr>
<tr><td>274</td><td><a href='https://arxiv.org/abs/2612.16430'>Towards Robust Continual Learning with Semantic-Gradient Coherence</a></td><td>35</td><td>0</td><td>LG</td><td>poison에 강한 continual learning 기법임</td></tr>
<tr><td>275</td><td><a href='https://arxiv.org/abs/2612.16624'>Failure Channel Exclusion is All Network Pruning Methods Need</a></td><td>35</td><td>0</td><td>CV</td><td>channel pruning 기법으로 incremental함</td></tr>
<tr><td>276</td><td><a href='https://arxiv.org/abs/2612.17013'>SAFE-TTA: Selective Agreement-Aware Fusion for Enhanced Test-Time Augmentation</a></td><td>35</td><td>0</td><td>CV</td><td>TTA 융합 방식 개선, 작은 module 수준의 incremental 기여임</td></tr>
<tr><td>277</td><td><a href='https://arxiv.org/abs/2612.15603'>$f$-Differential Privacy Auditing without Distributional Assumptions</a></td><td>35</td><td>0</td><td>LG</td><td>DP 감사 방법론, 로봇 무관함</td></tr>
<tr><td>278</td><td><a href='https://arxiv.org/abs/2612.15628'>Reasoning About the wrong Request: Chain-of-Thought and Harm Recognition in Low-Resource African Languages</a></td><td>35</td><td>0</td><td>NLP</td><td>저자원 언어 CoT 감독 평가, 로봇 무관함</td></tr>
<tr><td>279</td><td><a href='https://arxiv.org/abs/2612.15987'>Optimal Crystal Flow for Fast and Reliable Crystal Generation</a></td><td>35</td><td>0</td><td>Generative</td><td>결정 생성 flow 개선, 재료 도메인임</td></tr>
<tr><td>280</td><td><a href='https://arxiv.org/abs/2612.16644'>Implicit Orthogonal Routing in LoRA Merging</a></td><td>35</td><td>0</td><td>NLP</td><td>LoRA 병합 routing, incremental 성격임</td></tr>
<tr><td>281</td><td><a href='https://arxiv.org/abs/2612.16657'>UnWSP: Discovering Concept Unlearning Interventions through Weight-Space Programming</a></td><td>35</td><td>0</td><td>Generative</td><td>diffusion concept unlearning 가중치 프로그래밍, 로봇 무관함</td></tr>
<tr><td>282</td><td><a href='https://arxiv.org/abs/2612.16710'>Marc: Compressing Residuals While Preserving Weighted Residual Energy</a></td><td>35</td><td>0</td><td>LG</td><td>optimizer 상태 압축으로 메모리 절감, incremental 성격임</td></tr>
<tr><td>283</td><td><a href='https://arxiv.org/abs/2612.16743'>Stepwise Semantic Uncertainty in Long-Form Language Generation</a></td><td>35</td><td>0</td><td>NLP</td><td>장문 생성 단계별 semantic uncertainty, 로봇 무관함</td></tr>
<tr><td>284</td><td><a href='https://arxiv.org/abs/2612.16859'>Learning Instance-Specific Timestep Schedules for Few-Step Diffusion Inverse Problems</a></td><td>35</td><td>0</td><td>Generative</td><td>diffusion 역문제 timestep schedule 학습, 로봇 무관함</td></tr>
<tr><td>285</td><td><a href='https://arxiv.org/abs/2612.17203'>Iterative Value-Guided Tilting for Fine-Tuning Discrete Diffusion Models</a></td><td>35</td><td>0</td><td>Generative</td><td>discrete diffusion value-guided fine-tuning, 로봇 무관함</td></tr>
<tr><td>286</td><td><a href='https://arxiv.org/abs/2612.16482'>Causal Decomposition of Loyalty Expression and Concealment in Language Models</a></td><td>35</td><td>0</td><td>NLP</td><td>충성 표현 은폐의 인과 분해임</td></tr>
<tr><td>287</td><td><a href='https://arxiv.org/abs/2612.17122'>When Agent Responses Shape What Follows: Safety in a Deployed AI Teammate</a></td><td>34</td><td>0</td><td>NLP</td><td>배치된 AI 팀원 agent의 다턴 안전성 분석으로 관찰 위주임</td></tr>
<tr><td>288</td><td><a href='https://arxiv.org/abs/2612.15599'>Are Evaluation Outcomes Artifacts of Design Choices? Lessons from Audit Studies of Generative AI Resume Screening</a></td><td>34</td><td>0</td><td>NLP</td><td>생성형 AI 이력서 감사 연구의 설계 선택 민감도 분석으로 방법론 기여 제한적임</td></tr>
<tr><td>289</td><td><a href='https://arxiv.org/abs/2612.16576'>Open-Ended Autonomous Model Research for Recommendation Systems</a></td><td>34</td><td>0</td><td>LG</td><td>추천 모델 개발을 자동화하는 연구 agent 시스템으로 응용임</td></tr>
<tr><td>290</td><td><a href='https://arxiv.org/abs/2612.16769'>Growing Old in Latent Space: Auditing Condition-Specific Reliance on Age in Emergency Triage with VAE-LLM Counterfactuals</a></td><td>34</td><td>0</td><td>LG</td><td>응급 triage의 연령 의존을 VAE-LLM counterfactual로 감사하는 의료 응용임</td></tr>
<tr><td>291</td><td><a href='https://arxiv.org/abs/2612.16826'>EvidenceQuest: A Woven, Deterministically Graded Benchmark for Reproducible Evaluations of Web Agents</a></td><td>34</td><td>0</td><td>NLP</td><td>web agent용 결정적 채점 benchmark로 benchmark 성격임</td></tr>
<tr><td>292</td><td><a href='https://arxiv.org/abs/2612.16837'>Opening the Black-Box Operator: Mechanistic Interpretability for LLM-Driven Algorithm Design</a></td><td>34</td><td>0</td><td>LG</td><td>LLM 기반 알고리즘 설계의 mechanistic interpretability 분석임</td></tr>
<tr><td>293</td><td><a href='https://arxiv.org/abs/2612.16865'>From Solving Data Tasks to Learning a Data Space: Benchmarking Learning Capabilities of Data Agents</a></td><td>34</td><td>0</td><td>NLP</td><td>data agent의 학습 능력 benchmark로 incremental benchmark임</td></tr>
<tr><td>294</td><td><a href='https://arxiv.org/abs/2612.16910'>How much EEG is in an EEG foundation model? A first-principles measure of what pretraining learns</a></td><td>34</td><td>0</td><td>LG</td><td>EEG foundation model이 학습한 것을 측정하는 분석으로 도메인 특화임</td></tr>
<tr><td>295</td><td><a href='https://arxiv.org/abs/2612.16914'>StackEvolve: Autonomous Optimization of AI Systems with Coding Agents</a></td><td>34</td><td>0</td><td>LG</td><td>코딩 agent로 분산 AI 시스템을 자율 최적화하는 엔지니어링 보고임</td></tr>
<tr><td>296</td><td><a href='https://arxiv.org/abs/2612.17067'>Consensus-Gated Lateral Prompting for Mathematical Discovery</a></td><td>34</td><td>0</td><td>NLP</td><td>수학 발견을 위한 consensus 기반 lateral prompting 기법임</td></tr>
<tr><td>297</td><td><a href='https://arxiv.org/abs/2612.17057'>Motion-Dependent Uncertainty for Asynchronous Stereo Human Pose Reconstruction: A Controlled Reliability Study</a></td><td>33</td><td>1</td><td>3D Vision</td><td>비동기 stereo 자세 복원의 불확실성 모델링, 응용 범위가 좁음</td></tr>
<tr><td>298</td><td><a href='https://arxiv.org/abs/2612.17347'>MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search</a></td><td>33</td><td>1</td><td>Multimodal</td><td>멀티이미지 검색 benchmark, 단순 benchmark 기여임</td></tr>
<tr><td>299</td><td><a href='https://arxiv.org/abs/2612.15742'>The Boundary Already Lies in Concepts: Concept-Matrix Learning for On-the-Fly Category Discovery</a></td><td>33</td><td>0</td><td>CV</td><td>개념 행렬 기반 category discovery로 incremental함</td></tr>
<tr><td>300</td><td><a href='https://arxiv.org/abs/2612.15751'>Multi-Level Drift Consolidation for Prompt-Based Domain-Incremental Recognition</a></td><td>33</td><td>0</td><td>CV</td><td>prompt 기반 domain-incremental 학습의 drift 보정 개선임</td></tr>
<tr><td>301</td><td><a href='https://arxiv.org/abs/2612.16052'>ReSwap: Do Image Editing Judges Match Changes to the Request?</a></td><td>33</td><td>0</td><td>Multimodal</td><td>이미지 편집 judge 평가 벤치마크로 incremental함</td></tr>
<tr><td>302</td><td><a href='https://arxiv.org/abs/2612.15797'>SER-RS: Selection-Evidence Recycling for Randomized Smoothing</a></td><td>33</td><td>0</td><td>LG</td><td>randomized smoothing 효율 개선, incremental 성격임</td></tr>
<tr><td>303</td><td><a href='https://arxiv.org/abs/2612.17119'>CAFE: Cost-efficient Agentic Explanation of SAE Features via Stagnation-aware Early Stopping</a></td><td>33</td><td>0</td><td>LG</td><td>SAE feature 설명의 비용 절감용 early stopping으로 소규모 개선임</td></tr>
<tr><td>304</td><td><a href='https://arxiv.org/abs/2612.16773'>CogScheduler: Agentic LLM-in-the-Loop Multi-UAV Scheduling for Critical Infrastructure Protection in Wildfires</a></td><td>32</td><td>2</td><td>Multi-UAV</td><td>LLM 기반 산불 UAV 스케줄링임. 응용 중심임</td></tr>
<tr><td>305</td><td><a href='https://arxiv.org/abs/2612.16211'>FlyRouter: Measured Fly Motion Circuits as Routing Priors for Video Object Detection</a></td><td>32</td><td>1</td><td>CV</td><td>초파리 시각 회로를 routing prior로 쓰는 영상 검출 효율화임</td></tr>
<tr><td>306</td><td><a href='https://arxiv.org/abs/2612.17011'>KEEPSIGN: Keeping Manual and Non-Manual Cues in 3D Sign Language Motion Through Occlusion and Blur</a></td><td>32</td><td>1</td><td>CV</td><td>수어 3D motion 복원, 손 모양과 표정 보존 위주의 응용임</td></tr>
<tr><td>307</td><td><a href='https://arxiv.org/abs/2612.16715'>HiModSHAP: Hierarchical Multimodal SHAP for Exact Cross-Modal Interactions of Any Order</a></td><td>32</td><td>1</td><td>Multimodal</td><td>멀티모달 SHAP 상호작용 분해, 해석 도구임</td></tr>
<tr><td>308</td><td><a href='https://arxiv.org/abs/2612.16174'>Seeing but Not Speaking: Most Token-Mass Interference in Budget-Bounded Video Question Answering Is a Decoding Artifact</a></td><td>32</td><td>0</td><td>Video</td><td>budget 제한 video QA 토큰 분석으로 진단 위주임</td></tr>
<tr><td>309</td><td><a href='https://arxiv.org/abs/2612.16263'>Learning to Be Biased: Controlled Bias Specialization for Debiased Image Classification</a></td><td>32</td><td>0</td><td>CV</td><td>편향 전문화를 이용한 debiasing 기법임</td></tr>
<tr><td>310</td><td><a href='https://arxiv.org/abs/2612.16523'>Frame-Count Bias in Frame-Level Explanations of Video Models</a></td><td>32</td><td>0</td><td>Video</td><td>프레임 수 편향 분석으로 incremental함</td></tr>
<tr><td>311</td><td><a href='https://arxiv.org/abs/2612.16532'>Do Concept Bottlenecks See What They Say? Auditing Concept Faithfulness Beyond Accuracy</a></td><td>32</td><td>0</td><td>CV</td><td>concept bottleneck 충실도 감사임</td></tr>
<tr><td>312</td><td><a href='https://arxiv.org/abs/2612.16722'>Mitigating Numerical Hallucinations in LVLMs via Counting-Sensitive Visual Enhancement</a></td><td>32</td><td>0</td><td>Multimodal</td><td>LVLM 수 세기 hallucination 완화로 incremental함</td></tr>
<tr><td>313</td><td><a href='https://arxiv.org/abs/2612.16828'>CaL-VCD: Candidate-Aware Localized Visual Contrastive Decoding for Hallucination Mitigation</a></td><td>32</td><td>0</td><td>Multimodal</td><td>LVLM hallucination contrastive decoding 개선임</td></tr>
<tr><td>314</td><td><a href='https://arxiv.org/abs/2612.16084'>APRO-MoE: Adaptive Precision Offloading for Efficient SSD-backed MoE Serving</a></td><td>32</td><td>0</td><td>LG</td><td>MoE SSD 서빙 정밀도 오프로딩, 시스템 최적화임</td></tr>
<tr><td>315</td><td><a href='https://arxiv.org/abs/2612.16705'>The Role of Edge Geometry in Graph Neural Networks</a></td><td>32</td><td>0</td><td>LG</td><td>GNN 간선 기하 역할 분석, 로봇 무관함</td></tr>
<tr><td>316</td><td><a href='https://arxiv.org/abs/2612.17080'>LoopExit: Prefill Early Exit with Cache Sharing for Looped Transformers</a></td><td>32</td><td>0</td><td>NLP</td><td>looped Transformer prefill early exit, 효율화 incremental임</td></tr>
<tr><td>317</td><td><a href='https://arxiv.org/abs/2612.15578'>Evaluation of Safety Behavior in Large Audio-Language Models under Linguistic Framing and Acoustic Perturbations</a></td><td>32</td><td>0</td><td>Multimodal</td><td>오디오 LM 안전성 평가임. 로봇 무관함</td></tr>
<tr><td>318</td><td><a href='https://arxiv.org/abs/2612.16080'>Towards Membership Inference on the Pretraining Data of Diffusion Language Models</a></td><td>32</td><td>0</td><td>NLP</td><td>확산 LM 멤버십 추론임</td></tr>
<tr><td>319</td><td><a href='https://arxiv.org/abs/2612.16525'>M-Claw: Synthesizing High-Quality Multilingual Instruction Data through Expert-Guided Multi-Agent Collaboration</a></td><td>32</td><td>0</td><td>NLP</td><td>다국어 instruction 데이터 합성용 multi-agent 파이프라인으로 데이터 엔지니어링 위주임</td></tr>
<tr><td>320</td><td><a href='https://arxiv.org/abs/2612.15841'>VeriTune: Synthesis-Driven Preference Alignment for LLM-Based RTL Code Generation</a></td><td>32</td><td>0</td><td>LG</td><td>RTL 코드 생성 preference alignment로 도메인 특화 fine-tuning임</td></tr>
<tr><td>321</td><td><a href='https://arxiv.org/abs/2612.15985'>Kinematic Evaluation of Primate-Derived Finger Length Proportions in Robotic Hands</a></td><td>30</td><td>4</td><td>Robot Hand</td><td>영장류 손가락 비율의 기구학 평가임. 영향력 제한적임</td></tr>
<tr><td>322</td><td><a href='https://arxiv.org/abs/2612.16512'>Modular Information Contracts for Robotic Construction Tasks</a></td><td>30</td><td>2</td><td>Robotics</td><td>건설 로봇 정보 계약 모듈화임. 학습 연관 약함</td></tr>
<tr><td>323</td><td><a href='https://arxiv.org/abs/2612.16599'>SL-MAP: Leveraging Subjective Logic for Hierarchical HD Map Assessment in Autonomous Driving</a></td><td>30</td><td>2</td><td>Autonomous Driving</td><td>HD 맵 품질 평가 subjective logic임. 로봇 학습과 거리가 있음</td></tr>
<tr><td>324</td><td><a href='https://arxiv.org/abs/2612.16809'>FleetClaw: An LLM-integrated coordination layer to increase operator situational awareness for heterogeneous robotic fleets with multimodal data sources</a></td><td>30</td><td>2</td><td>Multi-robot</td><td>해양 로봇 함대 LLM 상황 인식 계층임. 학습 연관 약함</td></tr>
<tr><td>325</td><td><a href='https://arxiv.org/abs/2612.15711'>ARAL RGB+D: A Multi-View Surveillance Benchmark for Generalizable Action Recognition</a></td><td>30</td><td>1</td><td>CV</td><td>감시 환경 행동 인식 벤치마크로 incremental함</td></tr>
<tr><td>326</td><td><a href='https://arxiv.org/abs/2612.16686'>DirectCrowd: Direct Clean-Target Prediction with Conditional Diffusion for Crowd Density Forecasting</a></td><td>30</td><td>1</td><td>CV</td><td>군중 밀도 예측 diffusion으로 incremental함</td></tr>
<tr><td>327</td><td><a href='https://arxiv.org/abs/2612.16851'>Planopolis: From a Single Layout to a Realistic 3D Urban World</a></td><td>30</td><td>1</td><td>3D Vision</td><td>단일 레이아웃에서 도시 3D 생성으로 로봇 연결이 약함</td></tr>
<tr><td>328</td><td><a href='https://arxiv.org/abs/2612.16913'>SculptGS: Sculpting Gaussian Scene Edits into Refined Meshes</a></td><td>30</td><td>1</td><td>3D Vision</td><td>Gaussian 편집을 mesh로 정제하는 기법임</td></tr>
<tr><td>329</td><td><a href='https://arxiv.org/abs/2612.15573'>The Occupancy Curve: Why Note-Placement Accuracy Depends on How Full the Folder Already Is</a></td><td>30</td><td>1</td><td>NLP</td><td>노트 배치 정확도 점유 곡선 분석임. 협소함</td></tr>
<tr><td>330</td><td><a href='https://arxiv.org/abs/2612.15779'>DynaSlice: Multi-Class 4D Neural SDF Reconstruction from Dynamic Cross Sections</a></td><td>30</td><td>0</td><td>3D Vision</td><td>의료용 단면 기반 4D SDF 복원으로 도메인 특화임</td></tr>
<tr><td>331</td><td><a href='https://arxiv.org/abs/2612.15991'>Looking Outside the Box: Leveraging Context for Generative Super-Resolution</a></td><td>30</td><td>0</td><td>CV</td><td>생성형 super-resolution 문맥 활용으로 로봇과 무관함</td></tr>
<tr><td>332</td><td><a href='https://arxiv.org/abs/2612.16016'>CMRC: Consistent Multi-level Representation Calibration for Cross-Domain Zero-Shot Anomaly Detection</a></td><td>30</td><td>0</td><td>CV</td><td>zero-shot 이상 탐지 표현 보정으로 incremental함</td></tr>
<tr><td>333</td><td><a href='https://arxiv.org/abs/2612.16158'>AutoMind-DCAD: Precise Geometric Question Answering on Engineering Drawings with DXF-Native Geometric Understanding</a></td><td>30</td><td>0</td><td>Multimodal</td><td>공학 도면 기하 QA로 도메인 특화임</td></tr>
<tr><td>334</td><td><a href='https://arxiv.org/abs/2612.16237'>WordPin: Putting Words Back on the Page for VLM-Based Document OCR</a></td><td>30</td><td>0</td><td>Multimodal</td><td>VLM OCR에 단어 위치를 복원하는 기법임</td></tr>
<tr><td>335</td><td><a href='https://arxiv.org/abs/2612.16287'>Shared Vision, Simple Decoding: A Strong Brain-to-Image Baseline</a></td><td>30</td><td>0</td><td>CV</td><td>EEG/MEG 이미지 디코딩 baseline임</td></tr>
<tr><td>336</td><td><a href='https://arxiv.org/abs/2612.17277'>DocTwin: A Paired, Factorized Dataset for Generative Document Forgery Detection</a></td><td>30</td><td>0</td><td>CV</td><td>문서 위조 탐지 dataset, benchmark 성격임</td></tr>
<tr><td>337</td><td><a href='https://arxiv.org/abs/2612.17307'>Know Where Photos Don&#x27;t: A Place-Knowledge Prior for Image Geolocation</a></td><td>30</td><td>0</td><td>CV</td><td>이미지 geolocation prior 개선, 로봇 무관함</td></tr>
<tr><td>338</td><td><a href='https://arxiv.org/abs/2612.15755'>Inter-domain Inference for Gaussian Process Variational Autoencoders</a></td><td>30</td><td>0</td><td>LG</td><td>GPVAE 추론 효율화, 로봇 무관함</td></tr>
<tr><td>339</td><td><a href='https://arxiv.org/abs/2612.15941'>Who explains the explanations? Correctness, Memory, Shape and Streams</a></td><td>30</td><td>0</td><td>LG</td><td>설명가능성 관점 논의, 기여 모호함</td></tr>
<tr><td>340</td><td><a href='https://arxiv.org/abs/2612.16007'>DReS: Balancing Dominant and Residual Spectral Supervision for Time-Series Forecasting</a></td><td>30</td><td>0</td><td>LG</td><td>시계열 spectral supervision, incremental 성격임</td></tr>
<tr><td>341</td><td><a href='https://arxiv.org/abs/2612.16035'>CreSTAL: An In Silico Reinforcement Learning Environment for Targeted Materials Editing</a></td><td>30</td><td>0</td><td>RL</td><td>재료 편집 RL 환경과 데이터, 로봇 무관함</td></tr>
<tr><td>342</td><td><a href='https://arxiv.org/abs/2612.16243'>KVCC: Compiling KV Cache Optimizations into Production Inference Engines</a></td><td>30</td><td>0</td><td>NLP</td><td>KV cache 최적화 컴파일 시스템 공학임</td></tr>
<tr><td>343</td><td><a href='https://arxiv.org/abs/2612.16389'>Trans-KV: Geometry-Decoupled Dual-Regime Streaming Quantization for Heterogeneous Long-Context KV Caches</a></td><td>30</td><td>0</td><td>NLP</td><td>KV cache streaming 양자화 시스템 최적화임</td></tr>
<tr><td>344</td><td><a href='https://arxiv.org/abs/2612.15511'>ChronoRAG-G: Slot-Grounded Temporal Evidence Resolution With Ordered Obligations Over a Graph-Structured Context Corpus</a></td><td>30</td><td>0</td><td>NLP</td><td>시간 질의 RAG 증거 해결임. 로봇 무관함</td></tr>
<tr><td>345</td><td><a href='https://arxiv.org/abs/2612.16318'>LingSante-3.1-flash: Pushing the Frontier of Medical Intelligence</a></td><td>30</td><td>0</td><td>NLP</td><td>의료 560B MoE 모델 보고임. 스케일 위주임</td></tr>
<tr><td>346</td><td><a href='https://arxiv.org/abs/2612.16521'>ATLAS: Agenda Tracking and Linking through Adaptive Selection for Streaming Clinical Dialogues under Bounded Context</a></td><td>30</td><td>0</td><td>NLP</td><td>임상 대화 안건 추적 streaming 프레임워크로 도메인 특화 응용이며 로보틱스 연관 없음</td></tr>
<tr><td>347</td><td><a href='https://arxiv.org/abs/2612.16713'>LeanNTBench: A Lean 4 Benchmark of Textbook and Monograph Number Theory</a></td><td>30</td><td>0</td><td>NLP</td><td>Lean 4 정수론 benchmark 추가로 incremental benchmark 성격임</td></tr>
<tr><td>348</td><td><a href='https://arxiv.org/abs/2612.17287'>ATLAS: Agentic ASR Tuning for Research Labor Scaling</a></td><td>30</td><td>0</td><td>NLP</td><td>저자원 언어 ASR 튜닝을 agent로 자동화하는 응용임</td></tr>
<tr><td>349</td><td><a href='https://arxiv.org/abs/2612.15625'>ChEBI2Logic: Natural Language to Logic Translation for Chemical Classification</a></td><td>30</td><td>0</td><td>NLP</td><td>화학 분류를 위한 자연어-논리 변환 연구로 도메인 특화임</td></tr>
<tr><td>350</td><td><a href='https://arxiv.org/abs/2612.15861'>Personal Agent Market with Verification</a></td><td>30</td><td>0</td><td>AI</td><td>검증을 갖춘 개인 agent 시장 모델로 경제학적 설정이며 로보틱스 무관함</td></tr>
<tr><td>351</td><td><a href='https://arxiv.org/abs/2612.16191'>HydraLTV: Heterogeneous Behavior-Conditioned Diffusion for Lifetime Value Prediction in Ride-Hailing Platforms</a></td><td>30</td><td>0</td><td>LG</td><td>승차공유 LTV 예측용 diffusion 모델로 산업 응용임</td></tr>
<tr><td>352</td><td><a href='https://arxiv.org/abs/2612.16343'>GraphECG: A Physically Grounded, Electrode-Based Representation for Electrocardiogram Learning</a></td><td>30</td><td>0</td><td>LG</td><td>ECG를 전극 기반 그래프로 표현하는 의료 도메인 연구임</td></tr>
<tr><td>353</td><td><a href='https://arxiv.org/abs/2612.16666'>Let the Weak Judge: Annotation-Free Process Rewards for Multimodal E-commerce Relevance</a></td><td>30</td><td>0</td><td>Multimodal</td><td>e-commerce 관련성용 process reward로 산업 응용임</td></tr>
<tr><td>354</td><td><a href='https://arxiv.org/abs/2612.16720'>Scaling Exact Lifted Inference with Boundary Profile Decompositions</a></td><td>30</td><td>0</td><td>AI</td><td>lifted inference 정확 추론 확장으로 이론 성격이며 로보틱스 무관함</td></tr>
<tr><td>355</td><td><a href='https://arxiv.org/abs/2612.16789'>FragMCTS: Fragment-Constrained LLM Sampling Guided by MCTS for Multi-Objective Molecule Generation</a></td><td>30</td><td>0</td><td>LG</td><td>MCTS와 fragment 제약으로 분자 생성하는 도메인 응용임</td></tr>
<tr><td>356</td><td><a href='https://arxiv.org/abs/2612.16815'>Beating Exhaustive Search for Degree-Bounded Abductive Reasoning</a></td><td>30</td><td>0</td><td>AI</td><td>degree-bounded abductive reasoning 알고리즘 이론 연구임</td></tr>
<tr><td>357</td><td><a href='https://arxiv.org/abs/2612.16821'>TGSA: Topology-Guided Semantic Adaptation for Zero-Shot Node Classification on Text-Attributed Graphs with LLMs</a></td><td>30</td><td>0</td><td>LG</td><td>text-attributed graph zero-shot 노드 분류로 incremental임</td></tr>
<tr><td>358</td><td><a href='https://arxiv.org/abs/2612.17152'>Do LLMs Notice Implausible Tabular Values During Prediction?</a></td><td>30</td><td>0</td><td>NLP</td><td>LLM이 표 데이터의 비정상 값을 알아채는지 분석하는 소규모 연구임</td></tr>
<tr><td>359</td><td><a href='https://arxiv.org/abs/2612.16574'>Kinematic Modeling of Bio-Inspired Hybrid Gough-Stewart Manipulator via Deep-Learning Methods</a></td><td>28</td><td>3</td><td>Kinematics</td><td>딥러닝으로 Gough-Stewart 기구학 풀이임. 낮은 novelty임</td></tr>
<tr><td>360</td><td><a href='https://arxiv.org/abs/2612.15574'>A Reproducible Multi-Camera Framework for Synchronized Video Acquisition, Calibration, 3D Human Pose Reconstruction, and Markerless Gait Analysis</a></td><td>28</td><td>1</td><td>CV</td><td>멀티카메라 보행 분석 재현 프레임워크로 응용 중심임</td></tr>
<tr><td>361</td><td><a href='https://arxiv.org/abs/2612.15866'>SPINventory: A Dataset for Subpart Instance Segmentation</a></td><td>28</td><td>1</td><td>CV</td><td>subpart segmentation 데이터셋 위주 기여임</td></tr>
<tr><td>362</td><td><a href='https://arxiv.org/abs/2612.16106'>RECON: A Recover-and-Convert Network for RGBT Tiny Object Detection</a></td><td>28</td><td>1</td><td>CV</td><td>RGBT 소형 객체 검출로 incremental함</td></tr>
<tr><td>363</td><td><a href='https://arxiv.org/abs/2612.16974'>UMT-DD: Reliability-Guided Heterogeneous Teacher Distillation for Nighttime Monocular Depth Estimation</a></td><td>28</td><td>1</td><td>CV</td><td>야간 단안 depth 증류 기법임</td></tr>
<tr><td>364</td><td><a href='https://arxiv.org/abs/2612.17098'>INSIGHTS: a High-Density, Multi-Metropolitan-Scale Aerial LiDAR Dataset for Transportation Digital Twins</a></td><td>28</td><td>1</td><td>3D Vision</td><td>항공 LiDAR 데이터셋 구축, 데이터 기여 위주임</td></tr>
<tr><td>365</td><td><a href='https://arxiv.org/abs/2612.16502'>DTBrain: A Seven-Faculty Cognitive Substrate, Multi-Faculty Derivation, and Self-Model Architecture for Sovereign Digital Twins</a></td><td>28</td><td>1</td><td>AI</td><td>digital twin 인지 아키텍처 제안으로 개념적 설계 위주임</td></tr>
<tr><td>366</td><td><a href='https://arxiv.org/abs/2612.17000'>Planning with Horn Inclusions under Coherence Update Semantics in DL-Lite (Extended Version)</a></td><td>28</td><td>1</td><td>AI</td><td>DL-Lite 온톨로지와 planning 결합 이론으로 형식 연구임</td></tr>
<tr><td>367</td><td><a href='https://arxiv.org/abs/2612.15910'>StruC: Structured SVG Generation via Contour Latent Flow</a></td><td>28</td><td>0</td><td>CV</td><td>SVG 생성 기법으로 로봇과 무관함</td></tr>
<tr><td>368</td><td><a href='https://arxiv.org/abs/2612.16032'>CultureSim: Diverse Cultural Visual Generation via Perspective Simulation</a></td><td>28</td><td>0</td><td>Generation</td><td>문화 다양성 시각 생성으로 로봇과 무관함</td></tr>
<tr><td>369</td><td><a href='https://arxiv.org/abs/2612.16110'>Unknown Sources, Known Ancestors: Benchmarking Hierarchical Open-Set Synthetic Image Source Attribution</a></td><td>28</td><td>0</td><td>CV</td><td>합성 이미지 출처 귀속 벤치마크로 로봇과 무관함</td></tr>
<tr><td>370</td><td><a href='https://arxiv.org/abs/2612.16112'>BRAVER: Animating RGB References into Reusable RGBA Videos</a></td><td>28</td><td>0</td><td>Video</td><td>RGBA 영상 생성 기법으로 로봇과 무관함</td></tr>
<tr><td>371</td><td><a href='https://arxiv.org/abs/2612.16219'>LTD3: Long-Tailed Dataset Distillation with Diverse Experts</a></td><td>28</td><td>0</td><td>LG</td><td>long-tailed dataset distillation으로 incremental함</td></tr>
<tr><td>372</td><td><a href='https://arxiv.org/abs/2612.16259'>Evaluating and Improving Emotion Alignment in Human-Centric Video Generation via Human Preferences</a></td><td>28</td><td>0</td><td>Video</td><td>감정 정렬 영상 생성 선호 데이터로 로봇과 무관함</td></tr>
<tr><td>373</td><td><a href='https://arxiv.org/abs/2612.16332'>When Can Pseudo Anomalies Replace Real Ones? The AnomSwap Benchmark for Visual Anomaly Detection and Localization</a></td><td>28</td><td>0</td><td>CV</td><td>pseudo anomaly 벤치마크로 incremental함</td></tr>
<tr><td>374</td><td><a href='https://arxiv.org/abs/2612.16687'>Lifting 2D Stylizers to 3D: Plug-and-Play Style Transfer for Gaussian Splatting</a></td><td>28</td><td>0</td><td>3D Vision</td><td>3DGS 스타일 전이로 로봇과 무관함</td></tr>
<tr><td>375</td><td><a href='https://arxiv.org/abs/2612.16893'>C$^{3}$-Edit: Rethinking Complex Instruction-Guided Image Editing across Scenes, Constraints, and Compositions</a></td><td>28</td><td>0</td><td>Generation</td><td>복잡 이미지 편집 벤치마크로 incremental함</td></tr>
<tr><td>376</td><td><a href='https://arxiv.org/abs/2612.16992'>I&#x27;ve Seen Noise You People Wouldn&#x27;t Believe: A Training-Free Quadtree-based Approach for Detecting AI-Generated Images</a></td><td>28</td><td>0</td><td>CV</td><td>AI 생성 이미지 탐지 quadtree 기법임</td></tr>
<tr><td>377</td><td><a href='https://arxiv.org/abs/2612.15610'>SafeDecontam: Risk-Controlled Benchmark Decontamination</a></td><td>28</td><td>0</td><td>NLP</td><td>benchmark 오염 제거 기법, 로봇 무관함</td></tr>
<tr><td>378</td><td><a href='https://arxiv.org/abs/2612.15884'>Question-Bottleneck Scoring: Decomposing Expert Judgment into Questions for Decision Models</a></td><td>28</td><td>0</td><td>LG</td><td>전문가 판단 질문 분해 scoring, 로봇 무관함</td></tr>
<tr><td>379</td><td><a href='https://arxiv.org/abs/2612.16122'>Nearly Optimal Regret for Decentralized Online Riemannian Optimization</a></td><td>28</td><td>0</td><td>LG</td><td>분산 온라인 Riemannian 최적화 regret 이론임</td></tr>
<tr><td>380</td><td><a href='https://arxiv.org/abs/2612.16129'>Generative Clustering of Irregularly Sampled Time Series with Latent ODEs</a></td><td>28</td><td>0</td><td>LG</td><td>불규칙 시계열 생성 clustering, 로봇 무관함</td></tr>
<tr><td>381</td><td><a href='https://arxiv.org/abs/2612.16182'>SEGPrompt: Structural Entropy Guided Graph Prompt Learning for Multi-Domain Pre-Training</a></td><td>28</td><td>0</td><td>LG</td><td>graph prompt learning 구조 엔트로피, 로봇 무관함</td></tr>
<tr><td>382</td><td><a href='https://arxiv.org/abs/2612.16777'>Differential Invariant Model Discovery using Gauge Derivatives</a></td><td>28</td><td>0</td><td>LG</td><td>미분 연산자 발견, 로봇 무관함</td></tr>
<tr><td>383</td><td><a href='https://arxiv.org/abs/2612.17303'>Random Splits Overstate Knowledge Tracing</a></td><td>28</td><td>0</td><td>LG</td><td>지식 추적 평가의 시간 누수 지적이나 로봇과 무관한 평가 프로토콜 논문임</td></tr>
<tr><td>384</td><td><a href='https://arxiv.org/abs/2612.15725'>CoRefact: Compute-Efficient Claim Extraction from Prose, Tables, and Everything in Between</a></td><td>28</td><td>0</td><td>NLP</td><td>효율적 claim 추출임. 로봇 무관함</td></tr>
<tr><td>385</td><td><a href='https://arxiv.org/abs/2612.16044'>STextGrad: Stable TextGrad for Open-Ended Generation via Textual Gradient Magnitudes and Batch Gradient Accumulation</a></td><td>28</td><td>0</td><td>NLP</td><td>TextGrad 안정화임. 증분적임</td></tr>
<tr><td>386</td><td><a href='https://arxiv.org/abs/2612.16371'>SLEA: Shared Locality-Preserving Editing for All Languages</a></td><td>28</td><td>0</td><td>NLP</td><td>다국어 지식 편집임</td></tr>
<tr><td>387</td><td><a href='https://arxiv.org/abs/2612.16923'>Cross-Lingual Parity in Candidate-Job Matching: Twin-Rank Evaluation of Multilingual Resume Retrieval</a></td><td>28</td><td>0</td><td>NLP</td><td>이력서 다국어 검색의 공정성 평가 지표 제안으로 응용 benchmark 성격임</td></tr>
<tr><td>388</td><td><a href='https://arxiv.org/abs/2612.15677'>Preference-Guided Algorithms for Multi-objective Boolean Optimisation Problems</a></td><td>28</td><td>0</td><td>LG</td><td>다목적 불리언 최적화의 선호 기반 알고리즘으로 SAT 이론 연구임</td></tr>
<tr><td>389</td><td><a href='https://arxiv.org/abs/2612.16098'>CUPA: Direct Uplift Learning with LLM Counterfactual Profiles for Advertiser Rebate Allocation</a></td><td>28</td><td>0</td><td>LG</td><td>광고 리베이트 uplift 학습으로 산업 응용임</td></tr>
<tr><td>390</td><td><a href='https://arxiv.org/abs/2612.16747'>Adaptive Digital Twins of Social Media Users: A Reflective LLM Framework for Long-Horizon Behavior Modeling</a></td><td>28</td><td>0</td><td>AI</td><td>소셜미디어 사용자 digital twin LLM 프레임워크로 사회 시뮬레이션임</td></tr>
<tr><td>391</td><td><a href='https://arxiv.org/abs/2612.16751'>The Knowledge-Context Protocol for Chemistry</a></td><td>28</td><td>0</td><td>NLP</td><td>화학용 knowledge-context protocol로 도메인 응용임</td></tr>
<tr><td>392</td><td><a href='https://arxiv.org/abs/2612.16953'>Reliability Must Be A Protocol-Level Requirement of the Agentic Web</a></td><td>28</td><td>0</td><td>AI</td><td>Agentic Web의 신뢰성을 프로토콜 요건으로 주장하는 position 글임</td></tr>
<tr><td>393</td><td><a href='https://arxiv.org/abs/2612.16993'>From Vibe-Coding to Verified-Coding: A Case Study in Human-Architected, AI-Assisted, Human-Audited Verification of MoE-Inference Support in nano-vLLM</a></td><td>28</td><td>0</td><td>AI</td><td>AI 보조 검증 코딩 사례 연구로 로보틱스 무관함</td></tr>
<tr><td>394</td><td><a href='https://arxiv.org/abs/2612.17139'>Validating the Decision Basis of LLM Resume Screeners</a></td><td>28</td><td>0</td><td>NLP</td><td>LLM 이력서 심사의 판단 근거 검증으로 공정성 감사임</td></tr>
<tr><td>395</td><td><a href='https://arxiv.org/abs/2612.17169'>An Audit Framework for Forecast Influence, Latent Localization, and Channel Coupling in Multivariate Forecasting</a></td><td>28</td><td>0</td><td>LG</td><td>다변량 예측 모델 영향 감사 프레임워크로 분석 도구임</td></tr>
<tr><td>396</td><td><a href='https://arxiv.org/abs/2612.15768'>MatQuant: A Benchmark and Coding Harness for Quantitative Figure Reading in Materials Science</a></td><td>27</td><td>0</td><td>Multimodal</td><td>재료과학 그림 수치 읽기 벤치마크로 도메인 특화임</td></tr>
<tr><td>397</td><td><a href='https://arxiv.org/abs/2612.16073'>VISTA: Variance-Stabilized Test-Time Adaptation for Real-World Raw Image Denoising</a></td><td>27</td><td>0</td><td>CV</td><td>raw 이미지 denoising test-time adaptation으로 도메인 특화임</td></tr>
<tr><td>398</td><td><a href='https://arxiv.org/abs/2612.16947'>CMed-Eval: A Systematic Chinese Medical Benchmark for Evaluating Large Language Models</a></td><td>27</td><td>0</td><td>NLP</td><td>중국어 의료 LLM benchmark로 incremental benchmark임</td></tr>
<tr><td>399</td><td><a href='https://arxiv.org/abs/2612.17121'>When Can One Medical Term Stand for Another?Sense and Substitution in a Language Model Audit of WHO-MeSH Pairs</a></td><td>27</td><td>0</td><td>NLP</td><td>의료 용어 치환 가능성 감사 연구로 로보틱스 무관함</td></tr>
<tr><td>400</td><td><a href='https://arxiv.org/abs/2612.15929'>From Stable Semantics to Fine-grained Signals: Hierarchical Semantic Residual Learning for Scalable, Robust and Predictable Recommendation</a></td><td>27</td><td>0</td><td>LG</td><td>산업 추천 시스템의 계층적 semantic residual 학습으로 응용 위주임</td></tr>
<tr><td>401</td><td><a href='https://arxiv.org/abs/2612.16875'>Large Language Models in Historical Studies: From Short Answer Scoring to Subject Indexing</a></td><td>26</td><td>0</td><td>NLP</td><td>역사학 주제 색인에 LLM을 적용한 응용 연구로 기여 작음</td></tr>
<tr><td>402</td><td><a href='https://arxiv.org/abs/2612.17191'>Finding and Reading the Right Evidence: Choquet Fusion and Question-Gated Evidence Spotlighting for Domain-Specific Question Answering</a></td><td>26</td><td>0</td><td>NLP</td><td>도메인 QA 챌린지 해법 보고로 competition 시스템 수준임</td></tr>
<tr><td>403</td><td><a href='https://arxiv.org/abs/2612.15994'>Finding Your Mastery Frontier: Prerequisite Graphs for Shorter Cold-Start Placement on Generated Course Ontologies</a></td><td>26</td><td>0</td><td>AI</td><td>학습자 cold-start 배치를 위한 선수지식 그래프로 교육 응용임</td></tr>
<tr><td>404</td><td><a href='https://arxiv.org/abs/2612.16401'>From Monolithic Optimization to Deterministic Governance: The Main Driver and Trust Guarantee for Stably Exceeding Experts in Agentic GraphRAG</a></td><td>26</td><td>0</td><td>AI</td><td>LLM 비결정성을 deterministic governance로 다룬다는 주장 위주 글로 실험 근거가 약함</td></tr>
<tr><td>405</td><td><a href='https://arxiv.org/abs/2612.16489'>SHD-MEIS: When to Limit and When to Debunk an Online Rumor</a></td><td>26</td><td>0</td><td>AI</td><td>온라인 루머 억제 vs 반박 시점 결정 모델로 사회 시뮬레이션임</td></tr>
<tr><td>406</td><td><a href='https://arxiv.org/abs/2612.16509'>Observation-Rooted Digital Twins: A Formal Theory of Privacy and Decoupling</a></td><td>26</td><td>0</td><td>AI</td><td>digital twin 프라이버시 형식 이론으로 로보틱스 무관함</td></tr>
<tr><td>407</td><td><a href='https://arxiv.org/abs/2612.16678'>A General Framework for Premise-Centric Evaluation of Argument Strength</a></td><td>26</td><td>0</td><td>AI</td><td>논증 강도의 premise 중심 평가 프레임워크로 이론 연구임</td></tr>
<tr><td>408</td><td><a href='https://arxiv.org/abs/2612.17023'>RSIGames-PlayBench: Versioned Real-Time Game Evaluation Data, Score Recalculation, and Evidence Boundaries</a></td><td>26</td><td>0</td><td>AI</td><td>게임 agent 평가 데이터와 점수 재계산 규약으로 benchmark 성격임</td></tr>
<tr><td>409</td><td><a href='https://arxiv.org/abs/2612.17026'>Taxonomy-Augmented Synthetic Training Improves Dense Candidate-Job Retrieval: An ESCO Fine-Tuning Study with Multi-Judge LLM Evaluation</a></td><td>26</td><td>0</td><td>NLP</td><td>ESCO 분류 증강 검색 fine-tuning으로 데이터셋 특화임</td></tr>
<tr><td>410</td><td><a href='https://arxiv.org/abs/2612.17076'>Accurate Battery Health Estimation with Uncertainty Awareness</a></td><td>26</td><td>0</td><td>LG</td><td>배터리 건강 상태 추정의 불확실성 인지로 응용임</td></tr>
<tr><td>411</td><td><a href='https://arxiv.org/abs/2612.16943'>Budgeted Memory Updates and Selective High-Resolution Refinement for Few-Shot Industrial Anomaly Detection</a></td><td>25</td><td>1</td><td>CV</td><td>few-shot 산업 이상 탐지 비교임</td></tr>
<tr><td>412</td><td><a href='https://arxiv.org/abs/2612.17322'>Multi-Objective Layout Optimization for Multi-Robot Coordination in Automated Warehouse</a></td><td>25</td><td>1</td><td>Planning</td><td>창고 레이아웃 다목적 최적화임. 학습 연관 약함</td></tr>
<tr><td>413</td><td><a href='https://arxiv.org/abs/2612.15514'>ST-Crisis: A Diagnostic Benchmark for Spatiotemporal Grounding in Crisis Communication</a></td><td>25</td><td>1</td><td>NLP</td><td>위기 통신 시공간 grounding 벤치마크임</td></tr>
<tr><td>414</td><td><a href='https://arxiv.org/abs/2612.15988'>STAVL-MR: Statement Verification Pretraining for Brain MRI Vision-Language Models</a></td><td>25</td><td>0</td><td>Multimodal</td><td>뇌 MRI 보고서 사전학습으로 의료 도메인 특화임</td></tr>
<tr><td>415</td><td><a href='https://arxiv.org/abs/2612.16212'>IRSTD-Agent: From Visual Perception to Interactive Cognition of Infrared Small Targets</a></td><td>25</td><td>0</td><td>CV</td><td>적외선 소형 표적 agent로 도메인 특화임</td></tr>
<tr><td>416</td><td><a href='https://arxiv.org/abs/2612.16342'>Diverse Style Transfer for Multiple Artists</a></td><td>25</td><td>0</td><td>Generation</td><td>다중 작가 스타일 전이로 로봇과 무관함</td></tr>
<tr><td>417</td><td><a href='https://arxiv.org/abs/2612.16386'>Beyond Reconstruction: A Multi-Level Benchmark with SVG-Specific Quality Metrics for Image-to-SVG Generation</a></td><td>25</td><td>0</td><td>CV</td><td>image-to-SVG 벤치마크로 incremental함</td></tr>
<tr><td>418</td><td><a href='https://arxiv.org/abs/2612.16412'>Generation Has Its Place: Coordinating Regional Refinement and Generation for Scalable Video Streaming</a></td><td>25</td><td>0</td><td>Video</td><td>비디오 스트리밍 코덱 개선으로 로봇과 무관함</td></tr>
<tr><td>419</td><td><a href='https://arxiv.org/abs/2612.16462'>Near-Miss Detection Verification with Retrieval-Augmented Vision Language Models</a></td><td>25</td><td>0</td><td>Multimodal</td><td>교통 near-miss 검증 RAG로 도메인 특화임</td></tr>
<tr><td>420</td><td><a href='https://arxiv.org/abs/2612.16608'>GeoFocus: Reallocating Visual Tokens to Where MLLMs Look for Training-Free Ultra-High-Resolution Remote Sensing VQA</a></td><td>25</td><td>0</td><td>Multimodal</td><td>원격탐사 VQA token 재배분으로 도메인 특화임</td></tr>
<tr><td>421</td><td><a href='https://arxiv.org/abs/2612.16716'>GoLoIR: A Global-to-Local Image Restoration Agent with Closed-Loop Mixture-of-Skills Evolution</a></td><td>25</td><td>0</td><td>CV</td><td>이미지 복원 agent로 로봇과 무관함</td></tr>
<tr><td>422</td><td><a href='https://arxiv.org/abs/2612.16825'>SportsMM: A Sports Multimodal Understanding Benchmark with Controller-Augmented Reasoning Agent</a></td><td>25</td><td>0</td><td>Multimodal</td><td>스포츠 멀티모달 벤치마크로 도메인 특화임</td></tr>
<tr><td>423</td><td><a href='https://arxiv.org/abs/2612.16963'>MedHorizon-SAGE: Sampling Evidence Units and Grounding Answers for Long Medical Video Understanding</a></td><td>25</td><td>0</td><td>Video</td><td>의료 장영상 evidence 샘플링 QA임</td></tr>
<tr><td>424</td><td><a href='https://arxiv.org/abs/2612.16979'>FigArchitect: Multimodal Agent Policies for Native Editable Scientific Figure Generation</a></td><td>25</td><td>0</td><td>Multimodal</td><td>과학 그림 편집 agent로 로봇과 무관함</td></tr>
<tr><td>425</td><td><a href='https://arxiv.org/abs/2612.17050'>Quality-Aware Multiscale Solar Filament Instance Segmentation: Candidate Selection, Selective Refinement, and Panoptic-Quality Analysis</a></td><td>25</td><td>0</td><td>CV</td><td>태양 filament 분할 특화 파이프라인, 로봇과 무관함</td></tr>
<tr><td>426</td><td><a href='https://arxiv.org/abs/2612.17201'>RealHDR: AIGC-Synthesized Realistic Degradations and Radical-Aware DiTs for Color Historical Document Restoration</a></td><td>25</td><td>0</td><td>CV</td><td>역사 문서 복원 데이터와 DiT, 로봇 무관함</td></tr>
<tr><td>427</td><td><a href='https://arxiv.org/abs/2612.15778'>Learning Curves: Mathematics, Psychology, Cybernetics, Machine Learning</a></td><td>25</td><td>0</td><td>LG</td><td>학습 곡선 수학 monograph, 새 기여 약함</td></tr>
<tr><td>428</td><td><a href='https://arxiv.org/abs/2612.15966'>Surrogate Choice Shapes Black-Box Optimization Benchmarking Conclusions: An Industrial Case Study</a></td><td>25</td><td>0</td><td>LG</td><td>surrogate 벤치마킹 사례, 로봇 무관함</td></tr>
<tr><td>429</td><td><a href='https://arxiv.org/abs/2612.16236'>Zero-Shot Multi-Agent Graph Reinforcement Learning for Distributed Active Voltage Control</a></td><td>25</td><td>0</td><td>RL</td><td>전압 제어 multi-agent RL, 로봇 무관함</td></tr>
<tr><td>430</td><td><a href='https://arxiv.org/abs/2612.16251'>Structure-preserving and controllable molecular editing with reward-trained diffusion bridges</a></td><td>25</td><td>0</td><td>Generative</td><td>분자 편집 diffusion bridge RL, 로봇 무관함</td></tr>
<tr><td>431</td><td><a href='https://arxiv.org/abs/2612.16283'>Reference Contamination in Time-Series Anomaly Detection: Lessons from a 28,700-Meter Water Utility Deployment</a></td><td>25</td><td>0</td><td>LG</td><td>시계열 이상 탐지 reference 오염 분석, 응용 위주임</td></tr>
<tr><td>432</td><td><a href='https://arxiv.org/abs/2612.16613'>SAFE: Enhancing Time Series Anomaly Detection with Spectral-Anchor Guided Flow Matching</a></td><td>25</td><td>0</td><td>LG</td><td>시계열 이상 탐지 flow matching, 로봇 무관함</td></tr>
<tr><td>433</td><td><a href='https://arxiv.org/abs/2612.17256'>Anytime-Valid LLM Evaluation with Cost-Aware Adaptive Generation Depth</a></td><td>25</td><td>0</td><td>NLP</td><td>LLM 평가 anytime-valid 통계, 로봇 무관함</td></tr>
<tr><td>434</td><td><a href='https://arxiv.org/abs/2612.17260'>PipeTempo: Stagewise Accumulation for Asynchronous Pipeline-Parallel Training</a></td><td>25</td><td>0</td><td>LG</td><td>비동기 pipeline 병렬 학습 시스템임</td></tr>
<tr><td>435</td><td><a href='https://arxiv.org/abs/2612.15506'>Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija</a></td><td>25</td><td>0</td><td>NLP</td><td>모로코 다리자 코드 스위칭 LLM 평가임. 로봇 무관함</td></tr>
<tr><td>436</td><td><a href='https://arxiv.org/abs/2612.15528'>Faithfulness Under Pressure: Evaluating Hallucination Detectors for Financial RAG</a></td><td>25</td><td>0</td><td>NLP</td><td>금융 RAG 환각 탐지기 평가임</td></tr>
<tr><td>437</td><td><a href='https://arxiv.org/abs/2612.15575'>The Quality-Efficiency Frontier in Authorship Verification: When Are LLMs Worth the Cost?</a></td><td>25</td><td>0</td><td>NLP</td><td>저자 검증 품질-효율 분석임</td></tr>
<tr><td>438</td><td><a href='https://arxiv.org/abs/2612.15729'>Auditing Evidence Use in LLM Judges: An Evidence-Contract Pilot</a></td><td>25</td><td>0</td><td>NLP</td><td>LLM judge 증거 사용 감사 파일럿임</td></tr>
<tr><td>439</td><td><a href='https://arxiv.org/abs/2612.15773'>DecisionScore: Exploring Decision Models for Summarization Evaluation</a></td><td>25</td><td>0</td><td>NLP</td><td>요약 평가 decision model임</td></tr>
<tr><td>440</td><td><a href='https://arxiv.org/abs/2612.16010'>DR-Detect: Distributionally Robust Optimization for Machine-Generated Text Detection</a></td><td>25</td><td>0</td><td>NLP</td><td>기계 생성 텍스트 탐지 DRO임</td></tr>
<tr><td>441</td><td><a href='https://arxiv.org/abs/2612.16636'>Media Bias Across (European) Online News: A Large-Scale Automated Analysis</a></td><td>25</td><td>0</td><td>NLP</td><td>유럽 뉴스 매체 편향의 대규모 분석으로 방법론 기여가 작고 로보틱스 무관함</td></tr>
<tr><td>442</td><td><a href='https://arxiv.org/abs/2612.16916'>Benchmarking Discriminative Fine-Tuning vs. Generative In-Context Prompting for Nepali Named Entity Recognition on the EverestNER Corpus</a></td><td>25</td><td>0</td><td>NLP</td><td>네팔어 NER 모델 비교 benchmark로 기여 작음</td></tr>
<tr><td>443</td><td><a href='https://arxiv.org/abs/2612.17029'>LLM-Human Agreement in AES: A Meta-Analysis of Studies Using TOEFL11</a></td><td>25</td><td>0</td><td>NLP</td><td>TOEFL11 기반 LLM 에세이 채점 일치도 메타분석으로 로보틱스 무관함</td></tr>
<tr><td>444</td><td><a href='https://arxiv.org/abs/2612.15956'>Does Answer Correctness Mean Knowledge Mastery? LLMs-Assisted Code Annotation for Knowledge Diagnosis</a></td><td>25</td><td>0</td><td>NLP</td><td>학생 코드 지식 진단용 LLM 주석으로 교육 응용임</td></tr>
<tr><td>445</td><td><a href='https://arxiv.org/abs/2612.17109'>Coling-UniA at GermEval 2025 Shared Task on Candy Speech Detection: Retrieval Augmented Generation for Identifying Expressions of Positive Attitudes in German YouTube Comments</a></td><td>24</td><td>0</td><td>NLP</td><td>GermEval shared task 시스템 보고로 기여 작음</td></tr>
<tr><td>446</td><td><a href='https://arxiv.org/abs/2612.16120'>EpiParamAgent: Automating Systematic Reviews of Epidemiological Parameters</a></td><td>24</td><td>0</td><td>NLP</td><td>역학 파라미터 체계적 리뷰 자동화 agent로 응용임</td></tr>
<tr><td>447</td><td><a href='https://arxiv.org/abs/2612.16149'>A novel Toulmin knowledge graph framework for addressing ill-posed problems in geology: controlled experimental evaluation</a></td><td>24</td><td>0</td><td>AI</td><td>지질학 Toulmin 지식 그래프 응용 연구임</td></tr>
<tr><td>448</td><td><a href='https://arxiv.org/abs/2612.16370'>Gender-Aware Explainable AI for Parkinson&#x27;s Disease Detection from Speech: A Speaker-Level Re-evaluation with Bias Mitigation</a></td><td>24</td><td>0</td><td>LG</td><td>파킨슨 음성 탐지 재평가 연구로 도메인 특화임</td></tr>
<tr><td>449</td><td><a href='https://arxiv.org/abs/2612.16540'>SAHM: Semantic Arabic Hybrid Model for Optimized Query Expansion</a></td><td>24</td><td>0</td><td>NLP</td><td>아랍어 query expansion hybrid 모델로 incremental임</td></tr>
<tr><td>450</td><td><a href='https://arxiv.org/abs/2612.16700'>Adaptive Fusion of Fuzzy and Crisp Regimes for Renewable-Energy Forecasting: A Neutrosophic Random Forest Framework</a></td><td>24</td><td>0</td><td>LG</td><td>재생에너지 예측용 neutrosophic random forest로 응용임</td></tr>
<tr><td>451</td><td><a href='https://arxiv.org/abs/2612.16734'>A New Fuzzy Local Regression Model for Multivariate Electricity Load Forecasting Across Multiple Horizons</a></td><td>24</td><td>0</td><td>LG</td><td>전력 부하 예측 fuzzy local regression으로 응용임</td></tr>
<tr><td>452</td><td><a href='https://arxiv.org/abs/2612.16954'>WindSage: An Agentic Sequential Expert Fusion Framework for Wind Power Forecasting under Extreme Weather</a></td><td>24</td><td>0</td><td>LG</td><td>극한 기상 풍력 예측 agent 융합으로 응용임</td></tr>
<tr><td>453</td><td><a href='https://arxiv.org/abs/2612.15949'>FOLIA: A Vision-Language Foundation Model for Plant Disease Image Analysis</a></td><td>22</td><td>0</td><td>Multimodal</td><td>식물 병해 VLM으로 도메인 특화임</td></tr>
<tr><td>454</td><td><a href='https://arxiv.org/abs/2612.16092'>MSK-CRAFT: Benchmarking Tool-Using Agents for Structured Musculoskeletal Radiograph Assessment</a></td><td>22</td><td>0</td><td>Multimodal</td><td>근골격 방사선 agent 벤치마크로 의료 특화임</td></tr>
<tr><td>455</td><td><a href='https://arxiv.org/abs/2612.16118'>Towards Trustworthy Change Captioning: A Semantic-Guided Framework for Hallucination Suppression in Remote Sensing Images</a></td><td>22</td><td>0</td><td>CV</td><td>원격탐사 변화 캡션 hallucination 억제로 도메인 특화임</td></tr>
<tr><td>456</td><td><a href='https://arxiv.org/abs/2612.16246'>A Lightweight Decoder-Guided Coupled Attention U-Net for Curvilinear Structure Segmentation</a></td><td>22</td><td>0</td><td>CV</td><td>곡선 구조 분할 U-Net으로 incremental함</td></tr>
<tr><td>457</td><td><a href='https://arxiv.org/abs/2612.16321'>JoyAI-Retail-VL: E-Commerce Native Multimodal Foundation Models</a></td><td>22</td><td>0</td><td>Multimodal</td><td>이커머스 특화 멀티모달 모델임</td></tr>
<tr><td>458</td><td><a href='https://arxiv.org/abs/2612.16493'>Label-Efficient Few-Shot Adaptation of Foundation Models</a></td><td>22</td><td>0</td><td>CV</td><td>OCT few-shot 적응으로 도메인 특화임</td></tr>
<tr><td>459</td><td><a href='https://arxiv.org/abs/2612.16541'>LEO-Gaussian: Structure-First Lagrangian-Eulerian Radiative Gaussian Splatting for Continuous-Time Tomographic Reconstruction</a></td><td>22</td><td>0</td><td>3D Vision</td><td>단층 촬영용 동적 Gaussian으로 도메인 특화임</td></tr>
<tr><td>460</td><td><a href='https://arxiv.org/abs/2612.16679'>Accurate but Not Always Reliable: Auditing Calibration and Interpretability of Federated Gastrointestinal Endoscopy Classifiers under Client Heterogeneity</a></td><td>22</td><td>0</td><td>Medical</td><td>연합학습 내시경 모델 calibration 감사임</td></tr>
<tr><td>461</td><td><a href='https://arxiv.org/abs/2612.16740'>MEDA: Medical-Oriented Activation Editing for Hallucination Mitigation in Medical Large Vision-Language Model</a></td><td>22</td><td>0</td><td>Multimodal</td><td>의료 LVLM activation editing임</td></tr>
<tr><td>462</td><td><a href='https://arxiv.org/abs/2612.16780'>Spatially-Aware Contrastive Representation Learning for Robust LVLM-Based Image Geolocation</a></td><td>22</td><td>0</td><td>Multimodal</td><td>이미지 geolocation 대조 학습임</td></tr>
<tr><td>463</td><td><a href='https://arxiv.org/abs/2612.16924'>Investigating the Usage of Auxiliary Information for Video Frame Reconstruction with Diffusion Models</a></td><td>22</td><td>0</td><td>Video</td><td>보조 정보로 영상 프레임 복원하는 응용임</td></tr>
<tr><td>464</td><td><a href='https://arxiv.org/abs/2612.17192'>Interpretable Informal Settlement Detection via 2D/3D Building Morphology and Unsupervised Machine Learning</a></td><td>22</td><td>0</td><td>CV</td><td>비공식 정착지 탐지 응용, 로봇 무관함</td></tr>
<tr><td>465</td><td><a href='https://arxiv.org/abs/2612.15802'>ReForge: LLM-Guided Redesign of High-Strength Steels for Lower Raw-Material Cost</a></td><td>22</td><td>0</td><td>LG</td><td>강철 합금 재설계 LLM 응용, 로봇 무관함</td></tr>
<tr><td>466</td><td><a href='https://arxiv.org/abs/2612.15804'>Module Map-Assisted Double Metric Learning for Graph Construction in Graph Neural Network-Based Particle Tracking</a></td><td>22</td><td>0</td><td>LG</td><td>입자 추적 GNN 그래프 구성, 로봇 무관함</td></tr>
<tr><td>467</td><td><a href='https://arxiv.org/abs/2612.15849'>ChemWind-GNN: A Physics-Informed Graph Neural Network for Joint PM2.5 and O3 Forecasting</a></td><td>22</td><td>0</td><td>LG</td><td>대기질 GNN 예측, 로봇 무관함</td></tr>
<tr><td>468</td><td><a href='https://arxiv.org/abs/2612.15914'>Accelerating QSAR Modeling with Human-AI Collaboration: A Case Study from a Computational Blind Challenge</a></td><td>22</td><td>0</td><td>LG</td><td>QSAR 협업 사례 연구, 로봇 무관함</td></tr>
<tr><td>469</td><td><a href='https://arxiv.org/abs/2612.16329'>Changing Only the Final Selection Rule in Prompt Search: A Descriptive Study and a Preregistered Replication</a></td><td>22</td><td>0</td><td>NLP</td><td>prompt 탐색 최종 선택 규칙 기술 연구임</td></tr>
<tr><td>470</td><td><a href='https://arxiv.org/abs/2612.17228'>AgentOpt v0.2 Technical Report: Cost-Efficient Multi-Objective Client-Side Optimization for LLM Agent Systems</a></td><td>22</td><td>0</td><td>NLP</td><td>LLM workflow 모델 할당 비용 최적화, 로봇 무관함</td></tr>
<tr><td>471</td><td><a href='https://arxiv.org/abs/2612.15517'>Building concordant, contamination-resistant synthetic replacements for private clinical LLM benchmarks</a></td><td>22</td><td>0</td><td>NLP</td><td>임상 벤치마크 합성 대체임. 로봇 무관함</td></tr>
<tr><td>472</td><td><a href='https://arxiv.org/abs/2612.15964'>BAE: Machine Translation Evaluation Beyond Semantic Adequacy</a></td><td>22</td><td>0</td><td>NLP</td><td>번역 평가 BAE임</td></tr>
<tr><td>473</td><td><a href='https://arxiv.org/abs/2612.16005'>CoMeL: Core Entity-Driven Medical Knowledge Extraction with Large Language Models</a></td><td>22</td><td>0</td><td>NLP</td><td>의료 지식 추출임. 로봇 무관함</td></tr>
<tr><td>474</td><td><a href='https://arxiv.org/abs/2612.16303'>Scale or Scrutiny? Evaluating a Conversational Fact-Checking Assistant with LLM Simulators and Professional Fact-Checkers</a></td><td>22</td><td>0</td><td>NLP</td><td>팩트체크 어시스턴트 평가임</td></tr>
<tr><td>475</td><td><a href='https://arxiv.org/abs/2612.16375'>CareCall-Bench: Do AI Front-Desk Agents Stay Safe and Private When Patients Call in Hinglish?</a></td><td>22</td><td>0</td><td>NLP</td><td>Hinglish 병원 에이전트 벤치마크임</td></tr>
<tr><td>476</td><td><a href='https://arxiv.org/abs/2612.17262'>Combinatorial grammar without lexical conservation in the Voynich codex</a></td><td>22</td><td>0</td><td>NLP</td><td>Voynich 필사본 문법 분석으로 로보틱스 무관함</td></tr>
<tr><td>477</td><td><a href='https://arxiv.org/abs/2612.17197'>Membrane Intelligence | Heart QC and DIWER: Architecture Level Hallucination Control Through Deterministic Governance, Evidence Reasoning, and Auditable Large Language Models</a></td><td>22</td><td>0</td><td>LG</td><td>deterministic governance로 hallucination을 막는다는 주장 위주 글로 근거 약함</td></tr>
<tr><td>478</td><td><a href='https://arxiv.org/abs/2612.17253'>Axiom@mReDDIT2026: A Cost-Sensitive Learning Approach to Multilingual Regret Detection and Domain Identification</a></td><td>22</td><td>0</td><td>NLP</td><td>HASOC 후회 탐지 shared task 시스템 보고임</td></tr>
<tr><td>479</td><td><a href='https://arxiv.org/abs/2612.17306'>Smoke on the AI Waters: Benevolent Intentions, Unintended Consequences. A Perspective on AI Alignment through Representational Shifts</a></td><td>22</td><td>0</td><td>AI</td><td>AI 정렬에 대한 관점 글로 실험 기여 없음</td></tr>
<tr><td>480</td><td><a href='https://arxiv.org/abs/2612.16417'>Activity Recognition Using Multimodal Data and Artificial Intelligence: Application to the Detection of the Impact Moment in Human Falls</a></td><td>20</td><td>1</td><td>CV</td><td>낙상 충격 순간 검출 학위논문으로 도메인 특화임</td></tr>
<tr><td>481</td><td><a href='https://arxiv.org/abs/2612.16324'>SAR-2DGS: Resolution-Decoupled 2D Gaussian Surfel Splatting for Explicit 3D Surface Reconstruction from Multi-View SAR Images</a></td><td>20</td><td>0</td><td>3D Vision</td><td>SAR 2DGS 표면 복원으로 도메인 특화임</td></tr>
<tr><td>482</td><td><a href='https://arxiv.org/abs/2612.16338'>From Change Captions to Semantic Tags: Multi-Task Change Understanding in Remote Sensing</a></td><td>20</td><td>0</td><td>CV</td><td>원격탐사 변화 캡션 태깅으로 도메인 특화임</td></tr>
<tr><td>483</td><td><a href='https://arxiv.org/abs/2612.16520'>Sepia: A Public Framework for Evaluating Pathology Foundation Models on Immunohistochemistry</a></td><td>20</td><td>0</td><td>CV</td><td>병리 IHC 평가 프레임워크로 도메인 특화임</td></tr>
<tr><td>484</td><td><a href='https://arxiv.org/abs/2612.16588'>TesserOn: Synchronized Multi-View Video Virtual Try-On from a Single Video</a></td><td>20</td><td>0</td><td>Video</td><td>multi-view 가상 착용 영상 생성으로 로봇과 무관함</td></tr>
<tr><td>485</td><td><a href='https://arxiv.org/abs/2612.16771'>Ensembles of Vision-Language Models for Information Extraction from Historical Archival Records</a></td><td>20</td><td>0</td><td>Multimodal</td><td>고문서 정보 추출 VLM 앙상블임</td></tr>
<tr><td>486</td><td><a href='https://arxiv.org/abs/2612.15816'>Does machine learning on Raman spectra still need preprocessing? A benchmark from chemometrics to tabular foundation models</a></td><td>20</td><td>0</td><td>LG</td><td>Raman 분광 전처리 benchmark, 로봇 무관함</td></tr>
<tr><td>487</td><td><a href='https://arxiv.org/abs/2612.16006'>Resolving Variational Antiparallel Equilibrium and Curvature Bottlenecks in Deep Biharmonic PDEs</a></td><td>20</td><td>0</td><td>LG</td><td>biharmonic PDE Deep Ritz 학습, 로봇 무관함</td></tr>
<tr><td>488</td><td><a href='https://arxiv.org/abs/2612.16101'>ReTRY: Reusable Tree Representations Yielding Explanations across Interaction Orders and Indices</a></td><td>20</td><td>0</td><td>LG</td><td>트리 앙상블 설명 도구, 로봇 무관함</td></tr>
<tr><td>489</td><td><a href='https://arxiv.org/abs/2612.16335'>TrussOrbit: Edge-Orbit Sequence Modeling for Truss Metamaterial Inverse Design</a></td><td>20</td><td>0</td><td>Generative</td><td>truss 메타물질 역설계, 로봇 무관함</td></tr>
<tr><td>490</td><td><a href='https://arxiv.org/abs/2612.16337'>ADAPT: Aggregate, Defer, and Align for Reliable Phenotype Screening under Treatment and Experiment Shift</a></td><td>20</td><td>0</td><td>LG</td><td>세포 표현형 screening 신뢰도 처리, 로봇 무관함</td></tr>
<tr><td>491</td><td><a href='https://arxiv.org/abs/2612.16346'>DeepAM: Tropical Cyclone Intensity Forecasting via Storm-Centered Angular-Momentum Field Learning</a></td><td>20</td><td>0</td><td>LG</td><td>태풍 강도 예측 표현 학습, 로봇 무관함</td></tr>
<tr><td>492</td><td><a href='https://arxiv.org/abs/2612.16402'>Joint KV Cache Scheduling and Resource Allocation for Collaborative LLM Inference in Wireless Edge Networks</a></td><td>20</td><td>0</td><td>NLP</td><td>무선 환경 KV cache 스케줄링, 로봇 무관함</td></tr>
<tr><td>493</td><td><a href='https://arxiv.org/abs/2612.16458'>GRAND: Reframing and Mitigating Domain Shift from a Role-and-Normality Perspective for Generalist Graph Anomaly Detection</a></td><td>20</td><td>0</td><td>LG</td><td>그래프 이상 탐지 domain shift, 로봇 무관함</td></tr>
<tr><td>494</td><td><a href='https://arxiv.org/abs/2612.16952'>HIAC: Historical Innovation-Aware Correction for Grid-to-Station Weather Forecasting</a></td><td>20</td><td>0</td><td>LG</td><td>기상 station 예측 보정, 로봇 무관함</td></tr>
<tr><td>495</td><td><a href='https://arxiv.org/abs/2612.17129'>Unbiased Permanent Estimation via Wavefront Belief Propagation</a></td><td>20</td><td>0</td><td>LG</td><td>permanent 추정 belief propagation, 로봇 무관함</td></tr>
<tr><td>496</td><td><a href='https://arxiv.org/abs/2612.15785'>Running a Lap Until LLMs Output the Same Word: Language Models Converge Faster and More Directly Than Humans in As One</a></td><td>20</td><td>0</td><td>NLP</td><td>LLM의 단어 수렴 게임 분석임</td></tr>
<tr><td>497</td><td><a href='https://arxiv.org/abs/2612.16435'>Cross-Path Sub-Hierarchy Decoding with Negative Supervision for Hierarchical Text Classification</a></td><td>20</td><td>0</td><td>NLP</td><td>계층적 텍스트 분류 디코딩임</td></tr>
<tr><td>498</td><td><a href='https://arxiv.org/abs/2612.16506'>Rubric Decomposition and Text Grounding for Interpretable Educational Free-Text Scoring</a></td><td>20</td><td>0</td><td>NLP</td><td>교육 자유서술 채점 해석임</td></tr>
<tr><td>499</td><td><a href='https://arxiv.org/abs/2612.15820'>AI Goes Mainstream: The Scaling Era and the Rise of Generative AI</a></td><td>20</td><td>0</td><td>AI</td><td>AI100 보고서 소개글로 연구 기여 아님</td></tr>
<tr><td>500</td><td><a href='https://arxiv.org/abs/2612.17234'>Finite Characterizability of $\mathcal{E\mkern-2mu L}$ and $\mathcal{E\mkern-2mu LI}$ Ontologies</a></td><td>20</td><td>0</td><td>AI</td><td>EL 온톨로지 유한 특성화 이론으로 로보틱스 무관함</td></tr>
<tr><td>501</td><td><a href='https://arxiv.org/abs/2612.16282'>Validation of Moremi Asabia Agent on the Ethio-CXR Dataset: A Radiologist-Reviewed Diagnostic Accuracy Study</a></td><td>18</td><td>0</td><td>Multimodal</td><td>흉부 X선 에이전트 검증 연구로 도메인 특화임</td></tr>
<tr><td>502</td><td><a href='https://arxiv.org/abs/2612.16410'>PrimateBench: A Multi-Species Video Benchmark for Fine-Grained Primate Behavior Understanding</a></td><td>18</td><td>0</td><td>Video</td><td>영장류 행동 벤치마크로 도메인 특화임</td></tr>
<tr><td>503</td><td><a href='https://arxiv.org/abs/2612.16763'>EU-Fusion: Conflict-Aware Evidential Fusion with Pixel-Wise Uncertainty for Clinical-Prompt-Guided Fundus Image Enhancement</a></td><td>18</td><td>0</td><td>Medical</td><td>안저 영상 개선 불확실성 융합임</td></tr>
<tr><td>504</td><td><a href='https://arxiv.org/abs/2612.15876'>RoLGaL: Robust Learning for CVR Prediction via Guardrail-Guided Labeling</a></td><td>18</td><td>0</td><td>LG</td><td>광고 CVR label noise, 로봇 무관함</td></tr>
<tr><td>505</td><td><a href='https://arxiv.org/abs/2612.16153'>Scaling laws are not universal for glucose foundation models</a></td><td>18</td><td>0</td><td>LG</td><td>혈당 foundation model scaling law, 로봇 무관함</td></tr>
<tr><td>506</td><td><a href='https://arxiv.org/abs/2612.16419'>Bayesian Optimization for Tea Brewing</a></td><td>18</td><td>0</td><td>LG</td><td>차 우리기 BO 입문 튜토리얼, 새 기여 약함</td></tr>
<tr><td>507</td><td><a href='https://arxiv.org/abs/2612.16459'>SAFE-GAD: Camouflage-Aware Graph Anomaly Detection with Spatial-Spectral Representation Learning and Frequency-Gated Scoring</a></td><td>18</td><td>0</td><td>LG</td><td>그래프 이상 탐지 camouflage, 로봇 무관함</td></tr>
<tr><td>508</td><td><a href='https://arxiv.org/abs/2612.16803'>VIGIL: Variance-Informed Latent Guidance for Private Time Series Generation</a></td><td>18</td><td>0</td><td>Generative</td><td>프라이버시 시계열 생성, 로봇 무관함</td></tr>
<tr><td>509</td><td><a href='https://arxiv.org/abs/2612.15518'>Algorithmic Accuracy or Popular Parroting? Large Language Models and Crowd Bias in the FIFA World Cup 2026</a></td><td>18</td><td>0</td><td>NLP</td><td>월드컵 예측 LLM 군중 편향 분석임. 가치 낮음</td></tr>
<tr><td>510</td><td><a href='https://arxiv.org/abs/2612.15576'>Darija Transformer: A From-Scratch Transformer Encoder for Algerian Dialect Sentiment Classification</a></td><td>18</td><td>0</td><td>NLP</td><td>알제리 방언 감성 분류 encoder임. 낮은 novelty임</td></tr>
<tr><td>511</td><td><a href='https://arxiv.org/abs/2612.15722'>Possible Words: Morphological Productivity of LLM Italian Neologisms</a></td><td>18</td><td>0</td><td>NLP</td><td>이탈리아어 신조어 형태 생산성 분석임</td></tr>
<tr><td>512</td><td><a href='https://arxiv.org/abs/2612.15763'>Clustering Analysis for Error Detection in Named Entity Recognition Datasets</a></td><td>18</td><td>0</td><td>NLP</td><td>NER 오류 탐지 클러스터링임. 낮은 novelty임</td></tr>
<tr><td>513</td><td><a href='https://arxiv.org/abs/2612.16054'>A Four-Layer Neurosymbolic Hyperontology Architecture for Local Retrieval-Augmented Generation: Integrating Syntactic n-Grams, Soft Cosine Similarity, Meaning-Text Lexical Functions, and Arithmetic Congruence Indexing</a></td><td>18</td><td>0</td><td>NLP</td><td>신경기호 RAG 하이퍼온톨로지임. 근거 약함</td></tr>
<tr><td>514</td><td><a href='https://arxiv.org/abs/2612.16849'>Mask-Aligned Class Activation Maps for Brain Tumor MRI: A Controlled Evaluation of Localization, Annotation Cost, and Reliability</a></td><td>15</td><td>0</td><td>Medical</td><td>뇌종양 CAM 평가로 도메인 특화임</td></tr>
<tr><td>515</td><td><a href='https://arxiv.org/abs/2612.16931'>Training Mask Design Influences Generalization More Than Training Accuracy in Neuron Segmentation</a></td><td>15</td><td>0</td><td>Medical</td><td>뉴런 분할 마스크 설계 분석임</td></tr>
<tr><td>516</td><td><a href='https://arxiv.org/abs/2612.16976'>OmniPathBench: A Comprehensive Benchmark for Pathology MLLMs Across Visual Modalities and Clinical Tasks</a></td><td>15</td><td>0</td><td>Medical</td><td>병리 MLLM 벤치마크임</td></tr>
<tr><td>517</td><td><a href='https://arxiv.org/abs/2612.16002'>Physiological Parameter Recovery from Few-Qubit Quantum Encodings of Biosignals</a></td><td>15</td><td>0</td><td>LG</td><td>양자 인코딩 생체신호 비교, 로봇 무관함</td></tr>
<tr><td>518</td><td><a href='https://arxiv.org/abs/2612.16205'>EEG-Based Four-Level Fear Classification: Protocol-Dependent Performance and Variability in Few-Trial Personalization</a></td><td>15</td><td>0</td><td>LG</td><td>EEG 공포 분류 프로토콜 비교, 로봇 무관함</td></tr>
<tr><td>519</td><td><a href='https://arxiv.org/abs/2612.16289'>ADFR-iSAE Framework for Advanced Persistent Threat (APT) Attack Detection</a></td><td>15</td><td>0</td><td>LG</td><td>APT 탐지 프레임워크, 로봇 무관함</td></tr>
<tr><td>520</td><td><a href='https://arxiv.org/abs/2612.16487'>Recurrent Neural Network Architectures for Predicting Microstructure Evolution in Laser-Based Additive Manufacturing</a></td><td>15</td><td>0</td><td>LG</td><td>적층제조 미세구조 RNN 예측, 로봇 무관함</td></tr>
<tr><td>521</td><td><a href='https://arxiv.org/abs/2612.16752'>Force-Field-Aligned Equivariant Path Complex Neural Networks for Learning Interatomic Potentials</a></td><td>15</td><td>0</td><td>LG</td><td>원자간 포텐셜 GNN, 로봇 무관함</td></tr>
<tr><td>522</td><td><a href='https://arxiv.org/abs/2612.16802'>SPOT: Feature Presence Guided Gradient Inversion Attacks on Healthcare Data</a></td><td>15</td><td>0</td><td>LG</td><td>의료 gradient inversion 공격, 로봇 무관함</td></tr>
<tr><td>523</td><td><a href='https://arxiv.org/abs/2612.16898'>Multidimensional Scaling by Stochastic Gradient Descent</a></td><td>15</td><td>0</td><td>LG</td><td>MDS SGD 구현, 로봇 무관함</td></tr>
<tr><td>524</td><td><a href='https://arxiv.org/abs/2612.16973'>Reinforcement Learning for Memory-Aware Equivalence Checking of Quantum Circuits</a></td><td>15</td><td>0</td><td>RL</td><td>양자 회로 동등성 검사 RL, 로봇 무관함</td></tr>
<tr><td>525</td><td><a href='https://arxiv.org/abs/2612.16376'>Jamming Utilization: An Evaluation Hazard in Learned Frequency-Hopping Receivers</a></td><td>12</td><td>0</td><td>LG</td><td>주파수 도약 수신기 평가 문제, 로봇 무관함</td></tr>
<tr><td>526</td><td><a href='https://arxiv.org/abs/2612.16490'>Comparing approaches to deep learning in Fortran</a></td><td>12</td><td>0</td><td>LG</td><td>Fortran 딥러닝 접근 비교, 로봇 무관함</td></tr>
<tr><td>527</td><td><a href='https://arxiv.org/abs/2612.16555'>AgeSafer: Aligning Interests and Age-appropriate Regulation in Child-oriented Trustworthy Recommendation Systems</a></td><td>12</td><td>0</td><td>LG</td><td>아동용 추천 규제 정렬, 로봇 무관함</td></tr>
<tr><td>528</td><td><a href='https://arxiv.org/abs/2612.16676'>TFPP-LLM: Temporal-Frequency Poly-Scale Patching for LLM-Based Topology-Agnostic Mobile Traffic Forecasting</a></td><td>12</td><td>0</td><td>LG</td><td>이동통신 트래픽 예측 LLM, 로봇 무관함</td></tr>
<tr><td>529</td><td><a href='https://arxiv.org/abs/2612.16685'>Multi-physics-informed neural networks enable reliable hydrogen-flow prediction in proton exchange membrane water electrolysis</a></td><td>12</td><td>0</td><td>LG</td><td>수소 흐름 PINN 예측, 로봇 무관함</td></tr>
<tr><td>530</td><td><a href='https://arxiv.org/abs/2612.16795'>QuadGlyph-JEPA: Visual Market Encodings, Matched Pretraining Controls, and an Empirical Test of Target Alignment on Listed Equities</a></td><td>12</td><td>0</td><td>LG</td><td>주가 시각 인코딩 JEPA, 로봇 무관함</td></tr>
<tr><td>531</td><td><a href='https://arxiv.org/abs/2612.16877'>Toroidal Graph Drawing by Stochastic Gradient Descent</a></td><td>12</td><td>0</td><td>LG</td><td>토러스 graph drawing, 로봇 무관함</td></tr>
<tr><td>532</td><td><a href='https://arxiv.org/abs/2612.16959'>Time-Series Foundation Models for Pre-Season Yield Forecasting in Data-Sparse Sub-Saharan Africa</a></td><td>12</td><td>0</td><td>LG</td><td>수확량 예측 시계열 foundation model, 로봇 무관함</td></tr>
<tr><td>533</td><td><a href='https://arxiv.org/abs/2612.17051'>Evidence-Grounded OTC Medication Identification with Compact Models and a Large Language Model</a></td><td>12</td><td>0</td><td>LG</td><td>일반의약품 식별, 로봇 무관함</td></tr>
<tr><td>534</td><td><a href='https://arxiv.org/abs/2612.17188'>Calibrated on Average, Biased for the Class: Peer-Informed Recalibration of Knowledge-Tracing Forecasts</a></td><td>12</td><td>0</td><td>LG</td><td>지식 추적 보정 편향, 로봇 무관함</td></tr>
<tr><td>535</td><td><a href='https://arxiv.org/abs/2612.17247'>Hierarchically Gated Spiking Neural Networks for Interpretable Arrhythmia Detection</a></td><td>12</td><td>0</td><td>LG</td><td>부정맥 탐지 SNN, 로봇 무관함</td></tr>
<tr><td>536</td><td><a href='https://arxiv.org/abs/2612.16689'>Development and internal validation of an XGBoost model for predicting depressive symptom severity using wearable data in RADAR-MDD</a></td><td>10</td><td>0</td><td>LG</td><td>우울 증상 XGBoost 예측, 로봇 무관함</td></tr>
<tr><td>537</td><td><a href='https://arxiv.org/abs/2612.16832'>Learning Rider Habits for Automatic Gear Shift Prediction on Smart Bicycles with Environment Sensing</a></td><td>10</td><td>0</td><td>LG</td><td>스마트 자전거 기어 예측, 로봇 무관함</td></tr>
<tr><td>538</td><td><a href='https://arxiv.org/abs/2612.16834'>Benchmarking Causal Machine Learning for Heterogeneous Dose-Response in African Smallholder Agriculture</a></td><td>10</td><td>0</td><td>LG</td><td>비료 반응 causal ML benchmark, 로봇 무관함</td></tr>
</tbody></table>

</details>
