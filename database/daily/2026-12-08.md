# 오늘의 arXiv Top 15: 2026-12-08 (화)

> 대상: cs.CV, cs.LG, cs.RO, cs.CL, cs.AI 의 **New submissions 전수 평가**

**신규 논문 수: 전체 1324편 → 중복 제거 후 1324편 (이번 평가 대상 1324편)**

| 카테고리 | New submissions |
|---|---|
| cs.CV | 451 |
| cs.LG | 304 |
| cs.RO | 212 |
| cs.CL | 133 |
| cs.AI | 224 |

---

## Top 15

### 1. A Twin Knows What Pixels Don't: Video Generators as Physically Grounded Robot World Models (82점)

[arXiv](https://arxiv.org/abs/2612.08422) · [PDF](https://arxiv.org/pdf/2612.08422) · [alphaXiv](https://www.alphaxiv.org/abs/2612.08422) (요약 있음) · [프로젝트 페이지](https://chenchen235.github.io/TwinWM/)

- **저자**: Chen Chen, Chaonan Ji, Hanzhuo Huang, Xiaoqiang Liu, Guoxin Zhang, Pengfei Wan
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> action-conditioned video world model이 집기 성공과 실패를 구분하지 못하는 문제를, 보정된 digital twin을 학습 때만 써서 접촉 결과를 검증하고, 이를 preference 학습에 쓰는 방식으로 줄임. 처음 보는 배치에서 twin이 성공한 놓기를 맞게 예측한 비율이 48.1%에서 64.8%로 오름.

**무슨 문제인가**

action-conditioned video world model은 첫 장면과 로봇 action을 받아 미래 영상을 만들고, policy 평가나 offline 학습에 쓰임. 그런데 학습이 pixel reconstruction이라 화면에서 작은 비중인 손가락과 물체의 접촉이 loss에 거의 반영되지 않음. 그래서 팔이 같은 궤적으로 그릇까지 가면 물체를 못 잡았어도 잡은 것처럼 그리기 쉽고, 실패한 policy가 성공으로 평가됨. 기록된 demonstration에는 실제로 실행한 결과 하나만 있어서, action을 조금 바꿨을 때의 결과(counterfactual)를 가르칠 정답도 없음.

**어떻게 푸나**

TwinWM은 33B video-audio 생성 모델(MiniMax H3)을 multi-view robot world model로 바꿈. 팔마다 32차원 관절 action을 stereo audio 경로로 넣어 영상 frame과 시간을 맞추고, camera pose는 PRoPE(카메라 사이 상대 자세를 attention에 넣는 위치 인코딩)로 넣음. 학습 때는 Isaac Sim으로 만든 보정된 digital twin이 같은 초기 상태에서 같은 action과, 그리퍼를 계속 열기·멈추기·일찍 놓기·yaw 바꾸기 같은 counterfactual action을 실행함. 생성 영상에서는 SAM 2 mask에 그리퍼와 물체 mesh를 맞춰 3D 자세와 접촉 시점을 복원함. 이를 관통·미끄러짐 같은 물리 타당성 점수와 twin 궤적·결과와의 일치 점수로 채점함. 같은 action에 대한 후보 영상 4개가 접촉 사건에서 갈리면 순위를 매겨 TwinPO(Twin Preference Optimization)로 rank-128 LoRA를 학습함. TwinPO는 접촉 구간과 그리퍼·물체 영역에 가중치를 더 준 Flow-DPO(flow matching 모델용 DPO)이고, 후보가 모두 들기에 실패하면 twin 영상을 승자로 씀. 추론 때는 twin 없이 카메라 영상과 관절 action만 받음.

**결과**

- AgileX Piper 집어 그릇에 놓기에서 학습에 없던 11개 장면·18개 배치를 평가함(316 rollout, 판정은 고정된 multi-view VLM). twin이 성공한 162회 중 world model도 성공으로 예측한 비율이 SFT만 한 모델의 48.1%에서 64.8%로 오름. 집는 위치를 옆으로 어긋나게 한 290개 구간에서 들림 확률 곡선의 twin 대비 오차는 0.141에서 0.038로 내림.
- 같은 후보와 학습량에서 보상만 바꾼 비교(seed 0, twin 성공 81회)에서 VLM 보상은 놓기 recall을 49.4%에서 28.4%로 떨어뜨리고 TwinPO는 61.7%로 올림. 곡선 오차는 물리 타당성 점수만 쓰면 0.128, twin 일치 점수만 쓰면 0.072, 둘을 합치면 0.038임.
- π0.5 checkpoint 5개를 world model 안에서 closed-loop로 돌려 매긴 순위와 twin 안 성공률 순위의 Spearman 상관이 0.616에서 0.895로 오름(closed-loop 전용 adapter 사용). SFT 모델이 놓기 성공으로 예측한 23회를 twin에서 다시 실행하면 9회만 성공함. 순 오차 1.7퍼센트포인트는 rendering bias +23.3퍼센트포인트와 policy drift -21.7퍼센트포인트가 상쇄된 결과였음.
- 실제 demonstration이 33개뿐인 어두운 Franka FR3 작업대에서, twin episode 1,593개를 섞어 SFT만 한 모델은 9개 policy 순위 상관이 0.24에 그침. 이어서 TwinPO를 거치면 0.77(95% CI 0.12~0.89)로 오르고, 실제 첫 장면에서 시작한 closed-loop 거짓 놓기는 56.5%에서 0%로 내림.

**한계**

policy 순위의 정답은 실로봇 성공률이 아니라 보정된 twin 안 성공률이라, 실제 하드웨어 평가와의 일치는 보이지 않음. 방법은 플랫폼마다 카메라·로봇·물체 mesh를 맞춘 twin이 있어야 하고, preference 품질도 twin 물리 정확도에 묶임. 33B 모델을 autoregressive로 돌려 계산이 크고, 본문에서 코드 공개 여부는 확인 불가함.

**누리랩 연구와의 연결**

- world model 기반 policy 평가에서 그럴듯한 영상과 맞는 접촉 결과가 다르다는 점을 정량으로 보임. 이 논문은 world model 평가 오차를 rendering bias와 policy drift로 나눔. rendering bias는 같은 action을 twin에서 다시 실행한 결과와 예측의 차이이고, policy drift는 world model 위에서 policy action이 달라져 생긴 차이임. 이 분해식은 world model로 failure detection을 할 때 검증 도구로 바로 쓸 수 있음.
- simulator로 counterfactual action의 결과를 만들어 video world model을 정렬하는 방식이라, counterfactual reasoning과 test-time planning용 world model 연구의 비교 대상이 됨.

*대표 그림: (a)는 실제 작업대를 digital twin으로 다시 만들어 action을 재실행하는 구조를 그림. (b)는 같은 action에서 SFT 모델은 블록을 탁자에 남기고 TwinWM은 그릇에 넣는 예측을 보임. (c)는 감독 방식별 놓기 recall(SFT 49.4%, 승자 영상만 다시 학습한 RFT 38.3%, VLM 보상 28.4%, kinematic 점수만 쓴 경우 45.7%, TwinPO 61.7%), (d)는 집는 위치 어긋남에 따른 들림 확률 곡선임.*

*영상: [같은 첫 장면과 같은 action에서 실제 로봇, SFT 모델, TwinWM의 결과를 차례로 보여 주는 저자 프로젝트 페이지 영상임.](https://blog-media.assets.alphaxiv.org/videos/01a25399-428a-7f8e-967d-47fe0af3dd99/78cc21ab-679b-4cc6-800c-663d6b838cba) (alphaXiv 요약에서 가져옴)*

---

### 2. WE-Dream: Generalizable Humanoid World-Action Models with Latent-Action Pretraining and Routed Attention (80점)

[arXiv](https://arxiv.org/abs/2612.10741) · [PDF](https://arxiv.org/pdf/2612.10741) · [alphaXiv](https://www.alphaxiv.org/abs/2612.10741) (요약 있음) · [프로젝트 페이지](https://yuewangwe.github.io/WE-Dream/)

- **저자**: Liang Heng, Boqian Li, Weiduo Yuan, Hongyi Jing, Songlin Wei, Jionghao Wang, Xiawei Liu, Muchen Xu 외 5명
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 72점
- **학회**: IEEE 학술지 계열 양식 (추정) · 근거: IEEE 2단 양식, 16쪽
- **읽은 원문**: PDF 전문

> 사람 1인칭 영상에서 뽑은 latent action으로 16B world-action model을 사전학습하고, 배포 때는 미래 영상을 만들지 않고 행동만 예측하게 해 Unitree G1 휴머노이드 policy를 만듦. 처음 보는 기술 조합 과제 4개의 평균 성공률이 72.5%로, 가장 강한 외부 baseline DreamZero의 7.5%보다 높음.

**무슨 문제인가**

가정용 휴머노이드는 걷기, 돌기, 무릎 꿇기와 손 조작을 함께 하면서 낯선 물체와 새 지시에도 대응해야 함. 기술, 물체, 장면의 모든 조합을 로봇 teleoperation으로 모으기는 비싸므로 사람 1인칭(egocentric) 영상으로 사전학습하려는 시도가 많음. 그런데 사람 손 자세를 행동 정답으로 쓰면 손 크기와 관절 구조가 로봇과 달라 그대로 옮기기 어려움. 또 world-action model(WAM: 미래 영상과 행동을 함께 예측하는 모델)은 추론 때 미래 영상까지 생성해야 해서 실시간 전신 제어에 느림.

**어떻게 푸나**

WE-Dream은 Wan2.1-I2V-14B에서 시작한 16B DiT로, 머리 카메라 영상 이력, 언어 지시, 관절 상태를 받아 앞으로 24 step의 전신 행동 묶음을 flow matching으로 예측함. 사전학습에서는 고정된 latent action model(LAM: 인접한 두 frame 사이 변화를 32차원 코드로 요약하는 모델, DreamDojo 공개 checkpoint)이 만든 코드를 사람 영상의 행동 정답으로 씀. 사후학습에서는 같은 모델을 G1의 80차원 명령(손 14, 목 2, SONIC 전신 제어기에 넣을 몸 latent 64)과 45차원 상태에 맞추고, 9개 과제 시연으로 한 모델을 학습함. routed attention은 학습 때 행동 query가 노이즈 섞인 미래 영상 token을 볼지 말지를 확률 0.5로 섞는 방식이며, 두 경로 모두 영상과 행동 loss를 함께 받음. 배포 때는 미래 영상을 보지 않는 action-only 경로만 써서 DiT 한 번에 처리하는 token이 465개에서 25개로 줄어듦. 여기에 FP8 양자화와 real-time chunking을 붙여 RTX 5090 한 장에서 30 Hz 명령을 끊김 없이 내보냄.

**결과**

- 처음 보는 기술 조합 과제 4개(L2, 처음 보는 물체 사용, 과제당 10회)의 평균 성공률이 사람 영상 10k시간으로 사전학습한 WE-Dream-10k는 72.5%이고 가장 강한 외부 baseline DreamZero는 7.5%임. 위치·물체·배경을 바꾼 L1 6개 조건에서는 WE-Dream-10k 86.7%, Cosmos3 35.0%임.
- 같은 2k시간 사람 영상으로 사전학습 정답만 바꿔 비교함. 학습한 9개 과제(ID) 성공률은 latent action 81.1%, 손 자세 61.1%, 행동 없이 영상만 47.8%, 사람 영상 사전학습 없음 40.0%임. L2에서는 62.5%, 22.5%, 5.0%, 2.5%로 차이가 더 벌어짐.
- ID 9개 과제(과제당 10회) 평균 성공률이 WE-Dream-10k 90.0%로, WAM 중 가장 강한 Cosmos3의 47.8%와 VLA 중 가장 강한 Ψ0(사람 동작을 행동 정답으로 쓰는 휴머노이드 foundation model)의 45.6%보다 높음. 사전학습 영상을 2k에서 10k시간으로 늘리면 81.1%에서 90.0%로 오름.
- 사람 영상 사전학습 없이 Wan2.1에서 바로 사후학습한 routing ablation에서, 혼합 학습 후 action-only 추론은 40.0%로 action-only만 학습한 25.6%보다 높고 같은 checkpoint의 joint 추론 38.9%와 비슷함. 지연은 751 ms에서 260 ms로 줄어듦.

**한계**

실로봇 평가는 G1 한 기종, 한 방에서 모은 5.07시간 시연, 조건당 10회 시행뿐이라 성공률 차이의 통계적 신뢰구간은 제시되지 않음. routing ablation은 사람 영상 사전학습 없이 성공률 40% 수준에서 한 것이라, 10k 모델에서도 action-only와 joint가 비슷한지는 보이지 않음. 10k시간 사전학습 영상의 대부분은 저자가 자체 수집한 사람 1인칭 영상 EgoWE이고, latent action 목표는 DreamDojo의 LAM에 기대고 있음.

**누리랩 연구와의 연결**

- world model을 VLA policy로 쓰되 추론 때 미래 영상 생성을 빼는 설계와, 사람 영상의 행동 정답으로 손 자세 대신 latent action을 쓰는 비교가 같은 조건에서 정리되어 있음. 우리 world model 기반 manipulation policy의 사전학습 목표를 고를 때 직접 비교 근거가 됨.
- 학습 과제의 기술을 새 순서로 이어 붙이는 L2 평가 설계는 skill chaining과 long-horizon 일반화를 실로봇으로 재는 benchmark 구성의 참고가 됨.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 사람 영상 사전학습(LAM이 만든 latent action), G1 사후학습, joint와 action-only 경로를 섞는 공유 DiT, action-only 추론으로 SONIC 전신 제어기에 30 Hz 명령을 보내는 배포 과정을 차례로 보여 줌.*

---

### 3. From Foresight to Insight: Grounding Robotic Manipulation in Physical Dynamics (78점)

[arXiv](https://arxiv.org/abs/2612.09072) · [PDF](https://arxiv.org/pdf/2612.09072) · [alphaXiv](https://www.alphaxiv.org/abs/2612.09072) (요약 있음)

- **저자**: Zican Hu, Jinmei Liu, Xuyang Hu, Xinyi Xie, Zhimin Gao, Linjie Li, Zhiqiang Tao, Zhenhong Sun 외 6명
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> world action model이 미래 장면을 예측하도록 학습하는 목표를, 로봇 팔 전체와 과제 물체가 표시된 제3자 시점 영상으로 바꿈. 깨끗한 장면에서 배워 무작위 장면에서 평가할 때 Fast-WAM의 성공률이 1.50%에서 12.75%로 오르고, 실로봇 과제 4개·방해물 조건 2개·backbone 2개의 평균 성공률은 31.25퍼센트포인트 오름.

**무슨 문제인가**

WAM(world action model)은 행동과 함께 미래 영상을 예측하도록 학습하는 policy임. 저자들은 먼저 기존 WAM인 Motus와 LingBot-VA에서 미래 예측 loss를 빼고 미래 영상 token을 noise로 바꾼 action-only 변형을 만들어 비교함. 학습과 평가 장면이 같을 때는 차이가 거의 없었지만, 깨끗한 장면에서 배워 무작위 장면에서 평가하면 성공률이 상대적으로 54%와 63% 낮아짐. 미래 예측이 주로 일반화에 기여한다는 뜻이지만, 미래 예측을 넣어도 물체 정렬과 접촉 실패는 남음. 저자들은 그 원인을 예측 대상에서 찾음: 로봇에 달린 카메라 영상은 팔 일부와 그리퍼 주변만 보이고, 균일한 loss는 대부분 배경에 쓰임.

**어떻게 푸나**

GRIP(Grounding Robotic ManIpulation in Physical Dynamics)은 policy 입력은 그대로 두고 미래 예측의 정답 영상만 바꿈. 시뮬레이터(SAPIEN, MuJoCo)에서 demonstration을 다시 재생해 로봇과 작업대 전체가 보이는 시간 동기화된 제3자 시점 영상을 렌더링함. VLM(Qwen)이 지시문과 key frame에서 조작 물체와 놓을 목표를 고르고, SAM이 이를 분할해 물체 mask를 만듦. 기록된 end-effector 자세에 맞는 관절값을 URDF 기반 forward/inverse kinematics로 복원하고, 관절·링크·손끝 keypoint를 영상에 투영해 팔 skeleton을 그림. 손끝 간격으로 그리퍼 열림 상태도 표시됨. 물체 박스와 팔 skeleton을 얹은 영상이 미래 예측의 정답이 됨. 예측 loss는 물체 mask와 팔 영역에 더 큰 가중치를 줌(전체 loss 크기는 정규화로 유지). 행동 loss는 가중치 없이 그대로이고, 추론 때는 추가 카메라나 annotation 없이 기존 onboard 영상만 씀.

**결과**

- RoboTwin 2.0(양팔 조작 과제 50개 시뮬레이션 benchmark)에서 과제당 깨끗한 demonstration 200개로 학습하고 무작위 장면에서 평가함. 기존 WAM 세 개(Motus, LingBot-VA, 추론 때 미래 영상을 만들지 않는 Fast-WAM)에 GRIP을 적용함. 성공률이 Motus 45.90%에서 56.85%, LingBot-VA 37.75%에서 42.75%, Fast-WAM 1.50%에서 12.75%로 오름. 깨끗한 장면 평가에서는 변화가 2.60퍼센트포인트 이하임.
- Fast-WAM의 향상은 추론 때 미래 생성 없이 학습 신호만으로 난 것임. 무작위 장면에서 성공 0이던 46개 과제 중 33개가 0이 아닌 성공률을 얻음.
- LIBERO-PRO(위치·물체·환경·지시문 교란을 따로 거는 단팔 benchmark) 평균은 세 backbone에서 4.44~5.69퍼센트포인트 오름. 지시문(Semantic) 교란에서는 변화가 거의 없음.
- 실제 양팔 AgileX PiperX에서 과제 4개, 방해물 유무 2조건, 조건당 10회 평가함. 방해물 없을 때 Motus는 55.0%에서 87.5%, Fast-WAM은 30.0%에서 62.5%로 오름. 16개 조합 중 15개에서 오르고 1개는 같음.

**한계**

grounded target을 만들려면 시뮬레이터의 추가 시점과 정확한 kinematics가 필요하므로 학습 데이터가 시뮬레이션에 한정됨. 실로봇은 video expert를 고정하고 action expert만 demonstration 50개로 fine-tuning함. baseline도 같은 절차라 이득이 시뮬레이션 표현 전이 때문인지 다른 요인과 분리되지 않음. 복합 지시문이나 긴 과제 연쇄 없이 개별 과제만 평가했고, 언어 이해는 backbone에 기대며, 코드 공개 주소는 본문에서 확인 불가함.

**누리랩 연구와의 연결**

- world model의 예측 대상을 policy 관측과 분리해 학습 전용 privileged 표현으로 설계하는 사례임. VLA나 world model 기반 manipulation policy에 object-centric 또는 3D 표현을 예측 target으로 넣는 실험의 비교 대상이 됨.
- 남은 실패를 정렬 오차, 접촉 실패, 충돌로 나누고 ablation을 과제 유형별로 맞춘 분석은 failure diagnosis 연구에서 실패 유형별 원인을 나누는 틀로 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 방법의 차이를 그린 개념도임. 위쪽은 기존 WAM이 예측하는 head·wrist 카메라 미래 영상으로 팔이 일부만 보이고, 아래쪽은 GRIP이 예측하는 전역 시점 미래 영상에 과제 물체 박스와 팔 skeleton, 접근·들기·놓기 단계가 표시된 모습임.*

---

### 4. Code as DAgger: Teaching Robot Policies to Recover through Agentic Coding (78점)

[arXiv](https://arxiv.org/abs/2612.10332) · [PDF](https://arxiv.org/pdf/2612.10332) · [alphaXiv](https://www.alphaxiv.org/abs/2612.10332) (요약 있음) · [프로젝트 페이지](https://shunkaizhou.github.io/code-as-dagger/)

- **저자**: Shunkai Zhou, Puzhen Yuan, Yanjiang Guo, Yingdian Cao, Jianyu Chen, Hongbin Zha
- **분야**: Manipulation · robotics relevance 9/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> coding agent가 실패 rollout을 보고 오류를 일부러 일으킨 뒤 복구하는 프로그램을 한 번 작성하고, 그 프로그램이 만든 복구 궤적으로 π0.5를 학습함. RoboDojo 6개 과제의 평균 성공률이 25.7%에서 같은 update 수 기준 51.3%로, 학습을 3배 늘리면 59.3%로 오름.

**무슨 문제인가**

expert demonstration으로 학습한 imitation policy는 작은 행동 오차가 쌓이면 demonstration에 없던 상태로 들어가고, 거기서 되돌아오는 법을 모름. DAgger 계열은 학습자가 방문한 상태마다 사람이 교정해 줘야 해서 운영자 부담이 큼. 최근에는 generalist agent가 실행 중에 교정 행동을 주는 방법이 나왔음. 그러나 rollout마다 agent를 반복 호출하므로 지연과 API 비용이 rollout 수에 비례해 늘어남.

**어떻게 푸나**

Code as DAgger는 과제마다 coding agent(Codex, GPT-6 Astra)에게 과제 지시, expert demonstration, expert 데이터로 fine-tuning한 π0.5의 실패 rollout 영상 10개를 줌. agent는 관측된 실패와 있을 법한 이탈을 정리하고, 과제 수행·perturbation·복구 루틴을 담은 Python 프로그램 하나를 씀. 이 프로그램은 시뮬레이터에서 시험하며 고치고, 정상 수행과 perturbation 후 복구의 성공률이 모두 95% 이상이 되면 고정함. 고정된 프로그램은 물체 pose나 로봇 자세를 방향·크기를 바꿔 가며 한 episode에 한 번 흔들고, 현재 장면 상태로 복구 행동을 계산해 과제를 끝까지 수행함. perturbation 이후 구간만 기록하고 과제를 완전히 끝낸 궤적만 남기며, 이 단계에서는 agent를 다시 부르지 않음. 이렇게 얻은 복구 궤적과 expert demonstration을 섞어 6개 과제를 함께 하는 π0.5 policy 하나를 학습하고, 배포 때는 이 policy만 씀.

**결과**

- RoboDojo(시뮬레이션 양팔 조작 benchmark) 6개 과제를 Clean과 Random(배경·재질·조명·방해물 변화) 조건에서 각 25회 평가함. 평균 성공률이 expert만 쓴 π0.5의 25.7%에서 복구 궤적을 더하고 60,000 update로 학습한 policy(논문의 Ours+)의 59.3%로 오름. baseline은 20,000 update로 학습함.
- update 수를 20,000으로 맞춘 Ours는 평균 성공률 51.3%임. 학습 궤적 총 길이까지 맞추려고 expert demonstration 절반을 복구 궤적으로 바꾼 변형은 34.0%이고, Push T와 Sort Nesting Dolls에서는 이 변형의 이득이 일관되지 않음.
- 이미 흔들린 상태에서 시작해 과제를 끝내는 recovery success rate는 같은 300개 시작 상태에서 expert만 쓴 π0.5 23.3%에서 Ours+ 52.0%로 오름. 시험 상태는 agent가 설계한 오류 유형에서 새로 뽑은 것이라 임의의 실패에 대한 복구는 아님.
- 실제 양팔 AgileX Piper에서 Stack Blocks와 Stack Bowls를 과제당 25회 평가함. 실제 demonstration 100개에 시뮬레이션 복구 궤적 1,000개를 더하면 평균 성공률이 52%에서 70%로 오름.

**한계**

프로그램 하나를 만드는 데 과제당 약 1,000~3,000달러의 API 비용과 5~15시간이 듦. 복구 평가가 agent가 직접 설계한 오류 유형 안에서만 이루어졌고, 실패 기반 perturbation과 무작위 perturbation의 비교는 없음. 프로그램이 시뮬레이터의 물체 pose와 접촉 정보에 접근한다고 가정하며, 실로봇 실험은 과제 2개뿐임.

**누리랩 연구와의 연결**

- failure recovery 데이터를 사람이나 실시간 agent 대신 agent가 쓴 코드로 대량 생성하는 방식임. VLA의 failure detection·recovery 연구에서 실패 유형 분석을 데이터 생성으로 잇는 baseline으로 쓸 수 있음.
- 관측된 실패 몇 개를 매개변수화된 perturbation 집합으로 넓히는 설계는 counterfactual 상태 생성과 같은 구조라, world model 기반 counterfactual rollout과 비교 실험을 설계할 만함.

*대표 그림: 측정 결과가 아니라 복구 경험을 얻는 네 가지 방식을 비교한 개념도임. RL은 reward 설계와 탐색, human DAgger는 사람 개입, generalist agent는 반복 호출이 필요하고, Code as DAgger는 프로그램 하나가 perturbation을 넣어 여러 복구 궤적을 만든다고 그림.*

*영상: [RL, human DAgger, generalist agent, Code as DAgger의 복구 데이터 수집 방식을 비교한 저자 시연 영상임.](https://blog-media.assets.alphaxiv.org/videos/01a25510-3efb-7e46-b47b-a7a599b9a3aa/f15af3b6-629f-4a25-885a-6fcb5a10e6d6) (alphaXiv 요약에서 가져옴)*

---

### 5. THING: Driving Frozen Vision-Based Robot Policies by Active Touch (76점)

[arXiv](https://arxiv.org/abs/2612.09138) · [PDF](https://arxiv.org/pdf/2612.09138) · [alphaXiv](https://www.alphaxiv.org/abs/2612.09138) (요약 있음)

- **저자**: Shahram Najam Syed, Arthur Jakobsson, Chien Erh Lin, Prayuj Sachdev, Jeffrey Ichnowski
- **분야**: Manipulation · robotics relevance 9/10 · 1차 스크리닝 74점
- **학회**: RSS 2027 투고 · 근거: comments에 "13 pages, 4 figures, 6 tables, submitted at RSS 2027"
- **읽은 원문**: PDF 전문

> 카메라가 물체를 못 보는 장면에서, 촉각으로 추정한 물체 모양과 위치를 frozen policy의 visual token으로 바꿔 넣어 frozen policy를 고치지 않고 다시 쓸 수 있게 함. 시뮬레이션에서 frozen policy 21개가 full-vision 성공률의 평균 59%를 되찾음.

**무슨 문제인가**

카메라 영상으로 행동하는 pretrained policy는 서랍 앞판이나 탁한 물이 물체를 가리면, 물체가 손이 닿는 곳에 있어도 실패함. 저자는 이 상황을 vision-denied라고 부름. 기존 촉각 활용 방법은 카메라로 물체 위치를 잡거나, policy를 tactile data로 다시 학습하거나, 촉각으로 물체를 추정하는 데서 끝남. 그래서 이미 학습된 vision policy를 고치지 않고 촉각만으로 움직이게 하는 방법은 없었음.

**어떻게 푸나**

THING(촉각으로 추정한 물체를 frozen policy의 visual token으로 바꿔 넣는 방법)은 policy가 카메라 이미지가 아니라 vision encoder가 낸 token만 받는다는 점을 이용함. 먼저 gel 촉각 센서 3개를 단 gripper가 tap, stroke, pinch-slide 중 하나로 물체를 건드리고, tactile encoder가 촉각 이미지와 손끝 자세, wrench를 contact feature로 바꿈. tactile world model은 물체마다 latent shape와 평면 위치, yaw에 대한 belief를 두고 contact가 들어올 때마다 GRU로 갱신함. 다음 contact는 learned forward model이 예측한 불확실성 감소량에서 이동 비용을 뺀 값이 가장 큰 후보로 고름. 언어 지시가 있으면 target head가 지시 대상 물체를 고르고, 대상 물체 belief의 엔트로피가 기준값 아래로 내려가고 target head가 대상을 가려내거나, contact 50회를 다 쓰면 탐색을 멈춤. touch-to-token renderer는 추정 shape에 가장 가까운 training 물체의 encoder token을 저장소(token bank)에서 꺼내 추정 위치로 옮기고, 물체가 안 보이는 장면의 token 위에 합성함. 4층 transformer refiner가 여기에 residual을 더하고, 이 token map이 encoder 출력 대신 policy에 들어감. 학습에는 mesh, contact data, 렌더링 장면, category 이름만 쓰고 task demonstration과 policy 가중치 갱신은 쓰지 않음.

**결과**

- 5개 계열(VLA, world-action model, imitation, RL, latent world model과 planner)의 frozen policy 21개를 48개 과제에서 평가함. 카메라 이미지에서 물체를 지우면 과제 평균 성공률이 모두 0.2~2.8%로 내림. THING을 쓰면 각 policy가 full-vision 성공률의 47~70%, 평균 59%를 되찾음.
- LIBERO(시뮬레이션 조작 benchmark, suite 4개에 각 10과제)에서 LIBERO suite 4개 평균으로 VLA 5개의 THING 성공률은 51.0~66.3%임. OpenVLA-OFT는 LIBERO-Spatial에서 full-vision 97.6%, 가림 0.8%, THING 81.4%임. 같은 policy의 회복 비율은 Spatial 83%, Long 53%로 긴 과제에서 낮음.
- 가려진 물체를 꺼내는 장면 4개(커튼 뒤 공구함, 서랍 속 물체 더미, 선반 둘째 줄, 불투명한 물속 싱크)에서 장면당 10회씩 시도함. 모두에게 대략의 물체 위치를 주면 THING은 training 물체 35/40, 처음 보는 instance 25/40을 꺼냄. baseline 13개 중 가장 강한 FingerSLAM(visuo-tactile 피드백으로 처음 보는 물체의 위치와 모양을 추정하는 기존 방법)은 21/40, 8/40임.
- 위치를 주지 않고 5 cm 간격 tap으로 물체를 찾으면 34/40, 27/40임. 이때 장면별로 평균 60~126회 tap이 contact 예산과 별도로 더 듦.

**한계**

촉각 센서를 포함한 모든 실험이 시뮬레이션이고, benchmark의 가림은 렌더링에서 물체를 지운 것이라 실제 가림막이 만드는 이미지 변화와 다름. ablation이 없어 contact 선택, belief, refiner 중 무엇이 효과를 내는지 본문에서 확인 불가임. policy마다 token bank와 refiner를 새로 만들어야 하고, 물체 token은 탐색 뒤 고정되어 policy가 옮긴 물체를 반영하지 못하며, held-out은 training category의 새 instance뿐임.

**누리랩 연구와의 연결**

- policy를 fine-tuning하지 않고 encoder 출력 token만 바꿔 학습 때 없던 감각을 넣는 방법임. frozen VLA에 depth나 3D 재구성 같은 다른 정보를 넣는 실험의 비교 대상으로 쓸 수 있음.
- 정보 이득으로 다음 contact를 고르고 belief 엔트로피로 멈추는 구조는 active perception/NBV와 같음. 물체별 belief를 token으로 렌더링하는 부분은 object-centric 3D 표현을 policy 입력으로 바꾸는 문제와 이어짐.

*대표 그림: 시뮬레이션에서 Franka 로봇팔이 검은 커튼 앞으로 gripper를 뻗은 장면임. 커튼 뒤 물체는 카메라에 보이지 않으며, 측정 결과가 아니라 vision-denied 실험 장면을 보여 주는 그림임.*

---

### 6. AnyWM: One World Model Reads Any VLA's Trajectory to Anticipate Hidden Motion (76점)

[arXiv](https://arxiv.org/abs/2612.11135) · [PDF](https://arxiv.org/pdf/2612.11135) · [alphaXiv](https://www.alphaxiv.org/abs/2612.11135)

- **저자**: Chongkei Chang, Zhidong Deng
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 72점
- **학회**: ICRA·IROS·RA-L 계열 양식 (추정) · 근거: IEEE 2단 양식, 7쪽
- **읽은 원문**: PDF 전문

> 가려진 채 움직이는 물체를 VLA가 잡도록, VLA가 낸 action trajectory와 최근 영상을 받아 행동을 다시 만드는 world model 하나를 붙임. 같은 가중치로 VLA 6개를 모두 개선했고, 충분히 fine-tuning한 VLA의 평균 성공률을 52.9%에서 78.2%로 올림.

**무슨 문제인가**

터널을 지나가는 공처럼 계속 움직이면서 잠시 카메라에서 사라지는 물체는 VLA가 잡기 어려움. VLA는 현재 관측만 보므로 물체가 마지막으로 보인 자리를 겨냥하고, 물체가 다시 나왔을 때는 늦음. 기존 해법은 dynamics를 policy 안에 넣거나, 특정 VLA의 feature 공간에서 미래를 예측하거나, VLA마다 별도 보정 모델을 학습함. 그래서 새 VLA가 나올 때마다 작업을 다시 해야 함.

**어떻게 푸나**

AnyWM은 VLA를 고치지 않고, VLA가 내놓은 action trajectory, 여러 시점 카메라의 최근 영상, 로봇 state, instruction signature를 입력받아 새 trajectory를 출력함. 출력은 flow-matching diffusion transformer가 noise에서 생성하며, VLA trajectory는 조건으로만 들어가므로, 출력이 VLA trajectory에 작은 보정을 더한 형태로 제한되지 않음. 영상은 V-JEPA 2.1 encoder로 visual token을 만들어 장면이 어떻게 변하는지 담음. TID(Trajectory Intent Decomposer)는 trajectory를 action 차원별 짧은 motion segment token으로 자름. 이 token들은 시간·차원 방향 attention을 거친 뒤 router가 고른 motion expert(mixture-of-experts)로 처리됨. router가 VLA 정체가 아니라 segment 모양만 보므로, 처음 보는 VLA의 trajectory도 익숙한 segment의 새 조합으로 처리된다는 가정임. instruction signature는 language model 없이 단어·구를 hashing한 고정 길이 벡터이며, trajectory가 비슷한 과제를 구분하는 데 씀.

**결과**

- Peekaboo(Isaac Lab 시뮬레이션 과제 33개, 모든 목표물이 터널에 가려졌다 나온 뒤 잡아야 함)에서 과제당 50 episode로 평가함. 충분히 fine-tuning한 VLA 6개 평균 성공률이 52.9%에서 78.2%로, 짧게만 fine-tuning한 VLA는 11.8%에서 72.0%로 오름.
- 학습에 쓰지 않은 GR00T N1.7에 그대로 붙여도 69.8%에서 78.0%로 오름. X-VLA를 빼고 학습한 AnyWM도 X-VLA를 31.8%에서 77.2%로 올렸고, X-VLA를 포함해 학습하면 81.5%임.
- 짧게 fine-tuning한 Evo-1(단독 1.7%)에서 TID를 Mamba encoder로 바꾸면 39.6%, TID를 쓰면 74.1%임. π0에서 VLA trajectory를 random noise로 바꾸면 78.3%에서 71.1%로 내려가 trajectory를 실제로 읽고 있음을 보임.
- 실로봇(Robotera M7, 양손 dexterous hand)에서 컨베이어 위 소포를 터널 뒤에서 잡아 옮기는 과제를 소포 종류 3개, 종류당 약 30회로 평가함. SmolVLA 단독 평균 23.3%가 AnyWM을 붙이면 76.7%로 오름.

**한계**

시뮬레이션 평가는 저자가 만든 Peekaboo 하나뿐이고, 비교 대상도 VLA 단독뿐이며 AHEAD·DynaWM 같은 기존 보정 방법과의 직접 비교는 없음. 실로봇은 컨베이어 소포를 잡아 옮기는 과제 하나에 VLA 하나(SmolVLA)만 썼고, 이때 AnyWM도 그 로봇의 demonstration 약 6시간으로 fine-tuning함. 같은 로봇·action 공간을 공유하는 VLA끼리만 zero-shot이 성립한다는 가정에 기대며, 코드·데이터는 공개 예정이라고만 밝힘.

**누리랩 연구와의 연결**

- VLA를 고정하고 출력 trajectory만 받아 test-time에 행동을 다시 만드는 구조임. VLA 실패 보정이나 test-time optimization 모듈을 여러 VLA에 공통으로 붙이는 연구의 비교 대상이 됨.
- Peekaboo에는 터널에 들어간 여러 물체의 위치를 기억해 목표를 가려내는 Memory 과제와 목표의 속도·옆 흔들림을 바꾸는 Speed 과제가 있음. world model 기반 occlusion 추론과 robot memory 연구의 benchmark로 쓸 수 있음.

*대표 그림: Isaac Lab에서 만든 Peekaboo 과제 장면으로, Franka 팔 앞에 파란 터널 두 개가 놓이고 왼쪽에 빨간 공이 있음. 측정 결과가 아니라 과제 설정을 보여 주는 그림임.*

---

### 7. System 0.5: Learning to Restore Nominal VLA Execution Under Unknown Low-Level Changes (74점)

[arXiv](https://arxiv.org/abs/2612.08624) · [PDF](https://arxiv.org/pdf/2612.08624) · [alphaXiv](https://www.alphaxiv.org/abs/2612.08624) · [프로젝트 페이지](https://devsangho.github.io/System0.5-public/)

- **저자**: Sangho Yun, Minsoo Kim, Hwanjo Yu
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 76점
- **학회**: ICRA·IROS·RA-L 계열 양식 (추정) · 근거: IEEE 2단 양식, 6쪽
- **읽은 원문**: PDF 전문

> VLA는 그대로 두고 controller와 로봇 몸체가 바뀌어도 chunk마다 원래 시연 환경에서의 움직임을 따라가도록 명령을 고치는 중간 layer를 학습함. 학습에 없던 형태의 변화 8종에서 π0.5의 LIBERO-Spatial 성공률을 76.9%에서 84.7%로 올림.

**무슨 문제인가**

VLA가 내는 action chunk는 controller와 로봇 몸체(저자들은 이를 합쳐 System 0이라 부름)를 거쳐 움직임이 됨. 배치 후에는 관절 마찰, 마모, payload, controller gain, 명령 지연이 시연을 녹화할 때와 달라지고, policy는 이 변화를 관측하지 못함. 저자들 실험에서 이런 변화만으로 π0.5의 LIBERO 성공률이 97.6%에서 51.8%로 내림(RoboStress: 물리 변화 시나리오 7개를 거는 기존 benchmark). 기존 방법은 VLA마다 policy를 다시 학습하거나, 다음 한 tick만 맞추거나, 변화마다 따로 system identification 단계를 거쳐야 했음.

**어떻게 푸나**

System 0.5는 고정된 VLA와 System 0 사이에 들어가 매 tick의 end-effector 명령에 보정값을 더하는 layer임. 기준은 nominal execution으로, 같은 chunk를 같은 시작 상태에서 시연 당시의 System 0이 실행했을 때의 움직임임. 이 기준은 chunk마다 실제 상태에서 다시 시작하고, 기준과 실제 움직임의 차이를 tracking error라 부름. encoder는 최근 48 tick(2.4초)의 명령과 측정 움직임, 그리고 recursive least-squares(RLS) 통계를 받아 64차원 벡터로 System 0의 동역학을 추정함. action head는 이 벡터와 현재 chunk를 받아 세 가지를 출력함: 지연을 보정하는 1~4 tick 앞 계획 action들의 가중합, gain을 보정하는 행렬, 나머지를 맡는 residual. 학습은 LIBERO 시뮬레이터에서 무작위 변화를 건 rollout과 nominal 복제 시뮬레이터의 차이로 tracking error를 구함. 명령에 대한 미분은 학습된 forward model의 sensitivity로 얻으므로 RL도 task reward도 쓰지 않음.

**결과**

- LIBERO-Spatial(시뮬레이션 조작 과제 10개) 40개 장면에서 학습에 없던 형태의 변화 8종을 걺. π0.5 성공률이 pass-through(보정 없음) 76.9%에서 84.7%로 오름. APEX(명령을 실행 중 온라인으로 보정하는 기존 방법), Residual SAC(residual 보정을 SAC로 학습하는 방법), 규칙 기반 layer 2종보다 높음. 또, 84.7%는 학습 seed 10개 중 가장 낮은 값임.
- 같은 layer를 nominal execution 대신 명령 자체를 기준으로 학습하면 성공률이 25.6%로 내림. 한 tick 응답만 기준으로 삼으면 66.9%로 pass-through보다 낮음.
- π0.5 rollout으로만 학습한 layer를 재학습 없이 다른 policy 밑에 둠. 같은 변화 8종에서 OpenVLA-OFT는 59.7%에서 75.6%로, GR00T N1.7은 59.4%에서 80.0%로 오름(학습 seed 1개).
- 실제 UR5e pick-and-place 30회에서 자유 운동 구간 tracking error가 9.0 mm에서 1.2 mm로 내림. 성공 횟수는 System 0.5 21회, pass-through 16회로 차이가 유의하지 않음(p=0.063). 실패한 시도를 120초로 계산한 과제 시간 중앙값은 114초에서 54초로 줄어듦.

**한계**

실로봇 실험은 nominal execution이 명령과 같고 변화가 학습 분포 안에 있어서, 기준 선택과 미지 변화 대응을 검증하지 못함. 명령 변화율 제한 같은 변화에서는 오히려 error가 오르고, tracking error와 성공률의 관계는 상관으로만 보임. RoboStress와 J-PARC(관절 고장 로봇을 정상 로봇의 실행에 맞추는 residual 보정 방법)의 관절 고장 조건에서 한 비교는 공개 수치를 참고로 놓은 것이며 기존 방법을 다시 돌리지 않았음.

**누리랩 연구와의 연결**

- VLA를 고치지 않고 실행 단계에서 저수준 변화를 보정하는 test-time adaptation 사례임. failure recovery 연구에서 policy 수준 실패와 실행 수준 실패를 구분하는 비교 대상으로 쓸 수 있음.
- 동역학을 history로 추정하고 forward model sensitivity로 반사실적 error를 계산하는 학습법은 world model 기반 counterfactual reasoning을 저수준 제어에 쓴 예임.

*대표 그림: 같은 chunk가 시연 당시 System 0에서는 nominal execution을, 바뀐 System 0에서는 다른 움직임을 내고 그 차이가 tracking error임을 그린 개념도임. 오른쪽 막대는 LIBERO 에피소드 하나에서 원인별 평균 tracking error로, 관절 마모 9.1 mm, gain 2배 8.9 mm, 지연 4.7 mm, payload 3.4 mm임.*

---

### 8. What-If Weights: Adapting a Frozen World Model to Physical Faults with a Few Dials (74점)

[arXiv](https://arxiv.org/abs/2612.08607) · [PDF](https://arxiv.org/pdf/2612.08607) · [alphaXiv](https://www.alphaxiv.org/abs/2612.08607)

- **저자**: Mohammed Ishaq Ansari, Naveed Akhtar
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> 고장마다 시뮬레이터로 미리 만든 가중치 변화량(what-if package)을 고정된 world model에 package별 계수(다이얼) 몇 개로 섞어 넣고, 로봇에서는 이 계수만 추정함. 지속 고장 5개 설정에서 planning 성공률이 0.0~2.8%에서 57.7~78.7%로 오름.

**무슨 문제인가**

학습이 끝난 world model은 학습 데이터의 물리에 고정되지만, 배치된 로봇의 물리는 모터 응답 변화 같은 고장으로 언제든 바뀔 수 있음. 고장이 지속되면 예측이 매 스텝 같은 방향으로 틀리고, planner는 시도마다 같은 실수를 반복함. 로봇에서 gradient로 다시 학습하는 test-time adaptation은 적은 transition으로 많은 parameter를 추정해야 해서 회복이 느림. 물리 parameter로 조건화한 모델은 빠르지만 학습 단계에서 그 구조를 넣어야 하므로 이미 학습된 모델에는 쓸 수 없음.

**어떻게 푸나**

What-If Weights는 배치 전에 예상 고장마다 package를 하나씩 만듦. 기록된 학습 에피소드의 명령을 고장을 켠 거친 시뮬레이터에서 다시 재생하고, predictor 복사본을 3,000 step fine-tuning한 뒤 원래 가중치와의 차이를 저장함. 로봇에서는 가중치를 '고정 가중치 + 다이얼 × package의 합'으로 두고, 다이얼(package마다 숫자 하나)만 바꿈. 매 transition 뒤에 예측 결과와 관측 결과의 차이로 다이얼을 MAP(maximum a posteriori) 추정하며, prior는 원래 모델(다이얼 0) 쪽에 둠. 이 차이는 전체 feature가 아니라 planner가 점수를 매기는 readout 좌표(예: 손목 각도 2개)에서만 잼. 선택 기능으로, 고장이 바뀌면 memory를 비우는 change test와 library에 없는 고장을 알리는 out-of-library flag를 둠. 저자는 package들이 가중치로는 서로 무관해 보여도 readout 좌표에서는 2~3개 방향에 몰린다는 측정과 bound로 다이얼 몇 개면 충분한 이유를 설명함.

**결과**

- 첫 benchmark는 Counterfactual World Models(로봇 손, Ball-in-Cup, 팔 시뮬레이션에서 학습된 predictor로 planning)임. 지속 고장 5개 설정에서 run 전체 성공률이 base model 0.0~2.8%에서 57.7~78.7%로 오름. 다이얼은 3개이고 package는 테스트보다 작은 고장 크기로 만듦.
- 가장 강한 baseline인 online fine-tuning(rank-8 adapter를 transition마다 AdamW 5 step 학습)보다 설정 5개에 3개씩 학습한 모델 15개 모두에서 높았고 최소 차이는 2.0퍼센트포인트임. 5~9번째 시도 성공률은 60.0~80.0% 대 3.3~56.7%임.
- 고장 부호가 50번째 시도에서 뒤집히면 이후 성공률이 70.3%로 online fine-tuning의 6.0%보다 높음. package가 없는 고장 종류는 2.7%로 회복하지 못하지만 flag가 시도의 100%에서 켜짐.
- 다른 연구진이 공개한 maze world model(두 모터가 공을 미는 과제)에 사후 적용함. 다섯 고장 평균 성공률이 77.1%로, 재실행한 test-time adaptation baseline인 AdaJEPA·Sandwich-Residuals 중 최고값 61.0%보다 높음. 고장별 차이는 7.6~22.4퍼센트포인트임.

**한계**

모든 실험이 시뮬레이션이고, 첫 benchmark의 '로봇'도 benchmark 자체 시뮬레이터이며 실로봇 실험은 없음. 미리 예상하고 시뮬레이션할 수 있는 고장 종류에만 쓸 수 있고, 손의 복합 고장에서 단일 고장 package는 47.5%로 전용 package의 77.3%에 못 미침. 본문에 코드 공개 주소는 없음.

**누리랩 연구와의 연결**

- world model 기반 planning의 failure detection과 recovery를 한 틀에서 다룸. 다이얼 추정 잔차를 고장 진단 신호로 쓰는 out-of-library flag는 누리랩 failure diagnosis 연구에 바로 비교 대상이 됨.
- 가중치 공간에서 counterfactual 'what-if' 모델을 미리 만들어 test-time에 몇 개 숫자만 추정하는 방식이라, test-time optimization을 VLA나 manipulation world model에 붙일 때 참고할 만함.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 위쪽은 고정된 encoder, world model, readout, planner가 로봇을 움직이는 loop와 고장(빨간색)을 보여 줌. 아래쪽은 고장을 켠 시뮬레이터에서 fine-tuning한 가중치에서 고정 가중치를 빼 package A, B, C를 만드는 과정이고, 가운데 dial fit이 매 스텝 다이얼을 갱신함.*

---

### 9. SteeringRSI: Self-Improving Steering for Persistent Deployment of Generalist Robot Policies (72점)

[arXiv](https://arxiv.org/abs/2612.08756) · [PDF](https://arxiv.org/pdf/2612.08756) · [alphaXiv](https://www.alphaxiv.org/abs/2612.08756) · [프로젝트 페이지](https://rip4kobe.github.io/SteeringRSI/)

- **저자**: Zhuo Li, Zheng Sun, Dijia Zhan, Zhihao Li, Yiming Chen, Dianxi Li, Zhipeng Dong, Fei Chen
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 72점
- **학회**: ICRA·IROS·RA-L 계열 양식 (추정) · 근거: IEEE 2단 양식, 6쪽
- **읽은 원문**: PDF 전문

> 고정된 VLA를 추론 시점에 steering하면서, 실행 실패에서 고친 steering 규칙을 skill로 모아 다음 과제에 재사용하는 시스템을 제안함. 실로봇 4개 과제·로봇 조합의 zero-shot 성공이 빈 library의 14/40에서 시뮬레이션 skill 사용 시 26/40으로 오름.

**무슨 문제인가**

Inference-time steering은 pretrained generalist policy를 fine-tuning 없이 배포 과제에 맞추는 방법으로, 실행 전에 후보 action을 평가하거나 고침. 기존 방법(V-GPS, VLS, VLA-Pilot 등)은 배포마다 따로 적응하므로, 비슷한 조건의 과제가 다시 와도 적응 비용을 처음부터 다시 치름. 같은 로봇이 과제를 연달아 수행하는 장기 사용에서는 앞 배포의 경험이 다음 적응을 줄여야 함. 또 policy가 처음 뽑은 후보에 실행 가능한 action이 아예 없으면, 후보를 고르기만 하는 방법은 성공할 수 없음.

**어떻게 푸나**

SteeringRSI(RSI: recursive self-improvement)는 policy 가중치를 고정하고 세 층에서 steering을 바꿈. 첫째 action evolution에서는 Evolutionary Steering(ES)이 policy에서 후보 action chunk를 여러 개 뽑고, 점수가 높은 후보를 부모로 골라 noise를 다시 넣고 denoise해 자손을 만듦. 이를 K세대 반복한 뒤 최고점 chunk의 앞부분만 실행하고 다시 계획함. 둘째 steering evolution에서는 rollout 실패를 보고 steering strategy를 고침. strategy는 과제를 여러 stage로 나누고, stage마다 native policy 또는 ES 사용 여부, keypoint, 후보 점수 reward, 완료 조건, 시간 제한을 정함. 실패는 과제·stage·action 단위로 추적하고, reward나 전환 규칙을 국소적으로 수정한 뒤 같은 seed와 새 시작 상태 양쪽에서 나아질 때만 채택함. 셋째 skill evolution에서는 검증된 수정을 물체 이름 대신 역할로 추상화한 skill(실패 유형, 적용 stage와 물리 조건, 변경 내용, 적용 template)로 만들어 공유 library에 넣고, 새 과제에서 조건이 맞는 skill을 찾아 적용함.

**결과**

- 시뮬레이션 평균 성공률(LIBERO-Pro: 물체·배치를 바꿔 암기 여부를 보는 LIBERO 변형, RoboDojo: generalist 조작 policy를 시뮬레이션과 실로봇에서 평가하는 benchmark)에서 세 policy 모두 최고임. RDT-1B 35.8%(최강 baseline 6.0%), π0.5 26.6%(17.8%), VPP2 60.0%(30.0%)임. 다만 π0.5의 Spatial-Swap·LIBERO-10-Swap과 VPP2의 Insert Tubes에서는 Base나 baseline보다 낮음.
- 같은 Object-Swap 과제에서 strategy 수정 전후를 조건당 100 rollout으로 비교함. RDT-1B 성공률이 11%에서 50%로, π0.5가 15%에서 42%로 오름. 고친 실패 유형은 RDT-1B는 운반 중 떨어뜨림, π0.5는 놓지 못하고 시간 초과로 서로 달랐음.
- 다른 과제에서 쌓은 skill만 물려받고 target 과제 strategy는 고치기 전에, held-out 과제 2개(T8·T9)에서 RDT-1B가 24회 중 10회(41.7%) 성공함. 빈 library와의 비교 수치는 본문에서 확인 불가임.
- 실로봇(X-Trainer 양팔, Unitree humanoid)에서 π0.5로 과일 담기와 컵 포개기를 조건당 10회 시험함. 빈 library 대비 시뮬레이션 skill 사용 시 X-Trainer는 과일 담기 5/10에서 9/10, 컵 포개기 4/10에서 7/10으로 오름. Unitree는 과일 담기 3/10에서 6/10, 컵 포개기 2/10에서 4/10으로 오름.

**한계**

실로봇 결과는 과제 2개, 조건당 10회라 통계적 근거가 약하고, 시뮬레이션 표에도 신뢰구간이 없음. 진단·수정 agent의 모델, rollout 예산, 수정에 든 계산 비용이 본문에 없어 적응 비용이 실제로 얼마나 줄었는지는 정량적으로 보이지 않음. 코드 공개 여부는 본문에서 확인 불가이고, steering reward가 keypoint 같은 과제별 설계에 기대는 정도도 불분명함.

**누리랩 연구와의 연결**

- failure diagnosis를 과제·stage·action 단위로 나눠 steering 규칙 수정으로 잇는 구조는 VLA failure detection/recovery와 test-time optimization 연구에서 바로 비교 대상이 됨.
- 검증된 수정을 역할 기반 skill로 쌓아 다음 과제에 꺼내 쓰는 방식은 가중치를 바꾸지 않는 robot memory 설계 사례로 참고할 만함.

*대표 그림: 측정 결과가 아니라 개념을 그린 그림임. 위쪽은 기존 방식이 과제 A(모카포트)와 B(머그컵)마다 steering을 처음부터 다시 하며 지식을 버리는 모습이고, 아래쪽은 과제 A에서 얻은 규칙(옆에서 잡기)을 skill library에 넣어 과제 B에서 적은 적응 비용으로 재사용하는 모습임.*

---

### 10. Zero-Shot Control from Latent World Models via Compiled Transition Memory (70점)

[arXiv](https://arxiv.org/abs/2612.09657) · [PDF](https://arxiv.org/pdf/2612.09657) · [alphaXiv](https://www.alphaxiv.org/abs/2612.09657) (요약 있음) · [코드](https://github.com/fndrkanlayte/jepa_cts)

- **저자**: Yong Zhao, Wen Sun, Jianhua He, Yueyue Dai, Qubeijian Wang
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 72점
- **학회**: AAAI 채택 · 근거: comments에 "Accepted at AAAI-27 Main track. Includes technical appendix"
- **읽은 원문**: PDF 전문

> 고정된 JEPA world model로 제어할 때 predictor를 여러 step 굴리는 planning 대신, 기록된 전이로 그래프를 한 번 만들고 과제마다 value iteration 한 번으로 풂. 잠재 공간에서 가깝지만 실제로는 먼 미끼 목표를 둔 과제에서 성공률을 2.5%에서 45.7%로 올림.

**무슨 문제인가**

JEPA(Joint-Embedding Predictive Architecture: 관측을 encoder로 잠재 벡터로 바꾸고 다음 잠재 벡터를 예측하는 구조) 계열 latent world model은 reward 없는 데이터로 학습함. 제어할 때는 과제마다 predictor를 여러 step 굴려 행동열을 최적화함(CEM 등). 이 방식은 굴리는 깊이가 깊어질수록 예측 오차가 쌓여 쓸 수 있는 planning horizon이 짧음. 과제마다 탐색을 처음부터 다시 해야 하고, 데이터가 목표까지 가는 경로를 담고 있는지 실행 전에 알 수 없음. 잠재 거리만 믿고 그래프를 잇는 기존 graph 기반 방법은 벽 양쪽처럼 가깝지만 이어지지 않은 상태를 잘못 연결할 수 있음.

**어떻게 푸나**

JEPA-CTS(Compile-Then-Solve)는 고정된 encoder로 데이터의 모든 frame을 잠재 벡터로 바꾸고, 거리 ε 안에 있는 frame들을 하나의 추상 상태로 묶음. ε는 서로 다른 궤적 사이 최근접 거리의 분위수로 정하고, 시작-목표 쌍의 90% 이상이 도달 가능하면서 벽을 넘는 병합이 0개인 가장 작은 값을 오프라인에서 고름. 상태 사이의 edge는 데이터에 실제로 기록된 전이와 그때의 행동 묶음(action block)만 넣고, 가깝다는 이유로 만든 edge는 넣지 않음. 새 과제는 목표 이미지, 라벨된 샘플, 프로그램 함수 중 하나를 노드 reward로 바꾼 뒤 이 그래프에서 value iteration을 한 번 돌려 policy를 얻음. 실행 때는 현재 관측에 가장 가까운 추상 상태를 찾고, 그 상태에서 policy가 고른 edge들의 기록된 행동을 그대로 재생한 뒤 다시 찾음. predictor는 오프라인에서 각 edge를 한 step씩 검증하는 데와 일부 도메인의 한 step lookahead에만 쓰고, 여러 step 굴리지 않음.

**결과**

- 공식 in-trajectory 평가(목표가 같은 궤적 안에 있음)에서 고정 backbone 4개(LeWM, DINO-WM, I-JEPA, V-JEPA 2)와 도메인 4개를 씀. 도메인은 TwoRoom(방 두 개 이동), Reacher(팔 뻗기), OGBench Cube(큐브 조작), PushT(블록 밀기)임. in-trajectory 평가의 16개 조합 모두에서 같은 모델의 CEM보다 성공률이 높음. LeWM의 TwoRoom은 85.3%에서 99.3%, I-JEPA의 Reacher는 10.7%에서 100.0%로 오름.
- Wall 환경의 미끼 실험: 잠재 공간에서 더 가까운 미끼 목표가 그래프상 23.5 hop 거리에 있고 실행 예산은 6 hop임. DINO-WM 표현에서 성공률은 CEM 2.5%, JEPA-CTS 45.7%이고, 미끼에 끌려간 비율은 62.3%에서 16.7%로 내림.
- 서로 다른 궤적을 이어 붙여야 하는 과제에서 공식 실행 예산의 2배를 줌. TwoRoom 성공률은 JEPA-CTS 71.2%이고, CEM은 horizon 5에서 62.7%, horizon 25에서 26.7%로 내림. 같은 조건에서 데이터 지원이 적은 Cube와 PushT에서는 JEPA-CTS가 CEM보다 낮음(Cube 9.2% 대 16.7%, PushT 1.5% 대 13.3%). 공식 예산(1배)에서는 TwoRoom에서도 CEM이 5.0퍼센트포인트 앞섬.
- 목표 이미지 하나로 표현할 수 없는 과제를 Wall 환경에서 시험함. 두 목표 중 어느 쪽에 가도 되는 multi-goal 과제의 성공률이 CEM 21.3%에서 JEPA-CTS 76.0%로 오름. 위험 구역을 피하며 목표에 가는 reach-avoid 과제에서는 위험 구역 침범 비율이 CEM 1.3%보다 높은 11.3%임.

**한계**

모든 실험이 시뮬레이션 pixel-control 도메인이고 실로봇 결과는 없음. 환경 dynamics가 결정적이라고 가정하고, 그래프가 벽을 넘지 않는지 보는 검사와 ε 선택은 benchmark가 주는 위치 라벨에 기댐. ε는 평가와 같은 과제 분포에서 고르며, 데이터에 없는 경로는 원리상 만들 수 없어 지원이 적은 과제에서는 성능이 낮음.

**누리랩 연구와의 연결**

- world model을 rollout 엔진이 아니라 기록된 전이를 묶는 상태 식별기로 쓰고, 실행 전에 도달 가능성을 오프라인으로 판정함. robot memory와 test-time planning, 실행 전 failure 예측 연구에서 비교 대상으로 쓸 수 있음.
- 잠재 거리와 실제 도달 가능성이 다르다는 미끼 실험은, latent 거리 기반 goal reward나 VLA의 world model planning을 설계할 때 확인해야 할 실패 유형을 보여 줌.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 위쪽은 predictor를 H번 되먹여 굴리며 오차가 쌓이는 기존 rollout planning이고, 아래쪽은 현재 관측과 목표를 병합 상태 그래프의 가장 가까운 노드에 붙인 뒤 기록된 edge 위에서 value iteration 한 번으로 경로를 고르는 방식임.*

---

### 11. Reading the Flow: Likelihood-Guided Action Sampling for Vision-Language-Action Models (68점)

[arXiv](https://arxiv.org/abs/2612.08129) · [PDF](https://arxiv.org/pdf/2612.08129) · [alphaXiv](https://www.alphaxiv.org/abs/2612.08129)

- **저자**: Lingfeng Li, Zhongjian Qiao, Yang Zhang, Linghua Zhang, Yaoyu Chang, Shenglang Zhang, Yuexin Shen, Chenjia Bai 외 1명
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> π0·π0.5 같은 flow 기반 VLA가 action 후보 여러 개를 만들 때, 고정된 action expert의 velocity 예측 오차만으로 후보의 likelihood를 계산해 가장 좋은 후보를 고름. 별도 verifier 학습 없이 SimplerEnv 성공률을 45.14%에서 56.94%로 올림.

**무슨 문제인가**

MoT(Mixture-of-Transformers)는 VLM backbone과 action expert가 attention은 공유하고 가중치는 따로 두는 구조임. 이런 VLA는 큰 VLM backbone의 observation cache를 재사용해 작은 flow action expert로 action chunk 후보를 싸게 여러 개 만들 수 있음. 그러나 후보가 많아도 좋은 후보를 골라내는 selector가 없으면 성공률이 오르지 않음. 기존 selector는 과제별 value function이나 verifier를 따로 학습하거나, negative action을 추가로 생성하고 SAM2·DINO 같은 외부 perception model을 돌려야 함. flow 기반 expert는 velocity만 출력하므로 autoregressive VLA처럼 action 확률을 바로 읽을 수도 없음.

**어떻게 푸나**

먼저 고정된 VLA가 같은 observation cache로 초기 noise N개에서 action chunk 후보 N개를 만듦. 각 후보에 Gaussian noise probe를 섞어 noisy action을 만들고, action expert가 예측한 velocity와 목표 velocity의 제곱 오차를 잼. 이 오차에 시간 가중치 t/(1-t)를 곱하고 noise energy 보정을 더한 값을 likelihood score로 씀. 저자는 flow matching이 이상적으로 학습된 경우 이 score가 상수 차이를 빼면 action log likelihood와 같음을 증명함. 두 번째 기준인 likelihood-ratio score는 action token이 visual key에 attention하지 못하게 막은 조건에서 같은 오차를 한 번 더 재고 두 값의 차이를 씀. 이 차이는 시각 정보를 직접 볼 때 후보가 얼마나 더 지지되는지를 나타내며, negative action을 따로 생성하지 않음. 가장 높은 score의 후보를 실행하고, 같은 선택 절차를 DSRL(고정된 VLA의 입력 noise를 고르는 RL)의 warmup 데이터 수집에도 씀.

**결과**

- SimplerEnv-WidowX(시뮬레이션 WidowX 조작 과제 4개)에서 π0의 평균 성공률이 후보 1개 실행 45.14%에서 likelihood-ratio score(후보 16개) 56.94%로 오름. 같은 후보 수에서 TACO(과제별 네트워크를 학습하는 selector)는 53.47%, SDN(SAM2로 마스킹한 관측을 다시 처리하는 selector)은 48.96%임.
- RoboTwin 2.0(양팔 조작 과제 10개)에서 π0.5 성공률이 48.5%에서 53.9%로 오름. 같은 조건의 SDN은 51.5%, TACO는 49.9%임. LIBERO-Long(여러 단계로 이어지는 시뮬레이션 조작 과제 10개)에서는 π0는 likelihood score로 87.07%에서 89.93%로, π0.5는 likelihood-ratio score로 94.53%에서 96.60%로 가장 높음. 어느 기준이 나은지가 설정마다 다름.
- RTX 4090에서 π0.5, 후보 8개, probe 4개 기준 지연 시간은 likelihood score 192.8 ms, likelihood-ratio score 236.7 ms임. SDN은 562.0 ms, TACO는 150.9 ms임.
- LIBERO cream-cheese-to-tray 과제 하나에서 likelihood 기반 warmup을 쓴 DSRL은 성공률 80%에 30k update로 도달함. 기존 warmup은 60k update가 걸렸고, warmup 포함 학습 시간은 likelihood 기반 23.22분, 기존 warmup 39.40분임.

**한계**

모든 실험이 시뮬레이션이며 실로봇 결과는 없고, 본문에서 코드 공개 주소는 확인 불가함. LIBERO-Long에서의 향상은 2~3퍼센트포인트이고 일부 설정은 TACO와 표준편차 범위 안에서 겹침. visual key 차단이 이상적인 negative 분포를 만든다는 보장은 없다고 저자도 인정하며, 후보 수 16개를 넘기면 향상이 일정하지 않음.

**누리랩 연구와의 연결**

- 추가 학습 없이 고정된 VLA 내부 신호로 후보를 고르는 test-time optimization 사례임. 같은 likelihood score를 실행 전 action의 이상 여부를 판단하는 failure detection 신호로 쓸 수 있는지 시험해 볼 만함.
- visual attention을 막고 비교하는 likelihood-ratio는 특정 영역이나 물체만 가리는 counterfactual 조건으로 넓힐 수 있음. object-centric grounding 진단 도구로 이어질 수 있음.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 왼쪽은 VLM backbone과 flow action expert가 K/V cache를 공유해 후보 N개를 만드는 과정임. 가운데는 시각 접근을 열고 막은 두 조건의 velocity로 두 score를 계산하는 과정이고, 오른쪽은 test-time scaling과 DSRL warmup 두 활용처임.*

---

### 12. Decoupling Spatial Memory in Navigation World Models (68점)

[arXiv](https://arxiv.org/abs/2612.09794) · [PDF](https://arxiv.org/pdf/2612.09794) · [alphaXiv](https://www.alphaxiv.org/abs/2612.09794) · [코드](https://github.com/robotnav-bot/DS-NWM)

- **저자**: Wangtian Shen, Mingkun Zhang, Zihao Pei, Haijian Qin, Ziyang Meng, Wei Min
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 72점
- **학회**: AAAI 2027 채택 · 근거: comments에 "Accepted at AAAI 2027"
- **읽은 원문**: PDF 전문

> navigation world model이 처음 보는 장면에서 예측을 잘 못하는 원인을, 학습 장면의 위치별 모습을 외워 꺼내 쓰는 지름길로 보고 이를 adversarial pose probe로 억제함. Habitat의 처음 보는 장면 10개에서 CEM planner와 묶은 image-goal navigation 성공률이 43%에서 55%로 오름.

**무슨 문제인가**

navigation world model은 현재 관측과 action으로 다음 관측을 예측하며, 학습한 장면에서는 잘 맞지만 처음 보는 장면에서는 성능이 크게 낮아짐. 저자는 원인을 spatial memory shortcut으로 봄. 모델이 action에 따른 시야 변화 규칙을 배우는 대신, 현재 이미지로 자기 위치를 추정하고 action만큼 위치를 옮긴 뒤 그 위치에서 외워 둔 장면을 꺼내 쓴다는 가설임. 이 방식은 학습 오차는 줄이지만 새 장면으로 옮겨 가지 않으므로, world model을 planning에 쓰려면 이 지름길을 막아야 함.

**어떻게 푸나**

먼저 다음 관측 예측 확률을 현재 위치 추정, 위치 이동, 위치별 관측 꺼내기의 세 항으로 분해해 이 지름길이 가능한 구조임을 보임. 이어 상대 action만 보고 학습한 NWM(Navigation World Model, 190M 크기 flow-matching transformer)의 중간 feature를 고정하고 2층 MLP probe로 절대 위치를 회귀함. 장면 정보를 따로 배우지 않는 대조군으로 별도 학습된 VAE의 feature에 같은 probe를 붙임. NWM feature의 probe가 VAE보다 loss가 더 빨리, 더 낮게 내려가서 위치 정보가 NWM feature에 남아 있음을 확인함. DS-NWM(Decoupling Spatial Memory in NWM)은 4번째 block feature에 gradient reversal layer(GRL)를 두고 그 뒤에 pose probe를 붙임. probe는 미래 절대 위치와 장면 번호를 맞히도록 학습되고, backbone은 반대 방향 gradient를 받아 이 정보를 덜 드러내도록 학습됨. 학습한 장면용 확장인 DS-NWM-Mem은 장면마다 약 8M parameter의 memory block을 따로 두고 stop-gradient로 공유 backbone과 분리함.

**결과**

- Matterport3D(MP3D) 실내 스캔 장면을 쓰는 Habitat 시뮬레이션에서 학습 장면 20개, 처음 보는 장면 10개로 나눔. 처음 보는 장면에서 4초 뒤 frame을 중간 frame 없이 한 번에 예측(직접 예측)할 때 FID가 NWM 48.34에서 DS-NWM 43.99로 내림. DINO, DreamSim, LPIPS도 1초, 2초, 4초 모든 horizon에서 DS-NWM이 낮음.
- dropout 0.1과 weight decay 0.01을 준 NWM은 같은 조건에서 일관된 개선이 없었음(4초 FID 49.05). 성능 향상이 일반 regularization만으로 나오지는 않음을 보임.
- CEM planner(행동열 후보를 표본 추출해 반복 개선하는 planner)와 묶은 image-goal navigation을 처음 보는 장면 10개, 장면당 10 episode로 평가함. 성공률이 NWM 43%에서 DS-NWM 55%로 12퍼센트포인트 오름.
- 학습한 장면 예측에서 4초 FID가 NWM 40.28, 같은 memory block만 붙인 NWM-Mem 37.59, DS-NWM-Mem 36.34임. stop-gradient를 빼면 41.58로 NWM보다 나빠짐.

**한계**

모든 실험이 Habitat 시뮬레이션의 장면 30개 규모이고 실로봇 결과는 없음. navigation 성공률은 모델당 100 episode 한 번의 결과이며 분산은 본문에서 확인 불가함. autoregressive rollout에서 LPIPS는 4번째 step 이후 두 모델이 거의 같고, probe가 위치를 덜 맞힌다는 것만으로 모델이 실제로 위치 기반 꺼내기를 했는지는 저자도 열린 문제로 둠.

**누리랩 연구와의 연결**

- world model 내부에 생기는 암묵적 장면 memory를 probe로 재고, 공유 backbone과 장면별 memory block으로 나누는 설계는 robot memory 연구에서 일반화용 지식과 장면 기억을 분리하는 기준 실험으로 쓸 수 있음.
- manipulation world model도 학습 장면의 물체 배치를 외워 쓸 수 있으므로, 같은 pose/scene probe를 붙여 지름길 여부를 점검하는 진단 도구로 옮겨 볼 만함.

*대표 그림: 측정 결과가 아니라 개념을 그린 그림임. 여러 학습 장면의 관측과 action으로 학습한 navigation world model이 앞으로 가면 물체가 커지는 식의 옮겨 쓸 수 있는 예측 지식과, 평면도 위 위치와 관측을 짝지어 외우는 장면별 공간 기억을 함께 배울 수 있음을 대비해 보여 줌.*

---

### 13. ContactForge: Amortizing Dexterous Skill Learning via a Shared Contact-Centric World Model (66점)

[arXiv](https://arxiv.org/abs/2612.11705) · [PDF](https://arxiv.org/pdf/2612.11705) · [alphaXiv](https://www.alphaxiv.org/abs/2612.11705) (요약 있음) · [프로젝트 페이지](https://contactforge.github.io)

- **저자**: Lifang Liang, Leiyao Cui, Lecheng Ruan, Zihang Zhao
- **분야**: Manipulation · robotics relevance 9/10 · 1차 스크리닝 72점
- **학회**: ICRA·IROS·RA-L 계열 양식 (추정) · 근거: IEEE 2단 양식, 6쪽
- **읽은 원문**: PDF 전문

> 사람 시연 여러 개를 dexterous hand로 따라 하는 policy들이 손과 물체의 접촉 거리를 함께 예측하는 world model 하나를 공유하게 해서 학습 비용을 줄임. 처음 보는 in-hand rotation 시연 8개에서 궤적당 GPU 시간이 처음부터 학습할 때의 0.393시간에서 0.034시간으로 줄어듦.

**무슨 문제인가**

사람 손 시연을 robot hand로 retargeting한 뒤 그 궤적을 물리적으로 따라 하는 tracking policy를 얻으려면 시연마다 PPO 같은 model-free RL을 돌려야 해서 계산이 많이 듦. 이렇게 학습하면 손이 물체를 어떻게 움직이는지에 대한 물리 지식이 policy 가중치 안에 섞여 들어감. 그래서 다음 시연을 배울 때 그 지식을 꺼내 쓰지 못하고, 비슷한 접촉 과정을 시연마다 다시 배우게 됨. 저자들은 시연마다 궤적은 달라도 접촉을 만들고 유지하고 떼는 과정은 반복된다는 점에 주목함.

**어떻게 푸나**

ContactForge는 시연마다 따로 둔 tracking policy들과, 이들이 모두 공유하는 differentiable world model 하나로 이루어짐. 접촉 상태는 손 mesh의 각 vertex에서 물체 표면까지의 거리로 나타냄(vertex-wise distance field). 그래서 붙었는지 여부만이 아니라 접촉 직전의 거리 변화도 담음. world model은 손·물체 상태, 행동, 접촉 거리, 물체 질량·마찰 같은 물리 파라미터를 받아 다음 손·물체 상태와 다음 접촉 거리를 함께 예측함. 모든 policy가 시뮬레이터에서 모은 경험을 한 replay buffer에 모아 이 모델을 학습함. 그 뒤 모델을 고정하고, 각 policy는 자기 시연의 reference goal을 받아 상상 rollout을 굴리며 return의 gradient를 모델을 거쳐 역전파해 따로 업데이트함. 이 구조는 SuperMimic(humanoid용 differentiable world model 기반 policy 학습)을 따르되 world model 공유와 접촉 예측을 더한 것임.

**결과**

- DexHOI(사람 손-물체 상호작용 데이터셋)에서 나눈 in-hand rotation 궤적 52개를 함께 학습함. 성공률(물체 위치 오차 20 mm, 회전 오차 30도 이내)은 ContactForge 88.5%, 접촉 예측을 뺀 공유 모델 80.8%, 시연마다 world model을 따로 둔 SuperMimic 84.6%임. 궤적당 GPU 시간은 각각 0.10, 0.12, 0.43시간임.
- pick-and-place 궤적 80개 공동 학습에서는 모든 world model 방법이 성공률 100%임. 궤적당 GPU 시간은 ContactForge 0.06시간, 접촉 없는 공유 모델 0.12시간, SuperMimic 0.18시간임. PPO 기반 ManipTrans는 97.5%에 1.37시간임.
- 학습에 쓰지 않은 in-hand rotation 시연 8개에 미리 학습된 world model을 재사용함. ContactForge는 성공률 100%에 0.034시간, 접촉 없는 공유 모델은 87.5%에 0.064시간, 처음부터 학습한 SuperMimic은 87.5%에 0.393시간임.
- 같은 조건의 처음 보는 pick-and-place 20개에서는 접촉 예측 유무에 따른 차이가 작음(궤적당 GPU 시간 ContactForge 0.033시간, 접촉 없는 공유 모델 0.035시간, 둘 다 성공률 100%).

**한계**

모든 실험이 시뮬레이션이며 실로봇 실험은 없음. 처음 보는 in-hand rotation 평가는 시연 8개뿐이라 100%와 87.5%의 차이는 궤적 1개에 해당하고, seed 반복이나 분산은 본문에서 확인 불가함. world model 입력에 손·물체 mesh로 계산한 접촉 거리와 물체 질량·마찰 같은 물리 파라미터가 들어가므로, 이 값을 바로 얻기 어려운 실제 환경으로 옮기는 방법은 다루지 않음.

**누리랩 연구와의 연결**

- 여러 dexterous manipulation 과제가 접촉 dynamics를 예측하는 world model 하나를 공유해 새 과제 학습을 빠르게 한 사례임. world model을 과제 간 지식 저장소로 쓰는 방향과 tactile perception 연구에서 비교 대상으로 쓸 수 있음.
- 손 표면 vertex별 접촉 거리를 상태에 넣는 표현은, 접촉 예측 오차를 dexterous 조작의 failure detection 신호로 쓰는 실험으로 이어 볼 수 있음.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 시연별 policy들이 모은 rollout이 공유 replay buffer를 거쳐 world model을 학습시키고, 고정된 world model이 손 표면의 접촉 거리(0~40 mm 색)를 예측하며 각 policy가 따로 업데이트되는 흐름을 보여 줌.*

*영상: [처음 보는 사각 기둥 회전 시연을 행마다 사람 reference, ContactForge, 처음부터 학습한 SuperMimic 순으로, 열마다 학습 iteration 단계별로 보여 주는 영상임.](https://blog-media.assets.alphaxiv.org/videos/01a254ad-9de3-7a76-85cb-aca53853203d/1dd5dc7e-c828-4ac3-a420-792e37965183) (alphaXiv 요약에서 가져옴)*

---

### 14. LAGEN: Are Vision-Language Agents Latency Aware? (66점)

[arXiv](https://arxiv.org/abs/2612.08038) · [PDF](https://arxiv.org/pdf/2612.08038) · [alphaXiv](https://www.alphaxiv.org/abs/2612.08038) · [프로젝트 페이지](https://ragen-ai.github.io/lagen)

- **저자**: Talha Chafekar, Zihan Wang, Zeju Li, Xinyuan Li, Qineng Wang, Jiajun Wu, Yuke Zhu, Yi Dong 외 3명
- **분야**: VLA · robotics relevance 8/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> VLA가 추론하는 동안 환경이 계속 움직여 action이 늦게 적용되는 문제(action latency)를, 실제 GPU에서 잰 지연 패턴을 시뮬레이션에서 재현해 학습하는 방식으로 줄임. RTX 3090 실시간 평가에서 12개 과제, 3개 VLA의 36개 조합 모두 return이 오름.

**무슨 문제인가**

기존 VLA benchmark는 policy가 추론하는 동안 환경을 멈추므로 추론 지연의 영향이 드러나지 않음. 환경을 멈추지 않고 RTX 3090에서 실시간으로 돌리면 12개 환경의 VLA policy 36개가 지연 없을 때 return의 비율로 중앙값 6.6%만 유지함. quantization이나 action chunking 같은 가속은 지연을 줄일 뿐 없애지 못함. 미리 정한 고정 지연으로 학습하는 기존 방법은 실제 배치 환경에서 어떤 지연이 얼마나 자주, 연달아 생기는지를 반영하지 못함.

**어떻게 푸나**

LAGEN은 먼저 target 배치 환경(모델, 소프트웨어, GPU)에서 관측 시점부터 action이 준비될 때까지의 시간(action latency)을 요청 순서대로 기록함. 이 기록에 latency profile이라는 생성 모델을 맞춤. 가장 정교한 Temporal profile은 normal과 slow 두 상태를 두어, 느린 요청이 연달아 생기는 구간까지 재현함. 시뮬레이터는 profile에서 새 지연 열을 뽑아 frame 단위로 바꾸고, action이 준비되기 전까지 이전 action 반복이나 기존 chunk 이어 쓰기로 환경을 진행함(latency replay). 이 지연 시뮬레이터에서 작은 RL teacher를 학습하고, 고정된 teacher의 action label로 OpenVLA, π0.5, GR00T를 SFT함. chunk를 내는 설정에는 DAgger를 더하고, prompt에 지연 값을 글로 넣거나 최근 frame을 함께 넣는 입력도 비교함.

**결과**

- 지연 생성 모델이 실제 GPU 성능을 얼마나 맞히는지 잼(GPU 5종, 과제 3개, 모델 2개의 30개 경우). 실측 return과 시뮬레이션 예측 return의 정규화 평균 절대 오차(NMAE)가 Temporal 3.81퍼센트포인트, IID(실측 분포에서 요청마다 독립 추출) 4.58퍼센트포인트임. Normal(실측 평균·분산의 정규분포) 6.55퍼센트포인트, 평균 지연 고정 8.93퍼센트포인트임.
- RTX 3090 profile로 시뮬레이션에서 학습한 뒤 같은 GPU에서 실시간 평가함. 36개 과제-모델 조합 모두 return이 오름. Flappy Bird에서 지연 미학습 policy는 지연 없을 때 return의 1~4%만 내지만, profile 학습 policy는 84~97%를 냄.
- 지연 0~4 frame을 섞어 학습한 Flappy Bird policy에서, prompt에 지연 값을 넣으면 평균 return이 268~434이고 넣지 않으면 20 미만임.
- 지연 간 전이는 비대칭임. Demon Attack에서 16 frame 학습 policy는 8 frame에서 같은 지연 학습 policy의 85%를 내지만, 반대 방향은 27%임.

**한계**

모든 실험이 시계를 제어할 수 있는 게임과 시뮬레이션 환경이고, 저자도 실로봇 전이는 보이지 못했다고 밝힘. 평균 지연 학습과 profile 학습 비교는 seed 1개이고 평가 절차와 batch 크기가 달라, 차이를 지연 분포만의 효과로 볼 수 없음. VLA 성능은 지연 시뮬레이터에서 학습한 작은 RL teacher의 증류에 기대므로, teacher를 만들기 어려운 과제에 그대로 쓰기는 어려움.

**누리랩 연구와의 연결**

- 누리랩 VLA 실로봇 실험에서 추론 지연을 실측해 profile로 만들고 시뮬레이션 학습과 평가에 넣는 절차로 바로 가져다 쓸 수 있음. 환경을 멈추는 평가 결과를 실로봇 성능으로 해석할 때 주의할 근거가 됨.
- 지연 때문에 같은 frame에 다른 action이 필요해지는 latency aliasing은, 동적 물체 manipulation의 failure diagnosis에서 실패 원인 후보로 따로 확인할 만함.

*대표 그림: 왼쪽은 평가에 쓴 게임 6개(Flappy Bird, Deadly Corridor, Atari 4종)와 embodied 과제 6개(MuJoCo 4종, Balance, InterceptGrabFast) 화면임. 오른쪽 radar chart는 OpenVLA, π0.5, GR00T의 지연 학습 전(실선)과 후(점선) return을 지연 없는 return 대비 비율로 그렸고, 학습 후 대부분 과제에서 바깥으로 넓어짐.*

---

### 15. Beyond Success Rate: Phase-Conditioned Diagnosis of Behavior Cloning Policies for Robotic Manipulation (35점)

[arXiv](https://arxiv.org/abs/2612.08042) · [PDF](https://arxiv.org/pdf/2612.08042) · [alphaXiv](https://www.alphaxiv.org/abs/2612.08042) · [코드](https://github.com/Maria20232/phasediag)

- **저자**: Maria Saibaa, Claudio Zito
- **분야**: Manipulation · robotics relevance 9/10 · 1차 스크리닝 72점
- **학회**: CoRL 양식 (추정) · 근거: 1단 구성, 초록 아래 'Keywords:' 줄
- **읽은 원문**: PDF 전문

> behavior cloning policy를 과제 단계별 expert 상태에서 다시 출발시켜 단계마다 과제를 끝낼 수 있는지 재는 진단 절차 PhaseDiag를 제안함. robosuite Lift에서 접근 단계(Approach) 상태에서 출발하면 성공률이 0%지만 잡기 직전 상태(Pre-grasp)에서 출발하면 약 73%로 오르는 등, 단일 성공률이 숨기는 단계별 차이를 드러냄.

**무슨 문제인가**

behavior cloning(BC) policy가 실패해도 전체 성공률 하나로는 어느 단계에서 왜 막혔는지 알 수 없음. offline action 오차는 closed-loop 행동을 직접 반영하지 못하고, 성공률은 단계 간 차이를 평균으로 지움. 특히 어떤 단계에 도달하지 못해서 실패하는지, 그 단계에서 시작해도 끝내지 못하는지를 두 지표 모두 가르지 못함. StepEval처럼 rollout 안에서 subgoal 달성을 세는 방법도 policy가 그 subgoal까지 스스로 가야만 측정이 됨.

**어떻게 푸나**

PhaseDiag는 학습이 끝난 policy를 고정한 채, 시연 궤적의 의미 있는 단계 상태에서 rollout을 새로 시작해 과제 완료 여부를 기록함. 먼저 과제별 규칙으로 단계 시점을 고름. Lift는 Approach, Pre-grasp, Grasp, Post-grasp, Pre-success의 5단계이고, 그리퍼와 큐브 거리, grasp 판정, 큐브 높이로 시점을 정함. Stack은 Approach, Grasp-transport(큐브를 잡아 든 시점), Near-placement(두 큐브가 수평 0.05 m 안에 든 놓기 직전)로 나눔. 다음으로 시뮬레이션을 초기화하고 expert action prefix를 그 시점까지 재생해 controller와 그리퍼 이력을 복원함. 그 뒤 기록된 MuJoCo 상태로 덮어쓰고 controller를 갱신해 재생 중 누적된 오차를 지움. 복원 상태가 기록과 일치하는지, 이미 성공한 상태인지, expert 행동으로 이어 갔을 때 성공하는지를 확인해 초기화를 검증함. 마지막으로 고정된 policy를 정해진 step 예산(Lift 400, Stack 500) 안에서 돌려 단계별 성공률을 내고, offline action 오차와 함께 보고함.

**결과**

- Lift(큐브 하나를 집어 들어 올리는 robosuite 과제), 전체 시연으로 학습한 checkpoint, seed 7개 평균임. Approach에서 출발하면 BC-50(50 epoch 학습)과 BC-500(500 epoch 학습) 모두 성공률 0%임. Pre-grasp부터는 72.6%와 73.1%, Pre-success에서는 98.9%와 99.4%로 오름.
- Stack(큐브를 다른 큐브 위에 쌓는 과제), seed 3개, 시연 상태 15개 기준임. Grasp-transport 성공률은 BC-500 11.1%, BC-50 4.4%이고, Near-placement는 15.6% 대 6.7%로 둘 다 낮음. 예산을 1000 step으로 늘리면 Near-placement가 22.2%와 13.3%로 오름.
- 학습에서 뺀 held-out 시연(Lift 2개, Stack 4개)에서 출발하면 Lift에서는 BC-50이 BC-500보다 높음. Lift Pre-grasp, Grasp, Post-grasp에서 BC-50은 100%, BC-500은 83.3%임. 예산을 1600 step으로 늘리면 이 차이는 사라짐.
- held-out action MSE는 Lift에서 BC-500이 약간 낮고(0.01672 대 0.01755), Stack에서는 더 높음(0.03416 대 0.02857). 학습 시간이 길다고 모든 지표가 함께 좋아지지는 않음.

**한계**

과제는 시뮬레이션 2개, policy는 MLP BC뿐이고, 시연도 한 사람이 모은 25개와 40개로 작음. held-out 평가는 시연 2개와 4개라 표준편차가 크고 통계적 우열을 말하기 어려움. reset 상태에서 출발한 평가(모두 0/20)는 checkpoint와 seed가 기록되지 않아 비교에 쓰지 못했고, 실로봇 결과는 없음.

**누리랩 연구와의 연결**

- failure diagnosis 연구에서 policy가 어느 단계에 도달하지 못하는지와 그 단계에서 끝내지 못하는지를 가르는 평가 절차로 참고할 수 있음. VLA나 diffusion policy에 붙이려면 상태 복원 절차를 새로 검증해야 함.
- 상태 복원 후 continuation 성공률은 recovery policy나 test-time intervention을 어느 단계에 넣을지 정하는 기준선으로 쓸 수 있음. 다만 이 논문 규모로는 방법론 근거가 약함.

*대표 그림: 측정 결과가 아니라 PhaseDiag 절차를 그린 개념도임. 위쪽은 단계 선택, 초기화, 초기화 검증, 고정 policy 평가의 4단계이고, 아래쪽은 Lift의 5개 단계 상태를 도식으로 그려 각 상태에서 별도 rollout을 시작함을 보여 줌.*

---

## 오늘의 흐름

- **policy는 고정하고 실행 단계에서 고치기**: policy 가중치를 건드리지 않고 실행 단계에서 행동을 고치는 논문이 다섯 편임. 고치는 대상은 저수준 명령(System 0.5), 입력 token(THING), action 후보 선택(Reading the Flow), steering 규칙(SteeringRSI), 출력 trajectory(AnyWM)로 저마다 다름. [System 0.5](https://arxiv.org/abs/2612.08624), [THING](https://arxiv.org/abs/2612.09138), [Reading the Flow](https://arxiv.org/abs/2612.08129), [SteeringRSI](https://arxiv.org/abs/2612.08756), [AnyWM](https://arxiv.org/abs/2612.11135)
- **world model의 학습 신호를 물리로 검증하기**: 생성 영상이 그럴듯해도 접촉 결과가 틀리는 문제를 simulator나 digital twin이 만든 정답으로 줄임. 예측 target을 바꾸거나, 고장별 가중치 변화량을 미리 만들거나, 접촉 거리를 함께 예측하게 하는 방식임. [A Twin Knows What Pixels Don't](https://arxiv.org/abs/2612.08422), [From Foresight to Insight](https://arxiv.org/abs/2612.09072), [What-If Weights](https://arxiv.org/abs/2612.08607), [ContactForge](https://arxiv.org/abs/2612.11705)
- **실패를 데이터와 진단으로 바꾸기**: 실패 rollout을 보고 복구 데이터를 만드는 프로그램을 쓰거나, 실패 원인을 고쳐 skill로 쌓거나, 단계별로 다시 출발시켜 어디서 막히는지 잼. [Code as DAgger](https://arxiv.org/abs/2612.10332), [SteeringRSI](https://arxiv.org/abs/2612.08756), [PhaseDiag](https://arxiv.org/abs/2612.08042)
- **world model의 쓰임과 구조를 다시 짜기**: 기록된 전이로 그래프를 한 번 만들어 value iteration으로 풀거나, 학습 장면의 위치를 외우는 지름길을 막거나, 추론 때 미래 영상 생성을 빼고 행동만 뽑음. [Compiled Transition Memory](https://arxiv.org/abs/2612.09657), [Decoupling Spatial Memory](https://arxiv.org/abs/2612.09794), [WE-Dream](https://arxiv.org/abs/2612.10741)
- **실제 배포 조건을 평가에 넣기**: 추론 지연과 controller 변화처럼 시뮬레이션 평가가 보통 빼 두는 조건을 재현해 학습과 평가에 넣음. [LAGEN](https://arxiv.org/abs/2612.08038), [System 0.5](https://arxiv.org/abs/2612.08624)

## 해볼 만한 연구

### flow VLA의 likelihood를 실행 전 실패 감지 신호로 쓰기
- 질문: 고정된 flow 기반 VLA의 velocity 예측 오차로 계산한 action likelihood가, 그 action chunk를 실행했을 때의 실패를 미리 가려낼 수 있는지 밝힘.
- 첫 실험: LIBERO(시뮬레이션 조작 과제 모음)에서 π0.5 rollout을 모아 chunk별 likelihood score와 실패 여부를 기록함. 실패 예측 AUROC를 이 score, action 후보 간 분산, 별도 학습한 실패 분류기 세 가지 사이에서 비교함.
- 가장 가까운 연구: [Reading the Flow](https://arxiv.org/abs/2612.08129)는 같은 score를 후보 고르기에만 씀. 이 연구는 실패를 감지하고 멈추거나 다시 뽑는 시점을 정하는 데 씀.

### 실행 수준 실패와 policy 수준 실패를 가르는 진단기
- 질문: 실패가 controller·몸체 변화 때문인지 policy 판단 때문인지를, 실행 중 tracking error와 world model 예측 잔차로 구분할 수 있는지 밝힘.
- 첫 실험: LIBERO에서 π0.5에 저수준 변화(지연, gain, payload)와 장면 변화(물체 위치, 방해물)를 따로 넣음. tracking error 기반 분류와, 별도로 학습한 world model이 예측한 다음 관측과 실제 관측의 차이(예측 잔차) 기반 분류의 원인 판별 정확도를 비교함.
- 가장 가까운 연구: [System 0.5](https://arxiv.org/abs/2612.08624)는 저수준 변화를 보정만 하고 원인을 판별하지 않음. [What-If Weights](https://arxiv.org/abs/2612.08607)는 미리 정한 고장만 다룸.

### manipulation world model의 장면 외우기 점검
- 질문: manipulation용 world action model(미래 장면과 행동을 함께 예측하는 모델)도 학습 장면의 물체 배치를 외워 쓰는지, 그리고 이것이 무작위 장면에서 성능이 낮아지는 원인인지 밝힘.
- 첫 실험: Fast-WAM(미래 장면 예측과 행동 예측을 함께 학습하는 world action model) 같은 모델의 중간 feature에 물체 위치 probe를 붙임. 깨끗한 장면과 무작위 장면에서 probe loss와 성공률을 비교함. 이어 probe의 gradient를 뒤집어 backbone이 위치를 외우지 못하게 했을 때와 그러지 않았을 때의 성공률 차이를 잼.
- 가장 가까운 연구: [Decoupling Spatial Memory](https://arxiv.org/abs/2612.09794)는 navigation에서만 위치 외우기를 다룸. [From Foresight to Insight](https://arxiv.org/abs/2612.09072)는 예측 target을 바꿔 성능을 올렸지만 외우기 여부를 재지 않음.

## 꼭 읽을 논문

- [A Twin Knows What Pixels Don't](https://arxiv.org/abs/2612.08422): video world model이 접촉 결과를 틀리는 정도를 digital twin으로 재고 줄이는 방법이라, world model 기반 policy 평가와 failure detection의 기준이 됨.
- [WE-Dream](https://arxiv.org/abs/2612.10741): 사람 영상에서 뽑는 사전학습용 행동 정보를 latent action, 손 자세, 영상만 쓰기 세 가지로 바꿔 같은 조건에서 비교했고, 그 결과를 실로봇 휴머노이드에서 보임.
- [Code as DAgger](https://arxiv.org/abs/2612.10332): 실패 rollout을 복구 데이터로 바꾸는 절차가 구체적이고, 학습량을 맞춘 비교까지 있어 recovery 연구의 baseline으로 쓸 만함.
- [THING](https://arxiv.org/abs/2612.09138): frozen policy의 visual token 자리에 촉각 belief를 넣는 방식이라, 고정된 policy에 새 감각을 넣는 문제의 출발점이 됨.
- [From Foresight to Insight](https://arxiv.org/abs/2612.09072): world action model의 예측 target만 바꿔 일반화가 달라짐을 보여, 우리 world model 학습 목표 설계에 바로 이어짐.

---

<details>
<summary><strong>전체 1차 스크리닝 결과 (1324편, 점수순)</strong></summary>

<table><thead><tr><th>#</th><th>제목</th><th>점수</th><th>Robotics</th><th>분야</th><th>한 줄 근거</th></tr></thead><tbody>
<tr><td>1</td><td><a href='https://arxiv.org/abs/2612.08624'>System 0.5: Learning to Restore Nominal VLA Execution Under Unknown Low-Level Changes</a></td><td>76</td><td>9</td><td>VLA</td><td>저수준 시스템 변화 하에서 VLA 실행을 복원하는 System 0.5를 학습함. 배포 시 실패 복구 문제에 직접 부합함</td></tr>
<tr><td>2</td><td><a href='https://arxiv.org/abs/2612.09138'>THING: Driving Frozen Vision-Based Robot Policies by Active Touch</a></td><td>74</td><td>9</td><td>Tactile</td><td>동결 vision policy를 능동 접촉으로 구동해 시야 차단 상황을 해결함. 새로운 문제 설정임</td></tr>
<tr><td>3</td><td><a href='https://arxiv.org/abs/2612.08129'>Reading the Flow: Likelihood-Guided Action Sampling for Vision-Language-Action Models</a></td><td>72</td><td>9</td><td>VLA</td><td>MoT 구조 VLA의 flow action expert에서 likelihood 기반 inference-time 행동 샘플링을 제안함.</td></tr>
<tr><td>4</td><td><a href='https://arxiv.org/abs/2612.08042'>Beyond Success Rate: Phase-Conditioned Diagnosis of Behavior Cloning Policies for Robotic Manipulation</a></td><td>72</td><td>9</td><td>Failure Diagnosis</td><td>BC policy의 실패를 phase 조건으로 진단하는 프레임워크임. failure diagnosis 우선 주제에 직접 부합함</td></tr>
<tr><td>5</td><td><a href='https://arxiv.org/abs/2612.08422'>A Twin Knows What Pixels Don&#x27;t: Video Generators as Physically Grounded Robot World Models</a></td><td>72</td><td>9</td><td>World Model</td><td>비디오 생성기를 물리 기반 로봇 world model로 씀. 접촉 정보를 픽셀 복원 한계 너머로 다룸</td></tr>
<tr><td>6</td><td><a href='https://arxiv.org/abs/2612.08607'>What-If Weights: Adapting a Frozen World Model to Physical Faults with a Few Dials</a></td><td>72</td><td>9</td><td>World Model</td><td>동결 world model을 소수 파라미터로 물리 결함에 적응시킴. test-time 적응 주제에 부합함</td></tr>
<tr><td>7</td><td><a href='https://arxiv.org/abs/2612.08756'>SteeringRSI: Self-Improving Steering for Persistent Deployment of Generalist Robot Policies</a></td><td>72</td><td>9</td><td>Test-time Steering</td><td>배포 간 지속 개선되는 steering으로 generalist policy를 적응시킴. inference-time optimization 우선 주제에 부합함</td></tr>
<tr><td>8</td><td><a href='https://arxiv.org/abs/2612.09072'>From Foresight to Insight: Grounding Robotic Manipulation in Physical Dynamics</a></td><td>72</td><td>9</td><td>World Action Model</td><td>WAM에서 미래 예측이 실제로 기여하는 바를 진단하고 물리 grounding으로 개선함. 분석 기반이라 설득력 있음</td></tr>
<tr><td>9</td><td><a href='https://arxiv.org/abs/2612.09657'>Zero-Shot Control from Latent World Models via Compiled Transition Memory</a></td><td>72</td><td>9</td><td>World Model</td><td>JEPA world model을 compile-then-solve 제어 interface로 전환함. test-time planning 오차 누적 문제를 새롭게 다룸</td></tr>
<tr><td>10</td><td><a href='https://arxiv.org/abs/2612.09794'>Decoupling Spatial Memory in Navigation World Models</a></td><td>72</td><td>9</td><td>World Model</td><td>navigation world model에서 공간 memory를 분리함. 미지 장면 일반화 문제와 memory 주제에 부합함</td></tr>
<tr><td>11</td><td><a href='https://arxiv.org/abs/2612.10332'>Code as DAgger: Teaching Robot Policies to Recover through Agentic Coding</a></td><td>72</td><td>9</td><td>Failure Recovery</td><td>agentic coding으로 DAgger식 복구 데이터를 생성함. failure recovery 주제에 직접 부합함</td></tr>
<tr><td>12</td><td><a href='https://arxiv.org/abs/2612.10741'>WE-Dream: Generalizable Humanoid World-Action Models with Latent-Action Pretraining and Routed Attention</a></td><td>72</td><td>9</td><td>Humanoid WAM</td><td>16B humanoid world-action foundation model을 latent action 사전학습으로 학습함. 규모 크나 스케일 중심 기여도 있음</td></tr>
<tr><td>13</td><td><a href='https://arxiv.org/abs/2612.11135'>AnyWM: One World Model Reads Any VLA&#x27;s Trajectory to Anticipate Hidden Motion</a></td><td>72</td><td>9</td><td>World Model</td><td>한 world model이 모든 VLA 궤적을 읽어 가려진 움직임을 예측함. 가림 문제에 새로운 접근임</td></tr>
<tr><td>14</td><td><a href='https://arxiv.org/abs/2612.11705'>ContactForge: Amortizing Dexterous Skill Learning via a Shared Contact-Centric World Model</a></td><td>72</td><td>9</td><td>World Model</td><td>접촉 중심 공유 world model로 dexterous skill 학습을 amortize함. 정책 파라미터에 물리를 묻지 않는 표현임</td></tr>
<tr><td>15</td><td><a href='https://arxiv.org/abs/2612.08038'>LAGEN: Are Vision-Language Agents Latency Aware?</a></td><td>72</td><td>8</td><td>VLA</td><td>VLA 등 에이전트의 action latency 인식 여부를 평가함. 실시간 제어 문제를 직접 다룸</td></tr>
<tr><td>16</td><td><a href='https://arxiv.org/abs/2612.10340'>Bridge-WAM: Bridging Predictive World Modeling and One-Step Vision-Language-Action Control</a></td><td>70</td><td>10</td><td>VLA</td><td>predictive world 학습과 MeanFlow one-step action 생성을 결합한 VLA임. LIBERO 4개 suite 평균 98.5%를 보고함. 시뮬레이션 중심이고 LIBERO는 포화 상태라 추가 근거가 필요함.</td></tr>
<tr><td>17</td><td><a href='https://arxiv.org/abs/2612.08215'>From a Few Demos to the Whole Table: Active Noise Maps for Spatial Generalization of VLA Policies</a></td><td>70</td><td>9</td><td>VLA</td><td>소수 demo에서 active noise map으로 VLA 공간 일반화를 개선함. VLA 우선 주제이며 문제 설정 명확함</td></tr>
<tr><td>18</td><td><a href='https://arxiv.org/abs/2612.08301'>Action-Efficient Planning with Memory-Augmented Latent World Models</a></td><td>70</td><td>9</td><td>World Model</td><td>latent world model에 action-gated memory를 붙여 배포 시 dynamics 변화에 적응함. memory와 world model 결합임</td></tr>
<tr><td>19</td><td><a href='https://arxiv.org/abs/2612.08462'>Remember Where It Was: Language-Indexed Spatial Memory for Embodied Instruction Following</a></td><td>70</td><td>9</td><td>Robot Memory</td><td>언어로 색인한 공간 memory로 embodied instruction following을 개선함. robot memory 우선 주제임</td></tr>
<tr><td>20</td><td><a href='https://arxiv.org/abs/2612.08595'>Mixed-Initiative Hierarchical Robot Control with Procedural Memory</a></td><td>70</td><td>9</td><td>VLA</td><td>procedural memory를 쓰는 혼합 주도 계층 제어임. VLM과 VLA 피드백 연결 및 memory 관련임</td></tr>
<tr><td>21</td><td><a href='https://arxiv.org/abs/2612.08651'>ESM-VLA: Event-Linked Spatial Memory for Hierarchical Robot Manipulation in Simulation</a></td><td>70</td><td>9</td><td>VLA</td><td>이벤트에 연결된 공간 memory를 계층 VLA에 결합해 과거 상태 지시를 수행함. robot memory 주제에 직접 부합하나 시뮬레이션 한정임</td></tr>
<tr><td>22</td><td><a href='https://arxiv.org/abs/2612.09158'>SEER: State-Estimated Event-Triggered Replanning for Frozen Robot Foundation Models</a></td><td>70</td><td>9</td><td>Failure Recovery</td><td>동결 foundation model용 상태 추정 기반 event-triggered replanning임. 실패 대응 관련 높음</td></tr>
<tr><td>23</td><td><a href='https://arxiv.org/abs/2612.09378'>Robo3DSG: Benchmarking Spatial Understanding in Vision-Language-Action Models</a></td><td>70</td><td>9</td><td>VLA Benchmark</td><td>VLA의 3D 공간 이해를 scene graph 기반으로 평가함. spatial reasoning과 scene graph 우선 주제임</td></tr>
<tr><td>24</td><td><a href='https://arxiv.org/abs/2612.09451'>Self-Refining Scene Memory toward Open-World Robot Autonomy</a></td><td>70</td><td>9</td><td>Scene Memory</td><td>스스로 지식 간극을 해소하는 scene memory임. robot memory와 active perception에 부합함</td></tr>
<tr><td>25</td><td><a href='https://arxiv.org/abs/2612.09653'>TouchWAM: Unification Unlocks Scale for Tactile Dexterous World Action Models</a></td><td>70</td><td>9</td><td>Tactile WAM</td><td>tactile dexterous world action model을 통합 형식으로 scale함. tactile과 world model 우선 주제임</td></tr>
<tr><td>26</td><td><a href='https://arxiv.org/abs/2612.09718'>DexWAM: Learning General Dexterous World Action Model from Egocentric Human Data</a></td><td>70</td><td>9</td><td>Dexterous WAM</td><td>ego 인간 데이터로 범용 dexterous world action model을 학습함. 데이터 확장 방식으로 관련 높음</td></tr>
<tr><td>27</td><td><a href='https://arxiv.org/abs/2612.10457'>MXI-PhysICL: Adapting Robotic Manipulation to Unseen Physics from Routine Interactions</a></td><td>70</td><td>9</td><td>Manipulation</td><td>일상 상호작용만으로 미지 물리에 조작을 적응하는 in-context 방식임. 새로운 문제 설정임</td></tr>
<tr><td>28</td><td><a href='https://arxiv.org/abs/2612.10781'>The Illusion of Success: Why Valid Demonstrations Break Visuomotor Policies</a></td><td>70</td><td>9</td><td>Imitation Learning</td><td>성공한 demo도 visuomotor policy를 망칠 수 있음을 보임. demo 선별 기준을 재고하게 하는 문제 제기임</td></tr>
<tr><td>29</td><td><a href='https://arxiv.org/abs/2612.11606'>Short Hops, Long Plans: Training-Free Long-Horizon Planning with JEPA World Models</a></td><td>70</td><td>9</td><td>World Model Planning</td><td>JEPA world model의 장기 계획 성공률 하락을 보이고 학습 없는 장기 planning을 제안함. test-time planning 우선 주제임</td></tr>
<tr><td>30</td><td><a href='https://arxiv.org/abs/2612.11304'>FM-RAG Fusion: Globally Consistent Open-Vocabulary Hierarchical Spatial Memory for Online Robots</a></td><td>70</td><td>8</td><td>Semantic Map</td><td>전역 일관 open-vocabulary 계층 공간 memory를 온라인으로 유지함. scene graph와 semantic mapping 주제에 부합함</td></tr>
<tr><td>31</td><td><a href='https://arxiv.org/abs/2612.09709'>QCG: Calibrated Directed Geometry for Planning with Visual World Models</a></td><td>70</td><td>8</td><td>World Model</td><td>visual world model 기반 goal-image 계획에서 quasimetric cost-to-go로 남은 비용을 학습해 action을 평가함. pixel-control 5개 과제에서 기존 최고보다 높은 성공률을 보였다고 주장하며 새 formulation이나 시뮬레이션 위주로 보임.</td></tr>
<tr><td>32</td><td><a href='https://arxiv.org/abs/2612.09871'>Adaptive Residual Transport for Counterfactual World Models</a></td><td>70</td><td>7</td><td>World Model</td><td>counterfactual world model에서 행동 변화 시 residual transport를 다룸. counterfactual 및 world model 주제와 직접 부합함</td></tr>
<tr><td>33</td><td><a href='https://arxiv.org/abs/2612.09104'>JEV-WAM: In-Context Learning from Human Ego Demonstrations</a></td><td>68</td><td>9</td><td>In-context IL</td><td>인간 ego 영상 한 편으로 고정 가중치 로봇이 과제를 수행함. cross-embodiment 문제 설정이 흥미함</td></tr>
<tr><td>34</td><td><a href='https://arxiv.org/abs/2612.09116'>EvoTac-VLA: Unifying Interaction Foresight and Contact Dynamics Awareness for Visuotactile Manipulation</a></td><td>68</td><td>9</td><td>Tactile VLA</td><td>시각 촉각 VLA에 상호작용 foresight와 접촉 동역학을 통합함. tactile 우선 주제에 부합함</td></tr>
<tr><td>35</td><td><a href='https://arxiv.org/abs/2612.09399'>EVA: Geometry-Grounded Sparse Planning for Robotic Manipulation</a></td><td>68</td><td>9</td><td>Manipulation Planning</td><td>기하 grounding된 sparse planning으로 VLM 조작 계획을 실행 가능하게 함. long-horizon 관련이 있음</td></tr>
<tr><td>36</td><td><a href='https://arxiv.org/abs/2612.09598'>Credit Where Credit Is Due: Milestone-Guided Reinforcement Learning for Vision-Language-Action Models</a></td><td>68</td><td>9</td><td>VLA RL</td><td>milestone 기반 dense reward로 VLA RL post-training의 credit assignment를 개선함. VLA와 RL 우선 주제임</td></tr>
<tr><td>37</td><td><a href='https://arxiv.org/abs/2612.10297'>WorldBind: Binding Intent and Consequence for Vision-Language-Action Policies</a></td><td>68</td><td>9</td><td>VLA</td><td>의도와 결과를 결합하는 WorldBind로 VLA가 물리 변화를 실현하게 함. world model 요소를 VLA에 접목함</td></tr>
<tr><td>38</td><td><a href='https://arxiv.org/abs/2612.10944'>JAM: A Joint-Embedding Predictive Action Model for Visual Robot Control</a></td><td>68</td><td>9</td><td>World Action Model</td><td>joint-embedding predictive 방식으로 WAM을 구성해 고정 시각 공간 한계를 피함. 표현 학습 관점이 신선함</td></tr>
<tr><td>39</td><td><a href='https://arxiv.org/abs/2612.11069'>RoboWorld100: Learning and Evaluating Robot World Models from Diverse Play</a></td><td>68</td><td>9</td><td>World Model</td><td>다양한 play 데이터로 로봇 world model을 학습하고 평가함. 데이터셋과 평가 기여임</td></tr>
<tr><td>40</td><td><a href='https://arxiv.org/abs/2612.11385'>From Hesitation to Decision: Guiding Robotic Actions through Introspective Attention Dynamics</a></td><td>68</td><td>9</td><td>VLA</td><td>VLA 내부 attention 동역학에서 망설임을 읽어 행동을 유도하는 inference-time 기법임. test-time 우선 주제에 부합함</td></tr>
<tr><td>41</td><td><a href='https://arxiv.org/abs/2612.11656'>UniWAVE: Unifying World as Video for Embodied Intelligence</a></td><td>68</td><td>9</td><td>World Action Model</td><td>세계를 video로 통합하는 WAM UniWAVE임. video-action 표현 간극을 줄이려는 시도임</td></tr>
<tr><td>42</td><td><a href='https://arxiv.org/abs/2612.08837'>RoboEden: Learning Reusable Robot Skills from Scene Observations through Self-Tasked Practice</a></td><td>68</td><td>8</td><td>Skill Learning</td><td>장면 관찰에서 self-tasked practice로 재사용 가능한 skill을 학습함. skill 획득 파이프라인으로 흥미함</td></tr>
<tr><td>43</td><td><a href='https://arxiv.org/abs/2612.08946'>$Δ$-Plan: World-Model Planning Before the Next Frame via Differential Solution Tracking</a></td><td>68</td><td>8</td><td>World Model Planning</td><td>차분 해 추적으로 world model 계획 지연을 줄임. inference-time planning 주제임</td></tr>
<tr><td>44</td><td><a href='https://arxiv.org/abs/2612.09141'>Explicit Contact Fields: Cross-Sensor Tactile Representation without a Shared Latent Space</a></td><td>68</td><td>8</td><td>Tactile</td><td>공유 latent 없이 명시적 contact field로 센서 간 촉각 표현을 만듦. 센서 이전 문제에 기여함</td></tr>
<tr><td>45</td><td><a href='https://arxiv.org/abs/2612.10013'>RoboProgress: Dense Reward Prediction with Spatio-Temporal Reasoning</a></td><td>68</td><td>8</td><td>Reward Model</td><td>시공간 추론으로 dense 진행도 보상을 예측함. 실패 시점 라벨 문제를 다룸</td></tr>
<tr><td>46</td><td><a href='https://arxiv.org/abs/2612.10197'>NeuRobot: Self-Discovery-Driven Policy Evolution for Robot Manipulation with a Fully Autonomous Practice Loop</a></td><td>68</td><td>8</td><td>Self-improvement</td><td>자율 practice loop로 조작 policy를 자가 진화시킴. 무엇을 연습할지 스스로 정함</td></tr>
<tr><td>47</td><td><a href='https://arxiv.org/abs/2612.11024'>R$^2$SI: Recursive Robot Self-Improvement for Generalizable Embodied Agents</a></td><td>68</td><td>8</td><td>Self-improvement</td><td>실패 교정을 지침과 도구로 재귀 보존해 일반화함. failure 기반 개선이며 memory와 연결됨</td></tr>
<tr><td>48</td><td><a href='https://arxiv.org/abs/2612.10187'>Acting Without Knowing: Multimodal Models Do Not Yet Understand the Consequences of Their Actions</a></td><td>68</td><td>6</td><td>Embodied AI</td><td>LMM이 도구 배치 puzzle에서 계획·예측·전이를 같은 과제로 함께 평가해 행동과 결과 이해가 어긋남을 보임. world model 관점의 진단이나 benchmark 성격임.</td></tr>
<tr><td>49</td><td><a href='https://arxiv.org/abs/2612.08606'>RoVLA: Hierarchical Ground-and-Align Post-Training for Video-Pretrained VLAs</a></td><td>66</td><td>9</td><td>VLA</td><td>video 사전학습 VLA를 ground-and-align으로 post-training함. 행동 라벨 의존도 완화 목표임</td></tr>
<tr><td>50</td><td><a href='https://arxiv.org/abs/2612.08689'>SG2Dex: Transferring Gripper VLAs to Dexterous Hands via Selective Adaptation</a></td><td>66</td><td>9</td><td>Dexterous VLA</td><td>gripper VLA를 선택적 적응으로 dexterous hand에 이전함. 데이터 부족 문제에 실용적임</td></tr>
<tr><td>51</td><td><a href='https://arxiv.org/abs/2612.08995'>KIWI: An Adaptive Robot Policy with Key-Interval World Imagination</a></td><td>66</td><td>9</td><td>World Action Model</td><td>핵심 구간 world imagination으로 적응형 policy를 구성함. WAM 효율과 적응을 다룸</td></tr>
<tr><td>52</td><td><a href='https://arxiv.org/abs/2612.09814'>BO-VLA: Behavior Routing and Object Grounding for Compositional Generalization in Vision-Language-Action Models</a></td><td>66</td><td>9</td><td>VLA</td><td>행동 routing과 객체 grounding으로 VLA 조합 일반화를 개선함. 문제 정의가 명확함</td></tr>
<tr><td>53</td><td><a href='https://arxiv.org/abs/2612.10381'>VM-VLA: Viewpoint-Robust Monocular Vision-Language-Action Model via Multi-View Representation Learning</a></td><td>66</td><td>9</td><td>VLA</td><td>다중 시점 표현 학습으로 단안 VLA의 시점 강건성을 높임. 실용적 문제를 다룸</td></tr>
<tr><td>54</td><td><a href='https://arxiv.org/abs/2612.10559'>LinearEWM: Linear-Time Action-Conditioned Embodied World Model as Robot Simulator</a></td><td>66</td><td>9</td><td>World Model</td><td>선형 시간 action-conditioned embodied world model을 로봇 시뮬레이터로 씀. 효율성이 강점임</td></tr>
<tr><td>55</td><td><a href='https://arxiv.org/abs/2612.11628'>SpaVLA: From Explicit 3D Spatial Understanding to Robotic Manipulation</a></td><td>66</td><td>9</td><td>VLA</td><td>명시적 3D 공간 이해로 VLA 행동 생성을 유도함. embodied spatial reasoning 관련임</td></tr>
<tr><td>56</td><td><a href='https://arxiv.org/abs/2612.09463'>NativeTouch: Native Tactile Alignment with the MLLM Hierarchical Perceptual Interface</a></td><td>66</td><td>8</td><td>Multimodal</td><td>촉각을 MLLM 계층 인터페이스에 native 정렬해 physical 상호작용 이해를 시도함.</td></tr>
<tr><td>57</td><td><a href='https://arxiv.org/abs/2612.10177'>SealWM: Structured Visual World Model for Reinforcement Learning</a></td><td>66</td><td>8</td><td>RL</td><td>MBRL을 위한 구조화된 시각 world model로 imagination 학습 효율을 다룸.</td></tr>
<tr><td>58</td><td><a href='https://arxiv.org/abs/2612.10315'>Behavior-Aligned Embodied Visual Restoration for Vision-Language-Action Models in Smoke-Obscured Environments</a></td><td>66</td><td>8</td><td>VLA</td><td>연기 환경에서 VLA 행동 정합 기준의 시각 복원을 제안함.</td></tr>
<tr><td>59</td><td><a href='https://arxiv.org/abs/2612.10789'>Camera-Agnostic Robot Navigation via Cross-Embodiment Transfer</a></td><td>66</td><td>8</td><td>Navigation</td><td>차량 주행 데이터에서 cross-embodiment 전이로 카메라 불문 로봇 navigation planner를 학습함.</td></tr>
<tr><td>60</td><td><a href='https://arxiv.org/abs/2612.08379'>What Carries Forward After Failure? Budgeted Recursive Self-Improvement in Embodied Agents</a></td><td>66</td><td>8</td><td>Embodied AI</td><td>실패 후 embodied 에이전트의 budgeted 재귀 자기개선을 벤치마크함. failure recovery 주제와 직접 연결됨</td></tr>
<tr><td>61</td><td><a href='https://arxiv.org/abs/2612.08045'>A Rose by Any Other Name Is Not as Sweet: How Rephrasings Induce Failures in Embodied AI</a></td><td>66</td><td>8</td><td>Embodied AI</td><td>재구문 지시가 embodied planner 실패를 유발함을 분석함. 강건성 진단에 유용하나 분석 중심임</td></tr>
<tr><td>62</td><td><a href='https://arxiv.org/abs/2612.08280'>Command by Counterfactual: Causally Steerable and Explainable Diffusion and Reinforcement Learning Policies&quot;</a></td><td>66</td><td>8</td><td>Counterfactual</td><td>반사실 질문으로 diffusion 및 RL policy를 설명하고 조향함. counterfactual 우선 주제에 부합함</td></tr>
<tr><td>63</td><td><a href='https://arxiv.org/abs/2612.08389'>BeyondContact: Function-Aware Retargeting of Human-Object Interactions to Humanoids and New Objects</a></td><td>66</td><td>8</td><td>Humanoid</td><td>인간-물체 상호작용을 함수 인지 방식으로 humanoid와 새 물체에 retargeting함. 데이터 확보 문제에 기여함</td></tr>
<tr><td>64</td><td><a href='https://arxiv.org/abs/2612.08489'>Curating Synthetic Robot Data via Replay Consistency in Learned Dynamics</a></td><td>66</td><td>8</td><td>Synthetic Data</td><td>replay consistency로 합성 로봇 데이터를 선별함. 비디오 모델 기반 데이터 품질 관리 방식임</td></tr>
<tr><td>65</td><td><a href='https://arxiv.org/abs/2612.09464'>Learning First-Order Symbolic Visual World Models for Multi-Skill Robot Manipulation</a></td><td>66</td><td>8</td><td>TAMP</td><td>1차 기호 시각 world model을 멀티스킬 조작에 학습함. long-horizon planning 관련됨</td></tr>
<tr><td>66</td><td><a href='https://arxiv.org/abs/2612.10453'>CleanGuide: Clean-Action-Aligned Guidance for Deployment-Time Adaptation of Diffusion Policies</a></td><td>66</td><td>8</td><td>Test-time Adaptation</td><td>clean action 정렬 guidance로 diffusion policy를 배포 시 적응함. test-time optimization 주제에 부합함</td></tr>
<tr><td>67</td><td><a href='https://arxiv.org/abs/2612.10473'>Beyond Per-Step Accuracy: Diagnosing and Reducing Structured Pseudo-Label Errors in Label-Efficient Robot Visual Imitation</a></td><td>66</td><td>8</td><td>Imitation Learning</td><td>pseudo-label의 구조적 오류를 진단하고 줄임. 라벨 효율 IL의 평가 기준 문제를 지적함</td></tr>
<tr><td>68</td><td><a href='https://arxiv.org/abs/2612.10606'>AgentDexSpan: Spanning Dexterous Manipulation via Agent-Explored Skill Bases</a></td><td>66</td><td>8</td><td>Dexterous</td><td>agent가 탐색한 skill basis로 dexterous 과제를 zero-shot 조합함. skill chaining 관련임</td></tr>
<tr><td>69</td><td><a href='https://arxiv.org/abs/2612.10615'>Feasibility Over Force: A Friction-Cone Wrench Representation for Tactile Dexterous Manipulation</a></td><td>66</td><td>8</td><td>Tactile Dexterous</td><td>마찰 원뿔 wrench 표현으로 촉각 sim-to-real RL을 개선함. 표현 제안이 명확함</td></tr>
<tr><td>70</td><td><a href='https://arxiv.org/abs/2612.11007'>ReEmbody: Cross-Embodiment Robot Learning via Zero-Shot Data Transfer</a></td><td>66</td><td>8</td><td>Cross-embodiment</td><td>zero-shot 데이터 전이로 embodiment 간 로봇 학습을 수행함. 데이터 재활용 문제를 다룸</td></tr>
<tr><td>71</td><td><a href='https://arxiv.org/abs/2612.11015'>W-MoE: Predictive World-Model-Grounded Routing for Residual Flow Skill Experts</a></td><td>66</td><td>8</td><td>VLA</td><td>world model 기반 라우팅으로 residual flow skill expert를 선택함. 장기 조작의 chunk 문제를 다룸</td></tr>
<tr><td>72</td><td><a href='https://arxiv.org/abs/2612.08017'>EgoRecall: 3D Visual Grounding from Streaming Egocentric Observations</a></td><td>66</td><td>7</td><td>Embodied AI</td><td>스트리밍 egocentric 3D grounding이라는 새 설정을 제안해 관측 이력 기반 질의를 다룸.</td></tr>
<tr><td>73</td><td><a href='https://arxiv.org/abs/2612.11112'>ActionTTT: Geometry-Grounded Test-Time Training for Driving Action Models</a></td><td>66</td><td>7</td><td>VLA</td><td>주행 action 모델에 geometry 기반 test-time training 적용함. test-time optimization 주제와 부합함</td></tr>
<tr><td>74</td><td><a href='https://arxiv.org/abs/2612.09497'>EXPO2: Performant Expressive Policy RL That Works Out of the Box</a></td><td>66</td><td>7</td><td>RL</td><td>diffusion/flow policy RL을 튜닝 없이 sample 효율적으로 수행하는 EXPO2임. 로봇 정책 RL과 직접 관련됨</td></tr>
<tr><td>75</td><td><a href='https://arxiv.org/abs/2612.08128'>Lost in Rotation: Video World Models Cannot Track SO(3) State</a></td><td>66</td><td>6</td><td>World Model</td><td>비디오 world model이 SO(3) 회전 상태를 추적하지 못함을 보임. world model 한계를 짚는 진단임</td></tr>
<tr><td>76</td><td><a href='https://arxiv.org/abs/2612.08770'>TopoDex: Topology-Structured Action Generation for Dexterous Vision-Language-Action Models</a></td><td>64</td><td>9</td><td>Dexterous VLA</td><td>손 위상 구조를 반영한 action 생성을 dexterous VLA에 적용함. 표현 설계가 명확함</td></tr>
<tr><td>77</td><td><a href='https://arxiv.org/abs/2612.09957'>Control-centric Representation Learning using Action-free Datasets with Distinct Policies</a></td><td>64</td><td>8</td><td>RL</td><td>action-free 데이터에서 시각 distractor에 강한 제어 중심 표현을 학습함. 로봇 조작 데이터 활용과 직접 관련됨</td></tr>
<tr><td>78</td><td><a href='https://arxiv.org/abs/2612.08445'>GrowMoE: A Growing Mixture of Experts for Lifelong Reinforcement Learning of Vision-Language-Action Policies</a></td><td>64</td><td>8</td><td>VLA</td><td>VLA action head를 성장하는 MoE로 lifelong RL을 수행함. continual 학습 관련이나 incremental 성격도 있음</td></tr>
<tr><td>79</td><td><a href='https://arxiv.org/abs/2612.08628'>RAPID-WAM: Rethinking the World-Action Interface for Compact Action Decoding</a></td><td>64</td><td>8</td><td>World Action Model</td><td>world action model의 컴팩트 action decoding 인터페이스를 재설계함. 개입 분석 기반임</td></tr>
<tr><td>80</td><td><a href='https://arxiv.org/abs/2612.08887'>DemoShift-Bench: Are In-Context Learning Robot Policies Ready Beyond Curated Demonstrations?</a></td><td>64</td><td>8</td><td>Benchmark</td><td>in-context 로봇 policy가 비정제 demo 영상에 견디는지 평가함. 일반화 한계를 드러내는 벤치마크임</td></tr>
<tr><td>81</td><td><a href='https://arxiv.org/abs/2612.09925'>ConAct: Contact as Action for Multi-Fingered Robot Hand Policies from Human Videos</a></td><td>64</td><td>8</td><td>Dexterous</td><td>접촉을 action으로 삼아 인간 영상에서 다지 손 policy를 학습함. 표현 선택이 신선함</td></tr>
<tr><td>82</td><td><a href='https://arxiv.org/abs/2612.10240'>Sisyphus Never Stops: Task-Agnostic Object Reset Toward Unattended Real-Robot Manipulation</a></td><td>64</td><td>8</td><td>Real-robot</td><td>task-agnostic 물체 reset으로 무인 실로봇 데이터 수집을 가능케 함. 실용적 병목을 다룸</td></tr>
<tr><td>83</td><td><a href='https://arxiv.org/abs/2612.10306'>Compositional Scene-Task Transfer for Multi-Task Multi-Scene Robot Learning</a></td><td>64</td><td>8</td><td>VLA</td><td>multi-task multi-scene VLA의 scene-task 조합 전이를 연구함. 일반화 분석임</td></tr>
<tr><td>84</td><td><a href='https://arxiv.org/abs/2612.10533'>ToaSt: Touch as a State for Agentic Robot Manipulation</a></td><td>64</td><td>8</td><td>Tactile</td><td>촉각을 상태로 VLM agent 조작에 제공함. 촉각과 agentic 결합이나 방식은 단순함</td></tr>
<tr><td>85</td><td><a href='https://arxiv.org/abs/2612.10550'>Dex-DAgger: Correcting Dexterous Hand Policies with a Compliant Active Leader Glove</a></td><td>64</td><td>8</td><td>IL</td><td>컴플라이언트 leader 장갑으로 dexterous 손 DAgger를 수행함. 하드웨어와 인터페이스 기여임</td></tr>
<tr><td>86</td><td><a href='https://arxiv.org/abs/2612.10702'>EMBODY: From Egocentric Human Demonstrations to Whole-Body Humanoid Loco-Manipulation</a></td><td>64</td><td>8</td><td>Humanoid</td><td>ego 영상에서 전신 humanoid loco-manipulation을 학습함. 파이프라인 중심임</td></tr>
<tr><td>87</td><td><a href='https://arxiv.org/abs/2612.08054'>Phaseformer: Minimum Requirements for Multimodal Behavior Cloning</a></td><td>62</td><td>8</td><td>Imitation Learning</td><td>multimodal behavior cloning의 최소 요건을 분석하고 Phaseformer를 제안함. IL 모드 평균 문제를 다룸</td></tr>
<tr><td>88</td><td><a href='https://arxiv.org/abs/2612.08282'>Can an Off-the-Shelf Robot Policy Guide Camera Placement?</a></td><td>62</td><td>8</td><td>Active Perception</td><td>기성 policy로 카메라 배치를 정하는 문제를 다룸. 새로운 문제 설정임</td></tr>
<tr><td>89</td><td><a href='https://arxiv.org/abs/2612.08581'>EdgeWAM: An Efficient One-Step World Action Model for Low-Cost Edge Device Manipulation</a></td><td>62</td><td>8</td><td>World Action Model</td><td>edge 기기용 one-step world action model임. 효율화 중심이나 조작 적용이 실제적임</td></tr>
<tr><td>90</td><td><a href='https://arxiv.org/abs/2612.09979'>Vicinal Diffusion Policy: Learning Diverse Robot Trajectories with Noise-Gated Action Neighborhoods</a></td><td>62</td><td>8</td><td>Imitation Learning</td><td>action neighborhood로 diffusion policy 모드 붕괴를 완화함. IL의 다양성 문제임</td></tr>
<tr><td>91</td><td><a href='https://arxiv.org/abs/2612.10186'>DexWavelet: Wavelet-Domain Action Refinement for Dexterous Embodied Policies</a></td><td>62</td><td>8</td><td>Dexterous VLA</td><td>wavelet 영역 action refinement로 dexterous hand 성능을 높임. 모듈 추가 성격이나 문제 진단이 명확함</td></tr>
<tr><td>92</td><td><a href='https://arxiv.org/abs/2612.10255'>Fitting Execution Length to Inference Time for Asynchronous Visuomotor Policies</a></td><td>62</td><td>8</td><td>Policy Inference</td><td>추론 시간에 맞춰 실행 길이를 정하는 비동기 visuomotor 정책임. 배포 문제를 다룸</td></tr>
<tr><td>93</td><td><a href='https://arxiv.org/abs/2612.10357'>CARIO: Coding Agents for Long-Horizon Mobile Manipulation</a></td><td>62</td><td>8</td><td>Mobile Manipulation</td><td>coding agent로 장기 이동 조작을 수행함. 구조 추가 없이 agent 자체를 쓰는 점이 흥미함</td></tr>
<tr><td>94</td><td><a href='https://arxiv.org/abs/2612.10401'>KPE-AC: Kinetic Path Energy for Adaptive Chunking in Vision-Language-Action Models</a></td><td>62</td><td>8</td><td>VLA</td><td>운동 경로 에너지로 VLA action chunk 실행 길이를 적응함. 작은 모듈이나 문제는 유효함</td></tr>
<tr><td>95</td><td><a href='https://arxiv.org/abs/2612.10470'>RoboCodeVerse: Scaling Sim-Verified Articulated Assets as Code for Robot Manipulation</a></td><td>62</td><td>8</td><td>Sim Assets</td><td>코드로 시뮬레이션 검증된 articulated asset을 생성함. 조작 학습용 데이터 확장임</td></tr>
<tr><td>96</td><td><a href='https://arxiv.org/abs/2612.10747'>How Smooth Can Real-Time Action Chunking Be? Success--Smoothness Trade-offs of Inference-Time Guidance</a></td><td>62</td><td>8</td><td>Policy Inference</td><td>실시간 action chunking의 부드러움-성공 trade-off를 분석함. 분석 중심 기여임</td></tr>
<tr><td>97</td><td><a href='https://arxiv.org/abs/2612.10940'>OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination</a></td><td>62</td><td>8</td><td>Humanoid</td><td>한 번의 demo와 exocentric 상상으로 humanoid loco-manipulation을 일반화함. 데이터 효율 주제임</td></tr>
<tr><td>98</td><td><a href='https://arxiv.org/abs/2612.10561'>RoboDeliberator: Benchmarking Agentic Cognitive Capabilities in Interactive Embodied Tasks</a></td><td>62</td><td>8</td><td>Embodied AI</td><td>관측·기억·행동·검증을 분리해 상호작용 embodied 과제의 agent 인지 능력을 진단하는 benchmark임. 실패 원인 분해 관점이 좋으나 benchmark 성격임.</td></tr>
<tr><td>99</td><td><a href='https://arxiv.org/abs/2612.11226'>ELLSA-Bench: Towards Omnimodal Benchmarking of Closed-Loop Human-Scene-Robot Interaction</a></td><td>62</td><td>8</td><td>Embodied AI</td><td>인간·장면·로봇의 폐루프 omnimodal 상호작용 benchmark임. 연속적 HRI를 평가하나 benchmark 위주임.</td></tr>
<tr><td>100</td><td><a href='https://arxiv.org/abs/2612.08833'>SwarmEQA: Multi-UAV Embodied Question Answering</a></td><td>62</td><td>7</td><td>Embodied AI</td><td>다중 UAV가 증거를 능동 수집하는 EQA 벤치마크로 새 설정을 제시함.</td></tr>
<tr><td>101</td><td><a href='https://arxiv.org/abs/2612.10836'>AffordArt: Generating Interaction-Ready Articulated 3D Assets for Robotic Manipulation</a></td><td>62</td><td>7</td><td>Manipulation</td><td>로봇 조작용 affordance가 포함된 articulated 3D 에셋을 생성함.</td></tr>
<tr><td>102</td><td><a href='https://arxiv.org/abs/2612.09522'>Reducing the Sample Complexity of Sampling-based Control via Horizon Splitting</a></td><td>62</td><td>7</td><td>Planning</td><td>sampling 기반 제어의 sample complexity를 horizon splitting으로 줄임. 이론 분석이 있는 test-time planning 개선임</td></tr>
<tr><td>103</td><td><a href='https://arxiv.org/abs/2612.11084'>The Blind Skateboarder: Unlocking Dexterous Robotic Skateboarding via Interactive Perception</a></td><td>62</td><td>7</td><td>Humanoid</td><td>interactive perception으로 humanoid 스케이트보드 기술을 구현함. 특수 과제이나 시스템 인상적임</td></tr>
<tr><td>104</td><td><a href='https://arxiv.org/abs/2612.11483'>Placing the Bottleneck: Spatial Latent Scene Representations for World Models</a></td><td>62</td><td>6</td><td>World Model</td><td>world model용 공간 latent 장면 표현의 bottleneck 위치를 분석함. 시점 간 기하 보존 문제임</td></tr>
<tr><td>105</td><td><a href='https://arxiv.org/abs/2612.10458'>Patch, Don&#x27;t Retrain: Can LLM Agents Program the Weights of a Complex Robot Policy?</a></td><td>62</td><td>6</td><td>LLM Agent</td><td>LLM agent가 로봇 policy 가중치를 직접 패치할 수 있는지 탐구함. 새로운 질문이나 실용성은 불확실함</td></tr>
<tr><td>106</td><td><a href='https://arxiv.org/abs/2612.10228'>Game Agents Are Zero-Shot Robot Agents: Gamified Embodiment Alignment for Contact-Rich Manipulation</a></td><td>60</td><td>8</td><td>Manipulation</td><td>게임 foundation agent를 로봇에 정렬해 zero-shot 접촉 조작을 수행함. 아이디어 신선하나 검증 범위 확인 필요함</td></tr>
<tr><td>107</td><td><a href='https://arxiv.org/abs/2612.10500'>DiscoFlow: Disentangled Component Flow Matching with Relational Flow Alignment for Bimanual Manipulation</a></td><td>60</td><td>8</td><td>Bimanual</td><td>양팔 구성요소를 분리한 flow matching 정책임. 구조적 설계이나 incremental 성격임</td></tr>
<tr><td>108</td><td><a href='https://arxiv.org/abs/2612.11564'>GEAR-Nav: Geometric Energy-Guided Aggregation and Refinement for Vision-Language Navigation</a></td><td>60</td><td>8</td><td>VLN</td><td>기하 에너지 유도 집계로 ego 영상 기반 내비게이션 VLA를 학습함. 데이터 활용 방향임</td></tr>
<tr><td>109</td><td><a href='https://arxiv.org/abs/2612.10698'>TutelaBench: Evaluating the Safety of LLM Planners for Care Robots Among Simulated Humans</a></td><td>60</td><td>8</td><td>Embodied AI</td><td>돌봄 로봇 LLM planner의 안전을 시뮬레이션 인간 환경에서 평가하는 benchmark임. 사람 존재를 반영한 안전 정의가 장점이나 평가 위주임.</td></tr>
<tr><td>110</td><td><a href='https://arxiv.org/abs/2612.08790'>PhotoKoopman-ODE: Photometrically Calibrated Dual-Scale 3D Gaussian World Models for Causal Future Forecasting</a></td><td>60</td><td>7</td><td>World Model</td><td>3D Gaussian 기반 동적 장면 world model로 조작·계획용 미래 예측을 다룸.</td></tr>
<tr><td>111</td><td><a href='https://arxiv.org/abs/2612.09691'>Despa: Resolving Spatial Collapse in VLMs via Depth-Grounded Geometry</a></td><td>60</td><td>7</td><td>Embodied AI</td><td>VLM의 공간 붕괴를 depth 기반 기하로 해결해 metric 공간 추론을 개선함.</td></tr>
<tr><td>112</td><td><a href='https://arxiv.org/abs/2612.10647'>ActionCap: Robot Action Logs as Free Supervision for Motion Captioning</a></td><td>60</td><td>7</td><td>Manipulation</td><td>teleoperation 로봇 action log를 무료 감독으로 써 조작 모션 captioning을 학습함.</td></tr>
<tr><td>113</td><td><a href='https://arxiv.org/abs/2612.11086'>Temperature Guidance For Robust Reward Conditioning In Diffusion Planning</a></td><td>60</td><td>7</td><td>Diffusion Planning</td><td>diffusion planner의 reward conditioning 강건성을 temperature guidance로 개선함. planning 관련되나 오프라인 벤치마크 중심으로 보임</td></tr>
<tr><td>114</td><td><a href='https://arxiv.org/abs/2612.09639'>DEWM: Disentangling Physical Dynamics from Sensor Thresholds in Event-Based World Models for Robotic Manipulation</a></td><td>60</td><td>7</td><td>World Model</td><td>event camera world model에서 센서 임계값과 물리 동역학을 분리함. 센서 의존성을 다루는 문제 정의가 신선함</td></tr>
<tr><td>115</td><td><a href='https://arxiv.org/abs/2612.09684'>Fully autonomous long-horizon robotic in vivo surgery enabled by structural priors and embodied foundation model</a></td><td>60</td><td>7</td><td>Surgical Robot</td><td>embodied foundation model로 장기 in vivo 수술을 자율 수행함. 임팩트 크나 의료 특화임</td></tr>
<tr><td>116</td><td><a href='https://arxiv.org/abs/2612.11204'>Learn to Drive, Then Drive to Learn: Re-Querying World-Model Experts for One Closed-Loop Policy</a></td><td>60</td><td>7</td><td>Driving</td><td>world model 전문가를 재질의해 폐루프 주행 policy를 학습함. 주행 도메인임</td></tr>
<tr><td>117</td><td><a href='https://arxiv.org/abs/2612.08226'>SlipWM: A Transmission-Aware World Model for Robotic Colonoscopy</a></td><td>60</td><td>6</td><td>World Model</td><td>내시경 로봇의 숨은 transmission 상태를 반영하는 world model로 새 문제 설정을 제시함.</td></tr>
<tr><td>118</td><td><a href='https://arxiv.org/abs/2612.11062'>HOI-GPT: Agentic 4D Hand-Object Reconstruction</a></td><td>60</td><td>6</td><td>3D Vision</td><td>에이전트 방식 4D 손-물체 재구성임. 조작 데모 데이터 추출에 유용함</td></tr>
<tr><td>119</td><td><a href='https://arxiv.org/abs/2612.11458'>ACUC-FM: Anchored Contextual UtilityCalibrated Flow Matching for Multi-Agent Interactive Trajectory Prediction</a></td><td>60</td><td>6</td><td>Navigation</td><td>flow matching 기반 다중 agent 상호작용 궤적 예측으로 보행자 속 로봇 navigation에 쓰임. 구체 새로움과 실험은 초록만으로 제한적임.</td></tr>
<tr><td>120</td><td><a href='https://arxiv.org/abs/2612.08660'>SpatialNav: Revisit-Aware Spatial Exploration with Active Viewpoint Generation for Zero-Shot Object Navigation</a></td><td>58</td><td>8</td><td>Navigation</td><td>재방문 인지 탐색과 능동 viewpoint 생성으로 zero-shot object navigation을 수행함. active perception 요소가 있음</td></tr>
<tr><td>121</td><td><a href='https://arxiv.org/abs/2612.08977'>TRACE-J: Task-State Revision with Action-Conditioned Experience for Vision-and-Language Navigation</a></td><td>58</td><td>8</td><td>VLN</td><td>행동 조건부 경험으로 VLN task state를 수정함. VLM 기반 VLN 개선임</td></tr>
<tr><td>122</td><td><a href='https://arxiv.org/abs/2612.09185'>RoboMOPD: Interaction-Efficient Multi-Teacher On-Policy Distillation for Flow-Based Vision-Language-Action Models</a></td><td>58</td><td>8</td><td>VLA</td><td>다중 teacher on-policy 증류로 VLA checkpoint를 통합함. 방법 기여는 증류 적용 수준임</td></tr>
<tr><td>123</td><td><a href='https://arxiv.org/abs/2612.09895'>Ego2Multi: Zero-Shot Transfer from Human Egocentric Demonstrations to Multi-View Robot Manipulation</a></td><td>58</td><td>8</td><td>Manipulation</td><td>ego 인간 영상을 다중 시점 로봇 조작으로 zero-shot 전이함. 데이터 활용 관련임</td></tr>
<tr><td>124</td><td><a href='https://arxiv.org/abs/2612.09913'>HumanWay: Human-Centric Social Reasoning and Trajectory-Guided Planning for Zero-Shot Vision-and-Language Navigation in Dynamic Multi-Human Environments</a></td><td>58</td><td>8</td><td>VLN</td><td>다중 인간 동적 환경 VLN의 사회 추론임. 새 설정이나 zero-shot 방법임</td></tr>
<tr><td>125</td><td><a href='https://arxiv.org/abs/2612.09961'>Between Policy and Controller: Post-Training Position Correction for a Frozen VLA</a></td><td>58</td><td>8</td><td>VLA</td><td>동결 VLA와 controller 사이에 위치 보정기를 둠. 간단하나 실용 개선 수준임</td></tr>
<tr><td>126</td><td><a href='https://arxiv.org/abs/2612.09980'>RoboShadow: Benchmarking Bimanual Manipulation Policies in the Simulated Shadow of a Real Workbench</a></td><td>58</td><td>8</td><td>Benchmark</td><td>실제 작업대의 시뮬레이션 shadow로 bimanual policy를 평가함. sim-real 상관 질문이 유용함</td></tr>
<tr><td>127</td><td><a href='https://arxiv.org/abs/2612.10136'>DexFIT: Force Informed Transfer for Dexterous Manipulation using Kinematically Isomorphic Tactile Glove</a></td><td>58</td><td>8</td><td>Dexterous</td><td>운동학 동형 촉각 장갑으로 힘 정보를 전이함. 데이터 수집 하드웨어 포함임</td></tr>
<tr><td>128</td><td><a href='https://arxiv.org/abs/2612.11498'>Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World</a></td><td>58</td><td>8</td><td>Benchmark</td><td>humanoid loco-manipulation 시뮬레이션-실제 벤치마크임. 평가 인프라 기여임</td></tr>
<tr><td>129</td><td><a href='https://arxiv.org/abs/2612.09080'>FlowSeek: Flowing with Meta-Context for Landmark-Guided Active Search in Distributionally Shifted Underwater Environments</a></td><td>58</td><td>7</td><td>Navigation</td><td>수중 로봇의 분포 이동 환경 landmark 기반 능동 탐색을 다룸.</td></tr>
<tr><td>130</td><td><a href='https://arxiv.org/abs/2612.10305'>CrossSeg3D: Segment 3D Instances Online across Embodiments via Nonlinear Spatiotemporal State Estimation</a></td><td>58</td><td>7</td><td>3D Vision</td><td>다양한 embodiment에서 온라인 3D instance segmentation을 상태 추정으로 수행함.</td></tr>
<tr><td>131</td><td><a href='https://arxiv.org/abs/2612.08855'>Information Bottleneck Encoded Bidirectional Latent World Model for Predictive Control</a></td><td>58</td><td>7</td><td>World Model</td><td>정보 병목 양방향 latent world model로 예측 제어함. MBRL world model 직접 관련임</td></tr>
<tr><td>132</td><td><a href='https://arxiv.org/abs/2612.11022'>State-Assisted Guidance for Efficient Visual Reinforcement Learning</a></td><td>58</td><td>7</td><td>RL</td><td>시뮬레이터 상태 정보를 이용해 visual RL 샘플 효율을 높임. 로봇 학습에 직접 관련되나 asymmetric 방식과 차별성 제한적임</td></tr>
<tr><td>133</td><td><a href='https://arxiv.org/abs/2612.08044'>OrchardWorld-Sim: Physics-Grounded Action-Conditioned World Models for Robotic Apple Harvesting in Digital Orchards</a></td><td>58</td><td>7</td><td>World Model</td><td>사과 수확용 물리 기반 action-conditioned world model임. 응용 특화 시뮬레이터임</td></tr>
<tr><td>134</td><td><a href='https://arxiv.org/abs/2612.08560'>RoboMetriX: Benchmarking Metric-Constrained Manipulation for Vision-Language Models</a></td><td>58</td><td>7</td><td>Benchmark</td><td>VLM의 metric 제약 조작 벤치마크임. 평가 기여임</td></tr>
<tr><td>135</td><td><a href='https://arxiv.org/abs/2612.08583'>Who Moved the Robot? Humanoid Datasets Remember Their Operators</a></td><td>58</td><td>7</td><td>Humanoid Data</td><td>humanoid 데이터셋에 operator 정체성이 남음을 보임. 데이터 편향 분석으로 흥미함</td></tr>
<tr><td>136</td><td><a href='https://arxiv.org/abs/2612.08621'>DETOX: Runtime Defense for Vision-Language-Action Models under Attack</a></td><td>58</td><td>7</td><td>VLA Safety</td><td>공격받는 VLA에 대한 런타임 방어임. 안전성 관련함</td></tr>
<tr><td>137</td><td><a href='https://arxiv.org/abs/2612.08684'>Co-Retargeting Body and Motion for Modular Robots from Cross-Morphology Demonstrations</a></td><td>58</td><td>7</td><td>Modular Robot</td><td>cross-morphology demo로 모듈 로봇 구성과 동작을 공동 설계함. 새로운 문제 설정이나 실험 범위 제한적일 수 있음</td></tr>
<tr><td>138</td><td><a href='https://arxiv.org/abs/2612.08956'>LoopVLN: A Dual-Brain Harness Coupling Reasoning and VLA Execution Loops for Agentic Vision-and-Language Navigation</a></td><td>58</td><td>7</td><td>VLN</td><td>추론과 VLA 실행 루프를 결합한 agentic VLN임. 시스템 구성 중심임</td></tr>
<tr><td>139</td><td><a href='https://arxiv.org/abs/2612.09024'>PhysBridge: Learning Humanoid Skill Transitions to Target Motion States</a></td><td>58</td><td>7</td><td>Humanoid</td><td>humanoid skill 전환 모션을 임의 위상으로 학습함. 모션 제어 중심임</td></tr>
<tr><td>140</td><td><a href='https://arxiv.org/abs/2612.09437'>Hear the Contact: Retargeting Human Hand Motion and Sound to a Dexterous Robot Hand with an Acoustic World Model</a></td><td>58</td><td>7</td><td>Dexterous</td><td>음향 world model로 손 동작과 소리를 로봇 손에 retargeting함. 새로운 modality이나 niche임</td></tr>
<tr><td>141</td><td><a href='https://arxiv.org/abs/2612.10080'>PhysicalHarm: Safety Testing of Foundation Models for Robotics</a></td><td>58</td><td>7</td><td>Robot Safety</td><td>로봇 foundation model 안전 벤치마크임. 평가 인프라 중심임</td></tr>
<tr><td>142</td><td><a href='https://arxiv.org/abs/2612.10181'>MuscleMan: Safe Humanoid Whole-Body Dexterous Loco-Manipulation of Heavy Objects</a></td><td>58</td><td>7</td><td>Humanoid</td><td>무거운 물체 안전 loco-manipulation임. 제약 처리 위주의 incremental 연구임</td></tr>
<tr><td>143</td><td><a href='https://arxiv.org/abs/2612.10326'>From Editable Task Rules to Robot Videos: A Spatiotemporal Code World Model</a></td><td>58</td><td>7</td><td>World Model</td><td>편집 가능 규칙으로 로봇 영상을 만드는 code world model임. 시공간 조건을 코드로 표현함</td></tr>
<tr><td>144</td><td><a href='https://arxiv.org/abs/2612.10501'>e2RUA: Evaluating and Evolving Vision-Language Robot-Use Agents</a></td><td>58</td><td>7</td><td>Benchmark</td><td>VLM 로봇 agent 평가와 진화 프레임워크임. 평가 중심임</td></tr>
<tr><td>145</td><td><a href='https://arxiv.org/abs/2612.11634'>R-HDLO: Routing Hoses and Tubing Using Learned Predictive Dynamics for Hollow Deformable Linear Objects</a></td><td>58</td><td>7</td><td>Deformable</td><td>학습 동역학으로 중공 선형 변형체 호스를 라우팅함. 특수 대상이나 world model 활용임</td></tr>
<tr><td>146</td><td><a href='https://arxiv.org/abs/2612.08018'>Beyond the Visible: Learning Dense 4D Motion in Contact-Rich Deformable Worlds</a></td><td>58</td><td>6</td><td>3D Vision</td><td>변형체 4D 운동 예측용 대규모 시뮬레이션 벤치마크와 표면 너머 예측을 제시함.</td></tr>
<tr><td>147</td><td><a href='https://arxiv.org/abs/2612.08135'>Waypoint-2: A Separable Causal Video World Model for Real-Time Streaming on Consumer Devices</a></td><td>58</td><td>6</td><td>World Model</td><td>소비자 GPU에서 실시간 스트리밍되는 인과 video world model로 상호작용 시뮬레이션에 관련됨.</td></tr>
<tr><td>148</td><td><a href='https://arxiv.org/abs/2612.08678'>Harness4D: Closed-Loop 4D Perception, Physical Verification, and Interaction-Specific Refinement for Agentic Monocular Real2Sim</a></td><td>58</td><td>6</td><td>3D Vision</td><td>단안 영상에서 물리 검증을 거친 4D real2sim을 agentic 폐루프로 구성함.</td></tr>
<tr><td>149</td><td><a href='https://arxiv.org/abs/2612.10992'>PhysTune: Closed-Loop Physical Alignment of Autoregressive Motion Diffusion</a></td><td>58</td><td>6</td><td>RL</td><td>RL로 자기회귀 motion diffusion을 물리 tracking controller에 정렬함. 인간-물체 상호작용 관련 있음</td></tr>
<tr><td>150</td><td><a href='https://arxiv.org/abs/2612.11224'>Peekaboo: Visibility-Adaptive World-Action Models for Occlusion-Robust UAV Tracking</a></td><td>58</td><td>6</td><td>World Model</td><td>visibility 적응 world-action model로 UAV 가림 추적함. active tracking과 관련 있음</td></tr>
<tr><td>151</td><td><a href='https://arxiv.org/abs/2612.10124'>Extreme-Value Calibrated Q-Learning for Diffusion-Based Offline Reinforcement Learning</a></td><td>58</td><td>6</td><td>RL</td><td>diffusion policy 기반 offline RL에서 극값 보정 Q-learning으로 보수성을 조절함. 로봇 offline RL과 관련됨</td></tr>
<tr><td>152</td><td><a href='https://arxiv.org/abs/2612.11367'>Realistic but Not Reactive? Decomposing How Learned World Models Predict the Effects of an Agent&#x27;s Actions on Other Actors</a></td><td>58</td><td>6</td><td>World Model</td><td>learned world model이 타 행위자에 미치는 행동 효과를 반사실적으로 분해해 평가함. 평가 설계는 좋으나 주행 도메인 중심으로 보임</td></tr>
<tr><td>153</td><td><a href='https://arxiv.org/abs/2612.08233'>Jailbreaking Robot Coding Agents via Sequential Decomposition Attacks</a></td><td>58</td><td>6</td><td>Robot Safety</td><td>로봇 coding agent에 대한 sequential decomposition jailbreak임. 안전성 분석임</td></tr>
<tr><td>154</td><td><a href='https://arxiv.org/abs/2612.11416'>VLX-Decide: A System One Model for Multimodal Agents across Digital and Physical Environments</a></td><td>58</td><td>6</td><td>VLA</td><td>디지털과 물리 환경에서 후보 중 선택하는 System One 모델로 robot trajectory 선택을 포함함. 범위와 실험 근거는 초록만으로 제한적임.</td></tr>
<tr><td>155</td><td><a href='https://arxiv.org/abs/2612.08593'>LiveWorldBench: Can Frontier Agents Operate in Live and Real-time Worlds?</a></td><td>58</td><td>6</td><td>Embodied AI</td><td>세계가 기다려 주지 않는 실시간 환경에서 frontier agent를 평가하는 benchmark임. 로봇식 시간 제약을 다루나 평가 위주임.</td></tr>
<tr><td>156</td><td><a href='https://arxiv.org/abs/2612.09450'>Recover, Then Reinforce: Post-Training Distilled World Models for Long-Horizon Interaction</a></td><td>58</td><td>5</td><td>World Model</td><td>distilled world model을 장기 상호작용용으로 사후 학습하며 오류 복구를 다룸.</td></tr>
<tr><td>157</td><td><a href='https://arxiv.org/abs/2612.11463'>CausalViT: A Native Causal Vision Encoder at Million-Token Scale</a></td><td>58</td><td>5</td><td>Video</td><td>백만 token 규모 인과 비전 encoder로 상수 메모리 스트리밍 처리함. embodied 장기 관측에 유용함</td></tr>
<tr><td>158</td><td><a href='https://arxiv.org/abs/2612.10865'>Structure-from-Motion by Looping a Feedforward Transformer</a></td><td>58</td><td>4</td><td>3D Vision</td><td>feedforward transformer를 반복해 SfM refinement를 가능하게 하는 test-time 정제 아이디어임.</td></tr>
<tr><td>159</td><td><a href='https://arxiv.org/abs/2612.10313'>PAGen: Policy-Aware Agentic 3D Scene Generation for Embodied Navigation</a></td><td>56</td><td>7</td><td>Navigation</td><td>navigation policy에 맞춰 agentic 3D 장면을 생성하는 시뮬레이션 데이터 접근임.</td></tr>
<tr><td>160</td><td><a href='https://arxiv.org/abs/2612.08939'>Learning What Rewards Cannot Teach: A Ball-Conditioned Motion Prior for Humanoid Racket Sports</a></td><td>56</td><td>7</td><td>Humanoid RL</td><td>공 조건부 motion prior로 humanoid 라켓 스포츠를 학습함. 특정 과제 중심임</td></tr>
<tr><td>161</td><td><a href='https://arxiv.org/abs/2612.09232'>Swim-out-of-Sim: Precise and Robust Underwater Manipulation with Sim-to-Real Controller</a></td><td>56</td><td>7</td><td>Underwater</td><td>수중 manipulation sim-to-real 제어기임. 응용 특화이나 완성도 있음</td></tr>
<tr><td>162</td><td><a href='https://arxiv.org/abs/2612.09444'>SoundMimic: Tracking Hand Motion and Contact Sound through a Differentiable Acoustic World Model</a></td><td>56</td><td>7</td><td>Dexterous</td><td>미분 가능 음향 world model로 손 동작과 접촉음을 추적함. 위 논문과 유사하며 niche임</td></tr>
<tr><td>163</td><td><a href='https://arxiv.org/abs/2612.09601'>Physics-Aware Retargeting and Minute-Scale Motion Tracking on a Real Robot</a></td><td>56</td><td>7</td><td>Humanoid</td><td>물리 인지 retargeting과 15분 학습으로 실제 humanoid에서 모션 추적함. 효율성이 강점이나 공학적임</td></tr>
<tr><td>164</td><td><a href='https://arxiv.org/abs/2612.09664'>SParseToBody: Automated Loco-Manipulation Generation via Agentic Sparse Whole-Body Control</a></td><td>56</td><td>7</td><td>Humanoid</td><td>agentic sparse 제어로 loco-manipulation을 생성함. 흥미하나 검증 범위 불명함</td></tr>
<tr><td>165</td><td><a href='https://arxiv.org/abs/2612.09771'>Pinpointing Targets Beyond Line of Sight: Zero-Shot Wi-Fi Grounding for VLM Navigation</a></td><td>56</td><td>7</td><td>Navigation</td><td>Wi-Fi 신호로 시야 밖 목표를 zero-shot 접지함. 새로운 센서 modality 활용임</td></tr>
<tr><td>166</td><td><a href='https://arxiv.org/abs/2612.09872'>EquiModel: Gentle Object Placement through Local Equilibrium Identification</a></td><td>56</td><td>7</td><td>Manipulation</td><td>국소 평형 식별로 부드러운 물체 배치를 수행함. 특정 과제임</td></tr>
<tr><td>167</td><td><a href='https://arxiv.org/abs/2612.10060'>ActuatorTwin: Physics-Guided Actuator Modeling for Sim-to-Real Transfer and Diagnosis</a></td><td>56</td><td>7</td><td>Sim-to-Real</td><td>물리 기반 actuator 모델링으로 sim-to-real과 진단을 지원함. 실용적임</td></tr>
<tr><td>168</td><td><a href='https://arxiv.org/abs/2612.10646'>Ortho2Policy: Two-Step 3D Manipulation through Orthogonal Coarse-to-Fine Generation</a></td><td>56</td><td>7</td><td>Manipulation</td><td>직교 coarse-to-fine 생성으로 2단계 3D 조작을 수행함. 효율 개선 방법임</td></tr>
<tr><td>169</td><td><a href='https://arxiv.org/abs/2612.10984'>NavRelay: Knowing When to Switch Skills in Compositional Navigation</a></td><td>56</td><td>7</td><td>Navigation</td><td>skill 전환 시점을 판단하는 조합 내비게이션임. skill chaining 관련임</td></tr>
<tr><td>170</td><td><a href='https://arxiv.org/abs/2612.11683'>STEMFly: Enhancing UAV Vision-Language Navigation via Sensor Grounding, Temporal Diversity and Episodic Memory</a></td><td>56</td><td>7</td><td>UAV VLN</td><td>센서 접지, 시간 다양성, episodic memory로 UAV VLN을 개선함. 구성 요소 합 방식임</td></tr>
<tr><td>171</td><td><a href='https://arxiv.org/abs/2612.08858'>EgoLayout: Towards a Structured Human-Understandable Scene Representation from Egocentric Views</a></td><td>56</td><td>6</td><td>Embodied AI</td><td>egocentric에서 사람이 이해할 수 있는 구조적 장면 표현을 만들어 로봇 소통에 연결됨.</td></tr>
<tr><td>172</td><td><a href='https://arxiv.org/abs/2612.08235'>The Robot Itself as the Correction Interface: Uncertainty-Aware Motion Redirection from Brief Physical Contact</a></td><td>56</td><td>6</td><td>HRI</td><td>물리 접촉으로 로봇 동작을 수정하는 불확실성 인지 방식임. 인터페이스 중심임</td></tr>
<tr><td>173</td><td><a href='https://arxiv.org/abs/2612.08766'>Social Harness: Continual Self-Improvement for Robot Social Intelligence</a></td><td>56</td><td>6</td><td>Social Robot</td><td>실제 상호작용 실패에서 사회 지능을 지속 개선함. 실패 기반 개선이나 social 도메인임</td></tr>
<tr><td>174</td><td><a href='https://arxiv.org/abs/2612.08881'>What Do Foundation Models Know About Physics?</a></td><td>56</td><td>5</td><td>Representation</td><td>시각·촉각·오디오 foundation model의 물리 정보 표현을 평가하는 분석임.</td></tr>
<tr><td>175</td><td><a href='https://arxiv.org/abs/2612.11121'>Later-Use Memory: Attention While Watching Decides What a Streaming Video Model Keeps</a></td><td>56</td><td>5</td><td>Video</td><td>스트리밍 비디오 모델의 메모리 선택을 attention으로 결정함. robot memory와 연결됨</td></tr>
<tr><td>176</td><td><a href='https://arxiv.org/abs/2612.11319'>VidPhysOracle: Benchmarking Video World Models Against Physically Grounded Futures</a></td><td>56</td><td>5</td><td>World Model</td><td>world model의 물리 정합성을 물리 기반 미래로 평가하는 벤치마크임</td></tr>
<tr><td>177</td><td><a href='https://arxiv.org/abs/2612.10137'>The Object Is the State: A Configuration World Model for Procedural Video Understanding</a></td><td>56</td><td>4</td><td>World Model</td><td>절차 영상에서 객체 상태 configuration을 world model로 두고 실수 판정까지 다룸.</td></tr>
<tr><td>178</td><td><a href='https://arxiv.org/abs/2612.10438'>TCSC: Time-Consistent Synchronization and Completion for Bridging the Temporal Sim-to-Real Gap in Embodied Intelligence</a></td><td>55</td><td>8</td><td>Embodied AI</td><td>로봇의 센서 샘플링과 네트워크 지터로 인한 시간 불일치를 형식화하고 동기화·보간 학습으로 줄임. 실제 로봇 배포 문제를 다루나 실험 범위는 초록만으로 확인 불가함.</td></tr>
<tr><td>179</td><td><a href='https://arxiv.org/abs/2612.09613'>AeroPilot: Unifying Aerial Vision-Language Navigation through Skill Composition</a></td><td>55</td><td>7</td><td>VLN</td><td>skill 조합으로 항공 VLN을 통합함. 시스템 구성 중심임</td></tr>
<tr><td>180</td><td><a href='https://arxiv.org/abs/2612.10341'>On the Reliability of Neural Surrogates for Control: From Closed-Loop Data</a></td><td>55</td><td>6</td><td>Control</td><td>닫힌 루프 log로 학습한 neural surrogate가 새 controller 반응을 오판하는 메커니즘과 사전 진단을 다룸. offline 모델 신뢰성 관점에서 관련 있으나 제어 시스템 중심임.</td></tr>
<tr><td>181</td><td><a href='https://arxiv.org/abs/2612.08637'>TeamEgoWAM: A Joint World-Action Model for Egocentric Teams</a></td><td>55</td><td>5</td><td>World Model</td><td>egocentric 팀을 위한 다중 에이전트 world-action model을 제안함.</td></tr>
<tr><td>182</td><td><a href='https://arxiv.org/abs/2612.08809'>PanoPact: Grounding Video World Models with Panoramic Memory</a></td><td>55</td><td>5</td><td>World Model</td><td>파노라마 memory로 video world model의 미관측 영역 일관성을 확보함.</td></tr>
<tr><td>183</td><td><a href='https://arxiv.org/abs/2612.09018'>SpaDAG: Planning and Learning with Checkable Task Graphs for Spatial Reasoning</a></td><td>55</td><td>5</td><td>Embodied AI</td><td>검증 가능한 task graph로 VLM agent의 공간 추론 계획과 학습을 분리함.</td></tr>
<tr><td>184</td><td><a href='https://arxiv.org/abs/2612.08539'>GameRecon: Benchmarking and Advancing Interactive World Reconstruction through Recursive Self-Improvement</a></td><td>55</td><td>5</td><td>World Model</td><td>게임 상호작용 world 재구성 benchmark와 재귀적 자기개선 방법임. 외형과 action 동역학 복원이 world model과 닿으나 게임 환경임.</td></tr>
<tr><td>185</td><td><a href='https://arxiv.org/abs/2612.08573'>PhySpark: Physics-Aligned Post-Training for Video World Models</a></td><td>55</td><td>4</td><td>World Model</td><td>단순 이상적 물리 신호로 video world model의 물리 정합성을 post-training함.</td></tr>
<tr><td>186</td><td><a href='https://arxiv.org/abs/2612.09260'>Upshot: Measuring and Repairing Action Consequences in Game World Models</a></td><td>55</td><td>4</td><td>World Model</td><td>game world model의 행동 결과 반영 부족을 측정하고 복구하는 문제 설정이 새로움.</td></tr>
<tr><td>187</td><td><a href='https://arxiv.org/abs/2612.08451'>EffiMem: Efficient Multimodal Agent Memory through Joint Fidelity and Cache Optimization</a></td><td>55</td><td>4</td><td>Multimodal</td><td>multimodal agent의 시각 기억을 fidelity와 KV cache를 함께 최적화해 줄임. 장기 의사결정 기억 효율이라 관련 있으나 agent 일반임.</td></tr>
<tr><td>188</td><td><a href='https://arxiv.org/abs/2612.09750'>Equip, Don&#x27;t Replace: Query-Time Memory Organisation with Retrieval as a Tool</a></td><td>55</td><td>4</td><td>Multimodal</td><td>장기 사진·영상·이메일 기억에서 질의 시점에 사건 단위로 기억을 조직하는 agent임. robot memory 관점과 닿으나 개인 비서 영역임.</td></tr>
<tr><td>189</td><td><a href='https://arxiv.org/abs/2612.10094'>Learning to Intervene: Execution-Grounded Policies for Counterfactual Traffic Video Editing</a></td><td>55</td><td>3</td><td>World Model</td><td>개입에 따른 교통 반응을 실행 기반 policy로 만드는 counterfactual video 편집임.</td></tr>
<tr><td>190</td><td><a href='https://arxiv.org/abs/2612.10107'>Branch Where It Matters: Counterfactual Value-Guided Search for Language Model Reasoning</a></td><td>55</td><td>2</td><td>NLP</td><td>counterfactual value로 분기 지점을 고르는 inference-time search임. 우선 주제와 맞으나 언어 추론 한정임.</td></tr>
<tr><td>191</td><td><a href='https://arxiv.org/abs/2612.09383'>Closing the Replay-Policy Loop: Adaptive Replay Curriculum and Future-Guided Policy Optimization for Online Goal-Conditioned Reinforcement Learning</a></td><td>54</td><td>6</td><td>RL</td><td>goal-conditioned RL의 replay curriculum과 future-guided 정책 최적화임. long-horizon sparse reward 관련됨</td></tr>
<tr><td>192</td><td><a href='https://arxiv.org/abs/2612.08611'>Vision-Based Punch Evasion and Rapid Stance Recovery for Humanoid Boxing Defense</a></td><td>52</td><td>7</td><td>Humanoid</td><td>시각 기반 humanoid 펀치 회피 및 자세 복구임. 특수 과제 중심임</td></tr>
<tr><td>193</td><td><a href='https://arxiv.org/abs/2612.08960'>ReLimb: Recovering Locomotion After Limb Loss with One Policy on a Wheel-Legged Robot</a></td><td>52</td><td>7</td><td>Locomotion</td><td>사지 손실 후 단일 policy로 이동을 복구함. failure recovery 요소가 있으나 특수 로봇임</td></tr>
<tr><td>194</td><td><a href='https://arxiv.org/abs/2612.10030'>NeuroSafeNav: Scene-Adaptive Neuro-Symbolic Navigation with Cascade Caching and Spatial Memory</a></td><td>52</td><td>7</td><td>Navigation</td><td>neuro-symbolic cascade caching 안전 내비게이션임. 시스템 설계 성격임</td></tr>
<tr><td>195</td><td><a href='https://arxiv.org/abs/2612.11178'>C3-LoRM: Unified Multi-Skill Locomotion Control for Wheel-Legged Robots via Contrastive Command-Conditioned Low-Rank Modulation</a></td><td>52</td><td>7</td><td>Locomotion</td><td>대비 조건 LoRA로 휠-다리 로봇 다중 skill을 통합함. 로코모션 중심임</td></tr>
<tr><td>196</td><td><a href='https://arxiv.org/abs/2612.11355'>Learning Natural Humanoid Locomotion across Morphologies: From Whole-Body Walking to Perceptive Stair Traversal</a></td><td>52</td><td>7</td><td>Locomotion</td><td>형태별 자연스러운 humanoid 보행과 계단 주행 학습임. 로코모션 incremental 연구임</td></tr>
<tr><td>197</td><td><a href='https://arxiv.org/abs/2612.08218'>EgoHome: Benchmarking Fine-Grained Egocentric Annotations across Temporal Granularities</a></td><td>52</td><td>6</td><td>Embodied AI</td><td>로봇 학습용 egocentric 영상의 세밀한 주석 벤치마크로 VLA·world model 데이터와 관련됨.</td></tr>
<tr><td>198</td><td><a href='https://arxiv.org/abs/2612.09356'>STAROcc: Structural Semantic Attraction-Resistant Modeling for Indoor Open-Vocabulary Occupancy Prediction</a></td><td>52</td><td>6</td><td>3D Vision</td><td>실내 open-vocab occupancy로 로봇 이동 가능 공간과 의미 지각에 연결됨.</td></tr>
<tr><td>199</td><td><a href='https://arxiv.org/abs/2612.08063'>TACT: Tracking Asking Cost over Time for Personalized Clarification in Human-Robot Interaction</a></td><td>52</td><td>6</td><td>HRI</td><td>사용자 시점별 질문 비용을 추적하는 개인화 clarification임. 지시 모호성 처리 관련임</td></tr>
<tr><td>200</td><td><a href='https://arxiv.org/abs/2612.09568'>Self-Regulated Online Adaptation for End-to-End Driving</a></td><td>52</td><td>6</td><td>Driving</td><td>end-to-end 주행의 자기조절 온라인 적응임. 주행 도메인임</td></tr>
<tr><td>201</td><td><a href='https://arxiv.org/abs/2612.10003'>FEEL: Embodied Energetic Perception in Unstructured Flows via Expectation Mismatch</a></td><td>52</td><td>6</td><td>Perception</td><td>수영 로봇이 기대 불일치로 흐름 에너지를 감지함. 특수 도메인이나 아이디어는 참신함</td></tr>
<tr><td>202</td><td><a href='https://arxiv.org/abs/2612.08155'>CS:WM: A Coactive Code World Model for Multi-Agent Environments</a></td><td>52</td><td>5</td><td>World Model</td><td>다중 에이전트 환경을 위한 코드 기반 world model로 동역학과 관측을 분리함.</td></tr>
<tr><td>203</td><td><a href='https://arxiv.org/abs/2612.08657'>OVGGT++: Stable KV-Cache Retention for Constant-Cost Streaming Visual Geometry</a></td><td>52</td><td>5</td><td>3D Vision</td><td>스트리밍 기하 모델의 KV-cache 유지로 일정 비용 온라인 재구성을 달성함.</td></tr>
<tr><td>204</td><td><a href='https://arxiv.org/abs/2612.09069'>HeteroPhys: Heterogeneous Physical Property Identification from Videos</a></td><td>52</td><td>5</td><td>Video</td><td>영상에서 공간적으로 불균질한 물성 필드를 복원해 동역학 예측에 연결됨.</td></tr>
<tr><td>205</td><td><a href='https://arxiv.org/abs/2612.09386'>EgoMax3D: Evidence-Guided Correction of High-Uncertainty Joints for Egocentric Full-Body 3D Reconstruction</a></td><td>52</td><td>5</td><td>3D Vision</td><td>로봇 학습용 egocentric 전신 3D 복원에서 불확실 관절을 보정함.</td></tr>
<tr><td>206</td><td><a href='https://arxiv.org/abs/2612.09495'>From Unified Scene Tokens to Adaptive Gaussians for Compact 3D Reconstruction and Understanding</a></td><td>52</td><td>5</td><td>3D Vision</td><td>feed-forward 재구성과 이해를 위한 compact adaptive Gaussian 표현을 제안함.</td></tr>
<tr><td>207</td><td><a href='https://arxiv.org/abs/2612.09524'>ParS3R: Feed-Forward Part-Aware Hierarchical Semantic 3D Scene Reconstruction</a></td><td>52</td><td>5</td><td>3D Vision</td><td>feed-forward 부위 인식 계층 semantic 3D 재구성으로 객체-부위 표현에 연결됨.</td></tr>
<tr><td>208</td><td><a href='https://arxiv.org/abs/2612.10935'>ManyUp: Multi-View Any Feature Upsampling</a></td><td>52</td><td>5</td><td>3D Vision</td><td>multi-view feature upsampling과 3D 일관성 집계임. 3D 장면 이해에 유용함</td></tr>
<tr><td>209</td><td><a href='https://arxiv.org/abs/2612.11034'>VibeShaping: Visual-Physical 3D Scene Reconstruction from a Single Image</a></td><td>52</td><td>5</td><td>3D Vision</td><td>단일 이미지에서 시각 및 물리 타당 장면 재구성임. sim 자산 생성에 활용 가능함</td></tr>
<tr><td>210</td><td><a href='https://arxiv.org/abs/2612.11122'>AcePlayer: A Generalist 3D Game Player via Action-Conditioned Embedding Prediction of Scene Dynamics</a></td><td>52</td><td>5</td><td>Embodied AI</td><td>행동 조건 scene dynamics embedding 예측 기반 3D 게임 에이전트임. embodied 정책 학습과 연결됨</td></tr>
<tr><td>211</td><td><a href='https://arxiv.org/abs/2612.10763'>Online Conformal Shielding: Safe Adaptation under Coupled Distribution Shifts</a></td><td>52</td><td>5</td><td>Safe RL</td><td>온라인 적응 중 conformal 기반 안전 shielding을 제안함. 로봇 안전 제어에 연결되나 실험 범위 불명확함</td></tr>
<tr><td>212</td><td><a href='https://arxiv.org/abs/2612.08479'>World-P$^3$: Plan, Place, and Prompt for Entity-Consistent World Video Generation</a></td><td>52</td><td>4</td><td>World Model</td><td>카메라 복귀 시 개체 일관성을 유지하는 world video 생성 프레임워크임.</td></tr>
<tr><td>213</td><td><a href='https://arxiv.org/abs/2612.09192'>Out of Sight, Out of Place: Colour Survives Occlusion in Video-Language Models, Location Does Not</a></td><td>52</td><td>4</td><td>Video</td><td>가려진 객체의 색은 유지하나 위치는 잃는 VLM의 occlusion 기억 한계를 보이는 분석임.</td></tr>
<tr><td>214</td><td><a href='https://arxiv.org/abs/2612.09618'>Worlds at Anchor: Consistent Multi-Agent World Generation with 3D Anchors</a></td><td>52</td><td>4</td><td>World Model</td><td>3D anchor로 다중 에이전트 world 생성의 장면 일관성을 유지함.</td></tr>
<tr><td>215</td><td><a href='https://arxiv.org/abs/2612.10183'>Evaluating Physics Evolution Ability of World Models: Benchmark, Criteria, and Rectification</a></td><td>52</td><td>4</td><td>World Model</td><td>world model의 물리 진화 능력을 평가하는 벤치마크, 기준, 보정을 제시함.</td></tr>
<tr><td>216</td><td><a href='https://arxiv.org/abs/2612.10366'>SemWM: Data-Efficient Streaming World Models with Semantic Action Priors</a></td><td>52</td><td>4</td><td>World Model</td><td>semantic action prior로 적은 데이터의 streaming world model을 구축함.</td></tr>
<tr><td>217</td><td><a href='https://arxiv.org/abs/2612.11311'>Motion Prior Conditioning for Visual Trajectory Forecasting</a></td><td>52</td><td>4</td><td>Video</td><td>motion prior 조건 sparse trajectory 예측임. 동역학 예측에 관련 있음</td></tr>
<tr><td>218</td><td><a href='https://arxiv.org/abs/2612.11602'>MIRAGE: Unlocking Proactive Video Understanding from Image Streams</a></td><td>52</td><td>4</td><td>Video</td><td>이미지 스트림에서 proactive 이해와 메모리 효율임. 비서형 embodied 응용과 연결됨</td></tr>
<tr><td>219</td><td><a href='https://arxiv.org/abs/2612.11717'>PointSplatV2: Query-Based Feed-Forward 4D Gaussian Reconstruction</a></td><td>52</td><td>4</td><td>3D Vision</td><td>query 기반 feed-forward 4D Gaussian 재구성임. 동적 장면 표현에 관련됨</td></tr>
<tr><td>220</td><td><a href='https://arxiv.org/abs/2612.08816'>Motion Streaming Needs Less History: A Future-Driven Model for Real-Time Responsive Human Motion and Interaction Generation</a></td><td>52</td><td>4</td><td>Video</td><td>motion streaming을 미래 중심으로 생성해 반응성과 품질을 맞춤. 인간 동작 생성이라 로봇과 간접 연결임.</td></tr>
<tr><td>221</td><td><a href='https://arxiv.org/abs/2612.08961'>Prompt, Prove, Patch: The Neuro-Symbolic Loop for General Policy Synthesis</a></td><td>52</td><td>4</td><td>Planning</td><td>LLM 제안과 증명·수리 loop로 일반 policy를 합성하는 neuro-symbolic planning임. 훈련 과제 수동 구성을 줄이나 고전 planning 영역임.</td></tr>
<tr><td>222</td><td><a href='https://arxiv.org/abs/2612.10382'>Counterfactual Reward Learning for Autonomous Driving</a></td><td>52</td><td>3</td><td>RL</td><td>주행 영상에서 counterfactual reward를 학습하는 평가 접근임.</td></tr>
<tr><td>223</td><td><a href='https://arxiv.org/abs/2612.09388'>Do LLM Agents Know When They Will Fail? Probing Trajectory-Level Outcome Signals in Interactive Decision-Making</a></td><td>52</td><td>3</td><td>Embodied AI</td><td>LLM 에이전트가 궤적 실패를 내부 표현으로 아는지 probing함. failure prediction 주제와 연결됨</td></tr>
<tr><td>224</td><td><a href='https://arxiv.org/abs/2612.10285'>Strategy of Inquiry: Operationalizing Discourse Theory for Learning to Ask</a></td><td>52</td><td>3</td><td>Embodied AI</td><td>정보가 부족한 과제에서 질문하는 법을 담론 이론으로 학습함. 능동적 정보 수집 관점은 있으나 텍스트 agent 한정임.</td></tr>
<tr><td>225</td><td><a href='https://arxiv.org/abs/2612.08999'>The Idea Gap: Why Open LLM Agents Fail New Environments</a></td><td>52</td><td>3</td><td>Embodied AI</td><td>ARC-AGI-3에서 agent 실패를 분석해 부족한 것이 idea임을 보임. 새 환경 일반화 진단 관점은 있으나 LLM agent 한정임.</td></tr>
<tr><td>226</td><td><a href='https://arxiv.org/abs/2612.09085'>LifeTrail: Benchmarking Multimodal Memory, Personalization, and Proactive Assistance over Long-Horizon Real-World Life Traces</a></td><td>52</td><td>3</td><td>Multimodal</td><td>장기 실생활 trace 기반 multimodal 기억·개인화 benchmark임. 기억 관점은 닿으나 평가 위주이고 비로봇임.</td></tr>
<tr><td>227</td><td><a href='https://arxiv.org/abs/2612.11614'>When Knowledge Goes Stale: Evaluating and Repairing Externalized Knowledge in GUI Agents under Environment Drift</a></td><td>52</td><td>3</td><td>Embodied AI</td><td>환경 변화로 외부화된 지식이 낡는 문제를 GUI agent에서 평가·수리함. 기억 갱신 관점은 있으나 웹 agent 한정임.</td></tr>
<tr><td>228</td><td><a href='https://arxiv.org/abs/2612.08663'>One Look Is All You Need: Robot Manipulation Without Memorization, 93.8% on LIBERO-PRO</a></td><td>50</td><td>7</td><td>Manipulation</td><td>LIBERO-PRO 93.8% 주장임. 벤치마크 점수 개선 성격이 강하고 암기 없는 방식의 일반성은 확인 필요함</td></tr>
<tr><td>229</td><td><a href='https://arxiv.org/abs/2612.08058'>Ukemi-SafeFall: An Ukemi-inspired Injury-Aware Falling and Recovery</a></td><td>50</td><td>6</td><td>Humanoid</td><td>낙법에서 영감을 받은 humanoid 낙상 피해 감소 및 복구임. failure recovery 관련됨</td></tr>
<tr><td>230</td><td><a href='https://arxiv.org/abs/2612.08572'>LuBan: Learned-Dynamics Unrolled Backpropagation with Adversarial Natural-Gait Priors for Quadruped Locomotion</a></td><td>50</td><td>6</td><td>Locomotion</td><td>learned dynamics 역전파와 자연 보행 prior로 사족 보행을 학습함. locomotion 중심임</td></tr>
<tr><td>231</td><td><a href='https://arxiv.org/abs/2612.09071'>Ensemble World Models for Multi-Agent Reinforcement Learning in Cooperative Robotics</a></td><td>50</td><td>6</td><td>MARL</td><td>협력 humanoid 운반에 ensemble world model을 씀. 특수 응용임</td></tr>
<tr><td>232</td><td><a href='https://arxiv.org/abs/2612.09755'>CityLoop: Sandbox for Tool-Grounded Urban Navigation</a></td><td>50</td><td>6</td><td>Navigation</td><td>도구 기반 도시 내비게이션 샌드박스임. 벤치마크 환경임</td></tr>
<tr><td>233</td><td><a href='https://arxiv.org/abs/2612.10335'>A Contact-Force-Informed Benchmark for Manipulation Relationship Detection in Cluttered Tabletop Scenes</a></td><td>50</td><td>6</td><td>Benchmark</td><td>접촉력 기반 조작 관계 탐지 벤치마크임. 데이터셋 중심임</td></tr>
<tr><td>234</td><td><a href='https://arxiv.org/abs/2612.08437'>GEC: Graph-Guided Evidence Chain for Zero-Shot 3D Understanding</a></td><td>50</td><td>5</td><td>3D Vision</td><td>scene graph 기반 증거 체인으로 zero-shot 3D 이해와 공간 관계를 다룸.</td></tr>
<tr><td>235</td><td><a href='https://arxiv.org/abs/2612.08693'>Rigging Verified Rigid Units via Latent Motion-Grounded Kinematics for Single-Image Articulated Object Generation</a></td><td>50</td><td>5</td><td>3D Vision</td><td>단일 이미지에서 kinematic 관계를 갖는 articulated 객체를 생성함.</td></tr>
<tr><td>236</td><td><a href='https://arxiv.org/abs/2612.10413'>SuperArt: Articulated Object Decomposition with Consistent Superquadrics</a></td><td>50</td><td>5</td><td>3D Vision</td><td>superquadric으로 articulated 객체를 분해하는 표현임.</td></tr>
<tr><td>237</td><td><a href='https://arxiv.org/abs/2612.11021'>MonoManiac: A Discriminative Method for Flying-Pixel-Free Monocular Metric Geometry Estimation Without Compromising Surface Smoothness</a></td><td>50</td><td>5</td><td>3D Vision</td><td>flying pixel 없는 판별식 metric depth 추정으로 문제 재정식화함. 로봇 인지에 유용함</td></tr>
<tr><td>238</td><td><a href='https://arxiv.org/abs/2612.10961'>GUAVA: GUiding Adaptation to Virtually Any Modality</a></td><td>50</td><td>5</td><td>Multimodal</td><td>새 modality로 foundation model을 적응시키는 방법임. 물리 센서 modality 확장 가능성이 있음</td></tr>
<tr><td>239</td><td><a href='https://arxiv.org/abs/2612.11115'>SceneFabric: Compiling Language into Executable Dynamic Scenes</a></td><td>50</td><td>5</td><td>Embodied AI</td><td>자연어를 실행 가능한 동적 장면으로 compile함. 시뮬레이션·embodied 환경 생성에 쓸 수 있으나 로봇 직접 검증은 불확실함.</td></tr>
<tr><td>240</td><td><a href='https://arxiv.org/abs/2612.08147'>From Carrot to Soup: Tracing Ingredients Across Long Procedural Videos</a></td><td>50</td><td>4</td><td>Video</td><td>긴 요리 영상에서 재료의 위치와 상태를 추적하는 절차 이해 과제임.</td></tr>
<tr><td>241</td><td><a href='https://arxiv.org/abs/2612.08518'>EverWorld: Explore, Interact, and Revisit a Persistent World in Long-Horizon Video Generation</a></td><td>50</td><td>4</td><td>World Model</td><td>장기 video 생성에서 지속되는 세계 상태와 재방문 일관성을 다룸.</td></tr>
<tr><td>242</td><td><a href='https://arxiv.org/abs/2612.09752'>Sparse Scene Encoding with Foveated View Set Transformers</a></td><td>50</td><td>4</td><td>Representation</td><td>foveated view set transformer로 공간 정보를 보존하는 희소 장면 인코딩을 제안함.</td></tr>
<tr><td>243</td><td><a href='https://arxiv.org/abs/2612.10095'>Catching and Repairing Parallax Blindness in Feed-Forward 3D Reconstruction</a></td><td>50</td><td>4</td><td>3D Vision</td><td>feed-forward 3D 재구성이 parallax보다 prior를 따르는 문제를 진단하고 보정함.</td></tr>
<tr><td>244</td><td><a href='https://arxiv.org/abs/2612.11273'>MVC-EM: Adapting Semantic Segmentation for Multi-View Consistency via LiDAR Geometry and Cross-View Self-Training</a></td><td>50</td><td>4</td><td>3D Vision</td><td>LiDAR geometry로 DINO류 multi-view 일관성 적응함. 의미 지도에 유용함</td></tr>
<tr><td>245</td><td><a href='https://arxiv.org/abs/2612.11472'>Suppressed Visual Representations Resurge via Knowledge Internalization in Multimodal Reinforcement Learning</a></td><td>50</td><td>4</td><td>RL</td><td>멀티모달 RL에서 시각 표현 억제 문제를 지식 내재화로 완화함</td></tr>
<tr><td>246</td><td><a href='https://arxiv.org/abs/2612.11598'>EgoIDK: Benchmarking Abstention under Missing Visual Evidence in Egocentric Videos</a></td><td>50</td><td>4</td><td>Video</td><td>egocentric 영상에서 증거 부재 시 abstention 벤치마크임. 신뢰성 측면에서 의미 있음</td></tr>
<tr><td>247</td><td><a href='https://arxiv.org/abs/2612.11709'>WorldGround3D: Any-Prompt Monocular 3D Grounding in the Wild</a></td><td>50</td><td>4</td><td>3D Vision</td><td>any-prompt 단일 뷰 3D grounding임. 로봇 객체 지정에 유용함</td></tr>
<tr><td>248</td><td><a href='https://arxiv.org/abs/2612.10972'>CoSR: Memory-Efficient FP8 Training for Multitask Reinforcement Learning</a></td><td>50</td><td>4</td><td>RL</td><td>멀티태스크 RL critic용 FP8 학습 메모리 절감임. 효율 공학 성격이 강함</td></tr>
<tr><td>249</td><td><a href='https://arxiv.org/abs/2612.08570'>Learning to imagine the engagement: a world model for planning asset defense under partial observability</a></td><td>50</td><td>4</td><td>World Model</td><td>부분 관측 하 방어 계획용 world model로 상상 기반 계획 틀임. 특수 시뮬레이션 영역임.</td></tr>
<tr><td>250</td><td><a href='https://arxiv.org/abs/2612.08894'>Learning Structurally Terminating Indexical Policies with LLMs</a></td><td>50</td><td>4</td><td>Planning</td><td>LLM으로 종료가 보장되는 indexical policy를 학습하는 generalized planning임. 장기 계획과 닿으나 고전 planning 영역임.</td></tr>
<tr><td>251</td><td><a href='https://arxiv.org/abs/2612.10888'>ProxyEditor: Learning Task-Agnostic Video Editing via Edit-Local Executable 3D Proxies</a></td><td>50</td><td>3</td><td>Video</td><td>3D proxy로 계획과 픽셀 합성을 분리한 비디오 편집임. 로봇 연결은 약함</td></tr>
<tr><td>252</td><td><a href='https://arxiv.org/abs/2612.11521'>Can AI Do Visually Grounded Scientific Reasoning in Counterfactual Worlds?</a></td><td>50</td><td>3</td><td>Multimodal</td><td>반사실 세계에서 시각 기반 과학 추론을 평가함. counterfactual 주제와 약하게 연결됨</td></tr>
<tr><td>253</td><td><a href='https://arxiv.org/abs/2612.08291'>When to Write, Revise, and Retire: Asset Lifecycle Management for LLM Agents</a></td><td>50</td><td>3</td><td>Embodied AI</td><td>agent 경험을 tool·skill 자산으로 저장·수정·폐기하는 수명 주기 관리임. robot memory와 개념상 닿으나 LLM agent 한정임.</td></tr>
<tr><td>254</td><td><a href='https://arxiv.org/abs/2612.08648'>Retry, Repeat or Quit: What Small Local Agents Do After a Tool Call Fails</a></td><td>50</td><td>3</td><td>Embodied AI</td><td>도구 호출 실패 후 소형 agent의 retry·repeat·quit 행동을 분석함. failure recovery 관점은 있으나 LLM agent 한정이고 분석 위주임.</td></tr>
<tr><td>255</td><td><a href='https://arxiv.org/abs/2612.11310'>Decompile to Learn: Self-Improving 3D Agents via Skill Distillation from Long-Horizon Trajectories</a></td><td>50</td><td>3</td><td>3D Vision</td><td>장기 trajectory decompile로 3D 모델링 agent가 skill을 증류하며 자기개선함. 3D 프로그램 합성이나 로봇은 간접임.</td></tr>
<tr><td>256</td><td><a href='https://arxiv.org/abs/2612.11599'>Beyond Error Detection: Uncertainty Reveals Repairability at Tool-Selection Boundaries</a></td><td>50</td><td>3</td><td>NLP</td><td>도구 선택 경계에서 불확실성이 수리 가능성을 드러냄을 보임. failure와 recovery 관점은 있으나 LLM agent 한정임.</td></tr>
<tr><td>257</td><td><a href='https://arxiv.org/abs/2612.10089'>Learning from Failed Branches for Conflict-Driven Test-Time Reasoning</a></td><td>50</td><td>2</td><td>NLP</td><td>실패한 branch를 conflict로 기록해 test-time 추론 탐색에서 재탐색을 막는 training-free 방법임. failure 활용 관점은 있으나 LLM 추론 한정임.</td></tr>
<tr><td>258</td><td><a href='https://arxiv.org/abs/2612.11030'>Remembering Is Not Being Right: Long-Horizon Agents Hold State but Do Not Check It</a></td><td>50</td><td>2</td><td>NLP</td><td>장기 agent가 state를 보유하나 검증하지 않음을 보인 분석임. robot memory와 개념상 닿으나 언어 agent 한정임.</td></tr>
<tr><td>259</td><td><a href='https://arxiv.org/abs/2612.08251'>Off-Policy Hindsight Distillation</a></td><td>50</td><td>2</td><td>RL</td><td>outcome reward의 희소성을 off-policy hindsight 증류로 보완함. 장기 multi-turn RL 신호 관점은 있으나 LLM agent 한정임.</td></tr>
<tr><td>260</td><td><a href='https://arxiv.org/abs/2612.09309'>All Strong Chess AIs Are Alike: Evidence for the Platonic Representation Hypothesis</a></td><td>50</td><td>2</td><td>LG</td><td>강한 체스 AI들의 표현이 수렴함을 보여 Platonic Representation 가설을 검증함. 표현 분석 흥미로우나 로봇과는 간접적임.</td></tr>
<tr><td>261</td><td><a href='https://arxiv.org/abs/2612.08289'>SPM: Surgical Plasticity Maintenance for Lifelong Reinforcement Learning in Big-World Environments</a></td><td>48</td><td>6</td><td>RL</td><td>평생 RL에서 plasticity 손실을 선택적으로 유지함. 지속 학습 RL과 관련됨</td></tr>
<tr><td>262</td><td><a href='https://arxiv.org/abs/2612.08034'>ERIBench: A Comprehensive Benchmark for Embodied Reference Interaction in Human-Robot Scenarios</a></td><td>48</td><td>6</td><td>Embodied AI</td><td>human-robot 지시 참조 상호작용 MLLM 벤치마크임. 평가 중심 기여임</td></tr>
<tr><td>263</td><td><a href='https://arxiv.org/abs/2612.08048'>Learning Virtual Passive Dynamic Walking Using the Kneed Walker Model for Guiding Policies</a></td><td>48</td><td>6</td><td>Locomotion</td><td>kneed walker 수동 보행을 가이드로 이족 보행 policy를 학습함. locomotion 중심임</td></tr>
<tr><td>264</td><td><a href='https://arxiv.org/abs/2612.10264'>Keep the Geometry, Update the Certificate: Recoverable Free-Space Mapping under Relative Pose Uncertainty</a></td><td>48</td><td>6</td><td>Mapping</td><td>자세 불확실성 하의 복구 가능한 free-space mapping임. 이론적 안전 보장이나 SLAM 영역임</td></tr>
<tr><td>265</td><td><a href='https://arxiv.org/abs/2612.10577'>StructRecon: Robust Prior-Guided Neural Mapping under Trajectory-Constrained Degraded Geometry</a></td><td>48</td><td>6</td><td>Mapping</td><td>prior 유도 neural mapping임. 열화 기하 처리 방식임</td></tr>
<tr><td>266</td><td><a href='https://arxiv.org/abs/2612.11650'>From Words to Rows: Prompt-Conditioned Real-Time Semantic Mapping for Agricultural Robots</a></td><td>48</td><td>6</td><td>Semantic Mapping</td><td>프롬프트 조건 실시간 농업 semantic mapping임. 응용 특화임</td></tr>
<tr><td>267</td><td><a href='https://arxiv.org/abs/2612.11255'>RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations</a></td><td>48</td><td>5</td><td>3D Vision</td><td>flow prior와 planar Gaussian을 쓴 RGB SLAM임. SLAM 개선 수준임</td></tr>
<tr><td>268</td><td><a href='https://arxiv.org/abs/2612.09161'>Agent-Controlled Visual Memory for Video Generation</a></td><td>48</td><td>4</td><td>Video</td><td>agent가 시각 memory를 제어해 장기 video 생성을 계획하는 구조임.</td></tr>
<tr><td>269</td><td><a href='https://arxiv.org/abs/2612.09874'>3D Consistency Tokens: Explicit Geometric Anchors for Feedforward 3D Gaussian Splatting</a></td><td>48</td><td>4</td><td>3D Vision</td><td>feed-forward 3DGS에 명시적 기하 앵커 토큰을 도입함.</td></tr>
<tr><td>270</td><td><a href='https://arxiv.org/abs/2612.09978'>GenComplete: Scan Completion with Generative Shape Priors</a></td><td>48</td><td>4</td><td>3D Vision</td><td>생성 shape prior로 실내 스캔의 미관측 공간을 완성함.</td></tr>
<tr><td>271</td><td><a href='https://arxiv.org/abs/2612.10215'>T-LRM: teporal-aware LRM for multi-view dynamic scene reconstruction</a></td><td>48</td><td>4</td><td>3D Vision</td><td>다중 뷰 동적 장면 재구성용 시간 인식 LRM임.</td></tr>
<tr><td>272</td><td><a href='https://arxiv.org/abs/2612.10398'>VSurf: Feed-forward Visual Surface Learning with Structured Scene States</a></td><td>48</td><td>4</td><td>3D Vision</td><td>구조화된 장면 상태로 feed-forward 표면 복원을 수행함.</td></tr>
<tr><td>273</td><td><a href='https://arxiv.org/abs/2612.10626'>MemWin: Training-Free Online Inference for Feed-Forward 4D Models on Long Videos, and What Benchmarks Miss</a></td><td>48</td><td>4</td><td>3D Vision</td><td>feed-forward 4D 모델을 긴 영상에 training-free로 확장하고 벤치마크 한계를 짚음.</td></tr>
<tr><td>274</td><td><a href='https://arxiv.org/abs/2612.10796'>UniScene: A Unified Generative Scene Model for Jointly Predicting Appearance, Geometry, and Semantics from Sparse Views</a></td><td>48</td><td>4</td><td>3D Vision</td><td>희소 뷰에서 외형·기하·의미를 공유 latent로 생성하는 통합 장면 모델임.</td></tr>
<tr><td>275</td><td><a href='https://arxiv.org/abs/2612.11495'>Decomposing Language Priors and Visual Contributions in 3DQA: Where Do Answers Come From?</a></td><td>48</td><td>4</td><td>Embodied AI</td><td>3DQA에서 언어 prior 대 시각 기여 분해 분석임. 공간 추론 평가 통찰 있음</td></tr>
<tr><td>276</td><td><a href='https://arxiv.org/abs/2612.08398'>Small Vision-Language Models See More Than They Say: Label-Free Self-Teaching from Their Own Attention</a></td><td>48</td><td>3</td><td>Multimodal</td><td>소형 VLM의 attention으로 라벨 없이 공간 추론을 self-teaching하는 아이디어임.</td></tr>
<tr><td>277</td><td><a href='https://arxiv.org/abs/2612.10531'>Decide Motion Before Pixels: Planning Object Motion for Image-to-Video Generation</a></td><td>48</td><td>3</td><td>Video</td><td>픽셀 전에 물체 운동을 계획해 I2V의 물리적 운동 오류를 줄임.</td></tr>
<tr><td>278</td><td><a href='https://arxiv.org/abs/2612.09746'>Generalizable Physics Simulation through Compositional Energy Minimization</a></td><td>48</td><td>3</td><td>LG</td><td>compositional energy minimization으로 일반화 가능한 물리 시뮬레이션 학습함</td></tr>
<tr><td>279</td><td><a href='https://arxiv.org/abs/2612.10857'>Proximal Actor-Critic</a></td><td>48</td><td>3</td><td>RL</td><td>LLM RL용 critic 기반 credit assignment 개선임. RL 일반 방법론이나 로봇 검증 없음</td></tr>
<tr><td>280</td><td><a href='https://arxiv.org/abs/2612.10897'>From Global to Dense Representational Convergence: Shared Semantic Geometry Simplifies Vision-Language Connection</a></td><td>48</td><td>2</td><td>Multimodal</td><td>dense patch 수준 vision-language 표현 수렴 분석임. 표현 학습 통찰은 있으나 로봇 연결 약함</td></tr>
<tr><td>281</td><td><a href='https://arxiv.org/abs/2612.09352'>B-Skill: Training an LLM to Generate Agent Skills Through Bayesian Updating</a></td><td>48</td><td>2</td><td>NLP</td><td>모델별 skill을 Bayesian 갱신으로 생성하도록 LLM을 학습함. agent skill 재사용 관점은 있으나 텍스트 agent 한정임.</td></tr>
<tr><td>282</td><td><a href='https://arxiv.org/abs/2612.10320'>Different Strokes for Different Folks: Memory Transformation Routing for LLM Agents</a></td><td>48</td><td>2</td><td>NLP</td><td>LLM agent 기억을 변환 방식별로 routing함. robot memory와 개념상 닿으나 대화 agent 한정임.</td></tr>
<tr><td>283</td><td><a href='https://arxiv.org/abs/2612.10794'>When Do Agents Go Wrong: A Failure-Centric Evaluation of Agentic Systems</a></td><td>48</td><td>2</td><td>NLP</td><td>agent 실패를 중심으로 평가하는 틀임. failure diagnosis 관점은 있으나 LLM agent 한정이고 평가 위주임.</td></tr>
<tr><td>284</td><td><a href='https://arxiv.org/abs/2612.08883'>From Refined Skills to Better Agents: Rewarding Skill Adherence</a></td><td>48</td><td>2</td><td>NLP</td><td>agent가 skill을 따르는 정도를 보상으로 학습함. skill 활용 관점은 있으나 언어·시각 agent 한정임.</td></tr>
<tr><td>285</td><td><a href='https://arxiv.org/abs/2612.09456'>HiSAR: Hierarchical Patient State-Action Representations for Efficient EHR World Modeling</a></td><td>48</td><td>2</td><td>World Model</td><td>EHR용 계층 상태-행동 표현 world model임. world model 구조는 흥미로우나 의료 영역임.</td></tr>
<tr><td>286</td><td><a href='https://arxiv.org/abs/2612.11711'>Action Decision Models for Computer Use</a></td><td>48</td><td>2</td><td>RL</td><td>computer-use의 행동 선호를 학습해 test-time scaling과 actor 개선에 쓰는 Action Decision Model임. 관련 설계 아이디어는 있으나 GUI 한정임.</td></tr>
<tr><td>287</td><td><a href='https://arxiv.org/abs/2612.10605'>Same Noise, Different Step: Coupled Counterfactual Probes for Choosing Where Language Models Branch</a></td><td>48</td><td>1</td><td>NLP</td><td>동일 noise 결합 counterfactual probe로 추론 분기 지점을 고름. 언어 추론 한정임.</td></tr>
<tr><td>288</td><td><a href='https://arxiv.org/abs/2612.11164'>TaskPart: Downstream-Oriented Part Decomposition of 3D Assets</a></td><td>46</td><td>4</td><td>3D Vision</td><td>downstream 지향 3D 자산 part 분해임. articulated 객체 생성과 연결 가능함</td></tr>
<tr><td>289</td><td><a href='https://arxiv.org/abs/2612.11712'>Code Any Shape: Feedforward 3D Program Generation from a Single Image</a></td><td>46</td><td>3</td><td>3D Vision</td><td>단일 이미지에서 3D 프로그램 feed-forward 생성임. 구조적 표현이 새로움</td></tr>
<tr><td>290</td><td><a href='https://arxiv.org/abs/2612.11715'>LoopViM: Looped Visual Memory Transformer</a></td><td>46</td><td>3</td><td>Multimodal</td><td>looped 시각 메모리 transformer로 working memory 사용함</td></tr>
<tr><td>291</td><td><a href='https://arxiv.org/abs/2612.09361'>Learned Hindsight Credit Assignment for Long-Horizon LLM Agents</a></td><td>46</td><td>2</td><td>RL</td><td>장기 LLM 에이전트의 학습된 hindsight credit assignment임. long-horizon credit 문제 관련됨</td></tr>
<tr><td>292</td><td><a href='https://arxiv.org/abs/2612.09137'>Empowerment in Hybrid Dynamical Systems</a></td><td>45</td><td>5</td><td>RL Theory</td><td>hybrid 동역학에서 empowerment를 추정함. 이론적 기여이나 로봇 검증은 제한적임</td></tr>
<tr><td>293</td><td><a href='https://arxiv.org/abs/2612.08574'>Dynamic Airspace: A Benchmark for 4D Semantic Occupancy Generation for UAV</a></td><td>45</td><td>4</td><td>World Model</td><td>UAV용 4D semantic occupancy 생성 벤치마크로 embodied world model과 연관됨.</td></tr>
<tr><td>294</td><td><a href='https://arxiv.org/abs/2612.10420'>AmodalMate: Amodal 3D Completion for Assembly via Mating-Guided Interface Repair</a></td><td>45</td><td>4</td><td>3D Vision</td><td>조립 부품의 결합면을 복원하는 amodal 3D 완성으로 manipulation과 닿음.</td></tr>
<tr><td>295</td><td><a href='https://arxiv.org/abs/2612.08138'>Why Looking Again Works: A Causal Audit of Training-Free Visual Tool Use</a></td><td>45</td><td>3</td><td>Multimodal</td><td>VLM 시각 도구 사용의 인과 감사 분석으로 분석적 가치가 있음.</td></tr>
<tr><td>296</td><td><a href='https://arxiv.org/abs/2612.09748'>ViPFixer: View-Aware Video Diffusion with Anchored Photographic Memory for Repairing 3D Gaussian Splatting Renders</a></td><td>45</td><td>3</td><td>3D Vision</td><td>video diffusion으로 희소 뷰 3DGS 렌더를 사진 memory로 보정함.</td></tr>
<tr><td>297</td><td><a href='https://arxiv.org/abs/2612.11702'>WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling</a></td><td>45</td><td>3</td><td>World Model</td><td>proxy 조건 world modeling 데이터셋임. 데이터셋 기여임</td></tr>
<tr><td>298</td><td><a href='https://arxiv.org/abs/2612.08407'>WeLD: Label-Free Distillation of Weak-Form Estimators for Physical World Models</a></td><td>45</td><td>3</td><td>World Model</td><td>물리 world model의 label-free weak-form 증류임. 물리 동역학 적응 관련함</td></tr>
<tr><td>299</td><td><a href='https://arxiv.org/abs/2612.10884'>DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?</a></td><td>45</td><td>3</td><td>Agent Memory</td><td>ultra-long horizon agent의 경험 기반 memory 벤치마크임. memory 주제와 닿으나 소프트웨어 agent 대상임</td></tr>
<tr><td>300</td><td><a href='https://arxiv.org/abs/2612.10564'>Does Blocking One Action Help LLM Agents Learn Better Skills?</a></td><td>45</td><td>3</td><td>NLP</td><td>한 행동을 차단한 재시도로 agent가 더 나은 skill을 학습하는지 실험함. skill 학습 관점은 있으나 command 목록 수준임.</td></tr>
<tr><td>301</td><td><a href='https://arxiv.org/abs/2612.08545'>Counterfactual Concept Edits for Grounded Analysis of Representations and Steering in Vision Models</a></td><td>45</td><td>2</td><td>Representation</td><td>vision 모델 steering을 counterfactual concept edit으로 분석함.</td></tr>
<tr><td>302</td><td><a href='https://arxiv.org/abs/2612.09090'>Every Hint Is a Hypothesis: Teaching Reasoning Without Imitation</a></td><td>45</td><td>2</td><td>Multimodal</td><td>정답에 없는 hint를 가설로 다뤄 imitation 없이 추론을 학습시키는 RL 아이디어임.</td></tr>
<tr><td>303</td><td><a href='https://arxiv.org/abs/2612.10549'>Enhancing Visually Grounded Reasoning Through Counterfactual Cross-View Policy Optimization</a></td><td>45</td><td>2</td><td>Multimodal</td><td>counterfactual cross-view로 VLM 언어 prior 의존을 줄이는 policy 최적화임.</td></tr>
<tr><td>304</td><td><a href='https://arxiv.org/abs/2612.11706'>Physics First, Aesthetics Later: Efficient Inference-Time Reward Alignment for Video Generation</a></td><td>45</td><td>2</td><td>Generative</td><td>비디오 생성 inference-time reward 정렬임. 물리 우선 효율적 탐색 아이디어 있음</td></tr>
<tr><td>305</td><td><a href='https://arxiv.org/abs/2612.08358'>Sufficient Before Necessary: Redundant Visual Pathways in Vision-Language Models</a></td><td>45</td><td>2</td><td>VLM Interp</td><td>VLM 시각 경로 중복성을 해석성 실험으로 분석함. 이해에는 유용하나 로봇 직접성 낮음</td></tr>
<tr><td>306</td><td><a href='https://arxiv.org/abs/2612.11004'>AV-DuplexBench: Benchmarking Interaction Dynamics in Full-Duplex Audio-Visual Dialogue</a></td><td>45</td><td>2</td><td>Multimodal</td><td>전이중 audio-visual 대화 benchmark임. 평가 위주이나 embodied 상호작용과 일부 닿음.</td></tr>
<tr><td>307</td><td><a href='https://arxiv.org/abs/2612.11280'>Programmatic Discovery of Physical Dynamics</a></td><td>45</td><td>2</td><td>LG</td><td>프로그램 형태로 물리 동역학을 발견함. 해석 가능한 dynamics 학습 관점은 있으나 로봇 연결은 간접적임.</td></tr>
<tr><td>308</td><td><a href='https://arxiv.org/abs/2612.11542'>Learning from Relative Difficulty: Reducing the Sample-Noise Confound in Diffusion Models</a></td><td>45</td><td>1</td><td>Generative</td><td>diffusion 학습에서 상대적 난이도 목적함수임. 일반 생성 모델 방법임</td></tr>
<tr><td>309</td><td><a href='https://arxiv.org/abs/2612.10690'>Errors Have Dependents, Not Successors: Dependency-Preserving Repair for Verifier-Guided LLM Reasoning</a></td><td>45</td><td>1</td><td>NLP</td><td>검증기 거부 후 의존 관계를 보존하며 추론을 수리함. 실패 복구 관점은 있으나 언어 추론 한정임.</td></tr>
<tr><td>310</td><td><a href='https://arxiv.org/abs/2612.11604'>AnyContrast: Representing Anything with General-Purpose Contrastive Supervision</a></td><td>45</td><td>1</td><td>Multimodal</td><td>범용 contrastive 감독으로 universal multimodal embedding을 개선함. 표현 학습이나 로봇 연결은 약함.</td></tr>
<tr><td>311</td><td><a href='https://arxiv.org/abs/2612.09634'>Depth Hybrid Attention</a></td><td>45</td><td>0</td><td>NLP</td><td>layer 방향 교차 집계를 넣은 hybrid attention 구조로 효율 개선이나 로봇 연결은 없음.</td></tr>
<tr><td>312</td><td><a href='https://arxiv.org/abs/2612.09076'>PowerVLA: A Progress-Guided and Execution-Aware Vision-Language-Action Framework for Power Distribution Operations</a></td><td>44</td><td>6</td><td>VLA</td><td>전력 배전 작업용 VLA임. 도메인 특화 시스템임</td></tr>
<tr><td>313</td><td><a href='https://arxiv.org/abs/2612.09240'>Who Controls What in Human-Robot Manipulation? A Framework and Study of Shared Control</a></td><td>44</td><td>6</td><td>HRI</td><td>human-robot 조작 shared control 프레임워크와 연구임. 사용자 연구 중심임</td></tr>
<tr><td>314</td><td><a href='https://arxiv.org/abs/2612.10725'>InRaST: Accelerating Gaussian-Splatting SLAM with In-Rasteriser Second-Order Tracking</a></td><td>44</td><td>6</td><td>3DGS SLAM</td><td>2차 최적화로 Gaussian splatting SLAM 추적을 가속함. 효율 공학 성격임</td></tr>
<tr><td>315</td><td><a href='https://arxiv.org/abs/2612.10422'>Distributed Natural Policy Gradient Primal-Dual Methods for Constrained Multi-Agent Reinforcement Learning</a></td><td>44</td><td>5</td><td>RL</td><td>제약 multi-agent RL의 분산 natural policy gradient임. 로봇 팀 문제와 관련 있음</td></tr>
<tr><td>316</td><td><a href='https://arxiv.org/abs/2612.10000'>Language-guided Ergodic Control for Precise Search Specifications</a></td><td>44</td><td>5</td><td>Control</td><td>언어로 ergodic 탐색을 지정함. 응용 제한적임</td></tr>
<tr><td>317</td><td><a href='https://arxiv.org/abs/2612.11103'>RUAcc-3D: Toward Practical Robot-Use Agents via Chip and Harness Co-Design</a></td><td>44</td><td>5</td><td>Efficiency</td><td>로봇 agent 칩과 harness 공동 설계임. 하드웨어 가속 중심임</td></tr>
<tr><td>318</td><td><a href='https://arxiv.org/abs/2612.11570'>PartBloom: Structure First, Detail Blooms</a></td><td>44</td><td>4</td><td>3D Vision</td><td>단일 이미지에서 part 구조 3D 자산 생성임. articulated 자산에 활용 가능함</td></tr>
<tr><td>319</td><td><a href='https://arxiv.org/abs/2612.10100'>Kalman-Based Policy Optimization Algorithms: Theory, Convergence, and Empirical Comparisons</a></td><td>44</td><td>4</td><td>RL</td><td>Kalman 기반 policy 최적화 이론 및 비교임. RL 최적화 관련됨</td></tr>
<tr><td>320</td><td><a href='https://arxiv.org/abs/2612.11222'>Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds</a></td><td>44</td><td>3</td><td>World Model</td><td>도시 주행 world model에 신호 및 교통 흐름 grounding함. 주행 도메인임</td></tr>
<tr><td>321</td><td><a href='https://arxiv.org/abs/2612.09291'>Trace Triage: Learning to Route Recovery for Failed Agent Executions</a></td><td>44</td><td>2</td><td>NLP</td><td>실패한 LLM 실행 trace의 복구 행동 라우팅 과제임. failure recovery 개념과 연결되나 LLM 한정임</td></tr>
<tr><td>322</td><td><a href='https://arxiv.org/abs/2612.08839'>FACET: An Efficient Toolkit for Robotics Dataset Filtering and Multimodal Annotation</a></td><td>42</td><td>6</td><td>Data Toolkit</td><td>로봇 데이터 필터링 및 annotation 툴킷임. 공학 도구 성격임</td></tr>
<tr><td>323</td><td><a href='https://arxiv.org/abs/2612.09062'>High-Order Control Barrier Function Adaptation in SE(3)</a></td><td>42</td><td>6</td><td>Safe Control</td><td>UAV용 high-order CBF 적응임. 고전 제어 확장 수준임</td></tr>
<tr><td>324</td><td><a href='https://arxiv.org/abs/2612.11313'>Memory-Augmented MPC for Human-Following robot in Cluttered Environments</a></td><td>42</td><td>6</td><td>Navigation</td><td>이전 최적 입력 buffer를 쓰는 memory 증강 MPC임. 고전 제어 확장 성격임</td></tr>
<tr><td>325</td><td><a href='https://arxiv.org/abs/2612.09235'>Stability-Guided Multi-Agent Deep Reinforcement Learning for Communication-Efficient and Safety-Constrained Consensus</a></td><td>42</td><td>5</td><td>RL</td><td>안정성 유도 multi-agent RL로 consensus와 충돌 회피 달성함. 다중 로봇 관련 있음</td></tr>
<tr><td>326</td><td><a href='https://arxiv.org/abs/2612.11671'>MYCELIUM: Communication-Aware Rollout for GPS-Denied Drone Search Under the Canopy</a></td><td>42</td><td>5</td><td>Multi-robot</td><td>GPS 없는 숲속 드론 탐색에서 통신 인지 rollout을 제안함. 응용 도메인 특수함</td></tr>
<tr><td>327</td><td><a href='https://arxiv.org/abs/2612.08528'>Progressive Feature and Knowledge Evolution for Continuous Understanding of Complex Open Worlds by Autonomous Robots</a></td><td>42</td><td>5</td><td>Embodied AI</td><td>자율 로봇의 점진적 개방형 세계 이해임. 기술 내용이 모호함</td></tr>
<tr><td>328</td><td><a href='https://arxiv.org/abs/2612.09241'>Where Can a Modular Robot Change Shape? Joint Route, Morphology, and Site Selection under Transition Feasibility and Sensing Constraints</a></td><td>42</td><td>5</td><td>Modular Robot</td><td>모듈 로봇의 형태 변경 위치 선택 최적화임. 계획 문제 정식화임</td></tr>
<tr><td>329</td><td><a href='https://arxiv.org/abs/2612.09412'>I Cam See You: Tell Once, Monitor with a Single Policy</a></td><td>42</td><td>5</td><td>Active Perception</td><td>단일 policy로 설비 모니터링 카메라 구성을 재방문함. 응용 특화임</td></tr>
<tr><td>330</td><td><a href='https://arxiv.org/abs/2612.10429'>Symmetry Reasoning for Lazy Conflict-Based Search in Multi-Agent Path Finding</a></td><td>42</td><td>5</td><td>Planning</td><td>Lazy-CBS MAPF에 대칭 추론을 넣어 탐색을 가속함. multi-robot 경로 계획이나 고전 알고리즘 개선임.</td></tr>
<tr><td>331</td><td><a href='https://arxiv.org/abs/2612.08181'>Rigid 3D Object Alignment: Optimization vs. Feed-Forward Prediction</a></td><td>42</td><td>4</td><td>3D Vision</td><td>최적화 대 feed-forward 강체 3D 에셋 정렬을 비교하는 연구임.</td></tr>
<tr><td>332</td><td><a href='https://arxiv.org/abs/2612.08286'>Triangulation-Guided and Adaptive Matching for 3DGS Surface Reconstruction</a></td><td>42</td><td>4</td><td>3D Vision</td><td>3DGS 표면 복원에서 삼각측량 기반 이웃 뷰 선택과 적응 매칭을 제안함.</td></tr>
<tr><td>333</td><td><a href='https://arxiv.org/abs/2612.08646'>Ad-Hoc Teamwork from Human Demonstrations</a></td><td>42</td><td>4</td><td>RL</td><td>인간 데모에서 ad-hoc teamwork convention을 학습함. 협력 에이전트 관련함</td></tr>
<tr><td>334</td><td><a href='https://arxiv.org/abs/2612.09473'>BPRL: A Behavioral State Representation for Reinforcement Learning</a></td><td>42</td><td>4</td><td>RL</td><td>RL 상태를 행동 기반으로 표현하는 BPRL임. 관측 설계 문제를 다룸</td></tr>
<tr><td>335</td><td><a href='https://arxiv.org/abs/2612.10919'>DARL-Pack: Dual-Attention Reinforcement Learning for Online 3D Bin Packing in Robotic Palletizing</a></td><td>42</td><td>4</td><td>RL</td><td>온라인 3D bin packing RL임. 응용 특화임</td></tr>
<tr><td>336</td><td><a href='https://arxiv.org/abs/2612.08438'>GeoFix: Repairing Sparse-View 3DGS Renders with Multi-View Geometric Diffusion</a></td><td>42</td><td>3</td><td>3D Vision</td><td>희소 뷰 3DGS 렌더를 다중 뷰 기하 diffusion으로 보정함.</td></tr>
<tr><td>337</td><td><a href='https://arxiv.org/abs/2612.08782'>TASC: Trajectory-Aware Spatiotemporally Coherent Scene Evolution in Plan-Conditioned Driving World Models</a></td><td>42</td><td>3</td><td>World Model</td><td>계획 조건부 주행 world model에서 장면 기하 일관성을 다룸.</td></tr>
<tr><td>338</td><td><a href='https://arxiv.org/abs/2612.08903'>What Matters in sEMG-to-Pose Decoding? An empirical Study via a Human-governed Recursive Self-Improvement Harness</a></td><td>42</td><td>3</td><td>Embodied AI</td><td>sEMG 기반 손 포즈 복호의 설계 요인을 실증 연구함.</td></tr>
<tr><td>339</td><td><a href='https://arxiv.org/abs/2612.09231'>OmniDiMM: Bridging 1D, 2D, and 3D with Any-to-Any Multimodal Modeling</a></td><td>42</td><td>3</td><td>Multimodal</td><td>1D·2D·3D를 아우르는 any-to-any 멀티모달 모델임.</td></tr>
<tr><td>340</td><td><a href='https://arxiv.org/abs/2612.09540'>A Crop Is a Camera Change: Auditing Preprocessing-Induced Geometry Drift in Feed-Forward 3D Reconstruction</a></td><td>42</td><td>3</td><td>3D Vision</td><td>crop이 feed-forward 3D 재구성 기하를 흔드는 점을 감사하는 분석임.</td></tr>
<tr><td>341</td><td><a href='https://arxiv.org/abs/2612.10529'>Mental Chronometry for Vision-Language Models: Claims of Spatial Simulation Need Controlled Cost Curves</a></td><td>42</td><td>3</td><td>Multimodal</td><td>VLM의 공간 시뮬레이션 주장을 비용 곡선으로 검증하는 분석임.</td></tr>
<tr><td>342</td><td><a href='https://arxiv.org/abs/2612.10951'>VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting</a></td><td>42</td><td>3</td><td>3D Vision</td><td>도시 규모 feed-forward 3DGS의 voxel 계층 구조임. 도메인이 도시 장면 위주임</td></tr>
<tr><td>343</td><td><a href='https://arxiv.org/abs/2612.11000'>MIRROR: Motion-Internalized Reasoning with Reciprocal On-Policy Reinforcement for Unified Motion Generation and Understanding</a></td><td>42</td><td>3</td><td>Generative</td><td>motion 생성 및 이해 통합 모델의 RL임. 인간 모션 중심임</td></tr>
<tr><td>344</td><td><a href='https://arxiv.org/abs/2612.11240'>CEFFYL: Modelling Deformable Object Shape for Improved Point Tracking</a></td><td>42</td><td>3</td><td>CV</td><td>canonical shape embedding 기반 point tracking임. 변형체 추적에 유용함</td></tr>
<tr><td>345</td><td><a href='https://arxiv.org/abs/2612.11389'>Just Point Transformers</a></td><td>42</td><td>3</td><td>3D Vision</td><td>표준 attention만 쓰는 단순 point transformer backbone임</td></tr>
<tr><td>346</td><td><a href='https://arxiv.org/abs/2612.08707'>Robust Advisory Autonomy for Traffic Optimization via Hierarchical Adversarial Reinforcement Learning</a></td><td>42</td><td>3</td><td>RL</td><td>계층적 adversarial RL로 교통 advisory 자율성을 강건화함. multi-agent 제어이나 교통 영역임.</td></tr>
<tr><td>347</td><td><a href='https://arxiv.org/abs/2612.09490'>AI Scientists&#x27; Last Exam: Nature as the Last Verifier Towards Closed-Loop Discovery</a></td><td>42</td><td>3</td><td>Embodied AI</td><td>자연을 마지막 verifier로 보는 실험 폐루프 AI 과학자 benchmark 제안임. 물리 피드백 관점은 있으나 개념 제안 성격임.</td></tr>
<tr><td>348</td><td><a href='https://arxiv.org/abs/2612.08118'>Interpreting and Steering Visual Tokens through the Verbal Workspace of Vision-Language Models</a></td><td>42</td><td>2</td><td>Multimodal</td><td>VLM 시각 토큰 해석·조향 도구로 흥미로우나 로봇 연결 약함.</td></tr>
<tr><td>349</td><td><a href='https://arxiv.org/abs/2612.08163'>Learning What to Look At: Visual-Advantage On-Policy Distillation for MLLMs</a></td><td>42</td><td>2</td><td>Multimodal</td><td>MLLM on-policy distillation에 시각 advantage를 도입한 기법임.</td></tr>
<tr><td>350</td><td><a href='https://arxiv.org/abs/2612.08348'>RoomActor: Metric Human Motion from a Single Photograph and a Sentence</a></td><td>42</td><td>2</td><td>3D Vision</td><td>단일 사진과 문장으로 장면 인식 인체 모션을 생성하며 로봇 연결은 약함.</td></tr>
<tr><td>351</td><td><a href='https://arxiv.org/abs/2612.08504'>CODaC: Controlling Objects, Dynamics and Cameras in Video Generation</a></td><td>42</td><td>2</td><td>Video</td><td>3D 카메라·물체 궤적 제어 video 생성으로 로봇과 간접 연결임.</td></tr>
<tr><td>352</td><td><a href='https://arxiv.org/abs/2612.09518'>On Approximating Universal Representations with Local Orthogonal Atlases</a></td><td>42</td><td>2</td><td>Representation</td><td>이종 encoder 표현을 국소 직교 atlas로 정렬하는 이론적 시도임.</td></tr>
<tr><td>353</td><td><a href='https://arxiv.org/abs/2612.09678'>ThinkLoc: Making Localization Thinkable through Grounding Actions</a></td><td>42</td><td>2</td><td>Multimodal</td><td>grounding action으로 VLM 위치 추정을 추론 과정에 넣음.</td></tr>
<tr><td>354</td><td><a href='https://arxiv.org/abs/2612.10144'>LiveCPR: A Benchmark and a Runtime Verifier for Time-Critical Proactive Mistake Correction</a></td><td>42</td><td>2</td><td>Video</td><td>CPR 실수를 선제 교정하는 벤치마크와 runtime verifier로 오류 감지 개념과 닿음.</td></tr>
<tr><td>355</td><td><a href='https://arxiv.org/abs/2612.10325'>Source Motion Forcing for Trajectory-Consistent Causal Video Generation</a></td><td>42</td><td>2</td><td>World Model</td><td>block-causal video 확산의 궤적 일관성을 source motion forcing으로 개선함.</td></tr>
<tr><td>356</td><td><a href='https://arxiv.org/abs/2612.11333'>StreamAPD: Self-Improving Offline Video LLMs for Online Interaction via Agentic Policy Distillation</a></td><td>42</td><td>2</td><td>Video</td><td>offline video LLM을 스트리밍 상호작용에 증류함</td></tr>
<tr><td>357</td><td><a href='https://arxiv.org/abs/2612.11552'>TEMPURA: TEMPoral Understanding via Rerouting of Activations to Deeper Layers in Video MLLMs</a></td><td>42</td><td>2</td><td>Video</td><td>Video MLLM의 temporal 정보 흐름 분석 및 재라우팅임</td></tr>
<tr><td>358</td><td><a href='https://arxiv.org/abs/2612.11686'>WorldBind: Explicit Correspondence Makes 4D Composition Easy</a></td><td>42</td><td>2</td><td>Video</td><td>명시적 correspondence 기반 4D composition임</td></tr>
<tr><td>359</td><td><a href='https://arxiv.org/abs/2612.09537'>Self-Cleaning Diffusion Models</a></td><td>42</td><td>2</td><td>Generative</td><td>이질적 저품질 데이터로 diffusion 학습하는 self-cleaning 프레임워크임. 로봇 데이터에도 응용 여지 있음</td></tr>
<tr><td>360</td><td><a href='https://arxiv.org/abs/2612.10834'>How to Train Your Swarm: Counterfactual Credit for Scalable Communication</a></td><td>42</td><td>2</td><td>LLM Agent</td><td>swarm agent 통신에 counterfactual credit을 적용함. credit 아이디어는 흥미하나 LLM agent 중심임</td></tr>
<tr><td>361</td><td><a href='https://arxiv.org/abs/2612.08419'>Autoformalization as Knowledge Engineering: Towards Agents That Formalize Their World Models</a></td><td>42</td><td>2</td><td>AI</td><td>agent가 world model을 형식화하는 autoformalization 관점을 논함. 입장 글 성격이 강함.</td></tr>
<tr><td>362</td><td><a href='https://arxiv.org/abs/2612.08676'>InSitu-Bench: Benchmarking MLLMs for In-Situ Scientific Process Understanding</a></td><td>42</td><td>2</td><td>Video</td><td>과학적 과정 영상의 MLLM 이해 benchmark임. 평가 위주임.</td></tr>
<tr><td>363</td><td><a href='https://arxiv.org/abs/2612.09581'>Lab-Games: Evaluating Experimental Discovery in Coding Agents with Exact Mechanism Ground Truth</a></td><td>42</td><td>2</td><td>Embodied AI</td><td>숨은 mechanism을 예산 내 실험으로 찾는 coding agent 발견 benchmark임. 능동 탐색 관점은 있으나 평가 위주임.</td></tr>
<tr><td>364</td><td><a href='https://arxiv.org/abs/2612.10068'>Can Decision Models Authorize Actions Safely When Visual Relations Change?</a></td><td>42</td><td>2</td><td>Multimodal</td><td>시각 관계가 바뀔 때 decision model이 행동을 안전히 승인하는지 평가함. 시각 grounding 관점은 있으나 평가 위주임.</td></tr>
<tr><td>365</td><td><a href='https://arxiv.org/abs/2612.10557'>Setting, Topic, Target, and Goal: Modeling Contextual Applicability for Preference Memory Retrieval in LLM Agents</a></td><td>42</td><td>2</td><td>NLP</td><td>선호 기억 검색에 상황·주제·대상·목표 적용성을 모델링함. 기억 검색 관점은 있으나 대화 agent 한정임.</td></tr>
<tr><td>366</td><td><a href='https://arxiv.org/abs/2612.09015'>JELLO: Learning to Loop Diffusion Transformers for Reward Alignment</a></td><td>42</td><td>1</td><td>Generative</td><td>DiT block을 반복 실행하는 test-time compute를 reward 정렬로 학습함.</td></tr>
<tr><td>367</td><td><a href='https://arxiv.org/abs/2612.10933'>Meta-Learning for Token-level Visual Evidence Selection in On-Policy Self-Distillation</a></td><td>42</td><td>1</td><td>Multimodal</td><td>MLLM on-policy self-distillation의 token 증거 선택 meta-learning임. 로봇 연결 약함</td></tr>
<tr><td>368</td><td><a href='https://arxiv.org/abs/2612.10960'>RIVEL: From Intervention Responses to Visual Evidence for Frozen Vision-Language Models</a></td><td>42</td><td>1</td><td>Multimodal</td><td>frozen VLM의 intervention 응답으로 증거 영역 선택하는 training-free 방법임</td></tr>
<tr><td>369</td><td><a href='https://arxiv.org/abs/2612.10620'>Make Each Mistake Only Once: Certified Lifting of Reasoning Nogoods across Problems</a></td><td>42</td><td>1</td><td>NLP</td><td>추론 nogood를 문제 간에 일반화해 재사용함. 아이디어는 있으나 언어 추론 한정임.</td></tr>
<tr><td>370</td><td><a href='https://arxiv.org/abs/2612.10782'>How Much Should a Verifier Read at Once? Reliability-Aware Interval Search for Errors in Long Reasoning Traces</a></td><td>42</td><td>1</td><td>NLP</td><td>긴 추론 trace에서 오류 구간을 신뢰도 기반 구간 탐색으로 찾음. 언어 추론 한정임.</td></tr>
<tr><td>371</td><td><a href='https://arxiv.org/abs/2612.10817'>Verifying and Repairing LLM Reasoning When Step Dependencies Are Uncertain</a></td><td>42</td><td>1</td><td>NLP</td><td>단계 의존성이 불확실한 상황의 추론 검증과 수리 방법임.</td></tr>
<tr><td>372</td><td><a href='https://arxiv.org/abs/2612.10848'>Folio: Retractable Nogoods and Shared Lemmas for Multi-Branch LLM Reasoning</a></td><td>42</td><td>1</td><td>NLP</td><td>철회 가능한 nogood와 공유 lemma로 multi-branch 탐색을 개선함. 언어 추론 한정임.</td></tr>
<tr><td>373</td><td><a href='https://arxiv.org/abs/2612.10965'>Unlocking Native Fine-Grained Controllability for Token-Efficient Reasoning in LLMs and MLLMs</a></td><td>42</td><td>1</td><td>Multimodal</td><td>LLM·MLLM 추론 token 길이를 세밀하게 제어하는 방법으로 효율 관점은 있으나 incremental함.</td></tr>
<tr><td>374</td><td><a href='https://arxiv.org/abs/2612.11176'>OmniDeBERTa: Replacing Modality Towers with One Efficient Encoder that Embeds, Decides and Writes across Text, Images and Speech</a></td><td>42</td><td>1</td><td>Multimodal</td><td>텍스트·이미지·음성을 하나의 compact encoder로 처리하는 embedding 모델로 효율은 있으나 로봇과 거리 있음.</td></tr>
<tr><td>375</td><td><a href='https://arxiv.org/abs/2612.09006'>MorphFlow: Dynamic Test-Time Topology Optimization for Agentic Workflow Orchestration</a></td><td>42</td><td>1</td><td>NLP</td><td>질의별 workflow topology를 test-time에 최적화함. 언어 multi-agent 한정임.</td></tr>
<tr><td>376</td><td><a href='https://arxiv.org/abs/2612.09357'>Learning Multi-Turn Search with Sibling Action Values in Partial Trees</a></td><td>42</td><td>1</td><td>RL</td><td>부분 트리의 sibling action value로 multi-turn 검색 RL의 credit assignment를 개선함. 언어 검색 한정임.</td></tr>
<tr><td>377</td><td><a href='https://arxiv.org/abs/2612.10208'>Wander, Don&#x27;t Drift: Controlling Radial Excess in Latent Reasoning</a></td><td>42</td><td>1</td><td>NLP</td><td>latent 추론에서 radial excess를 제어해 drift를 막음.</td></tr>
<tr><td>378</td><td><a href='https://arxiv.org/abs/2612.11646'>Outcome-Gated Reread Credit: Zero-Hyperparameter Token-Level Credit Assignment for Grounded RLVR</a></td><td>42</td><td>1</td><td>RL</td><td>실패한 rollout의 token 단위 credit assignment를 outcome 기반으로 조절함. 언어 RLVR 한정임.</td></tr>
<tr><td>379</td><td><a href='https://arxiv.org/abs/2612.09505'>Efficient Inference-Time Scaling for Text-to-Image Flow Models</a></td><td>42</td><td>0</td><td>Generative</td><td>flow 모델의 inference-time scaling을 효율화하나 T2I 한정임.</td></tr>
<tr><td>380</td><td><a href='https://arxiv.org/abs/2612.09835'>Words as Coordinates: Replacing Sparse Autoencoders with Counterfactual Lexical Bases</a></td><td>42</td><td>0</td><td>NLP</td><td>counterfactual 어휘 기반으로 SAE를 대체하는 해석 가능성 방법으로 아이디어는 신선함.</td></tr>
<tr><td>381</td><td><a href='https://arxiv.org/abs/2612.09976'>Depth as a Unified Knob: Hidden-State Rotation Co-Governs Reasoning and Safety in Loop LMs</a></td><td>42</td><td>0</td><td>NLP</td><td>LoopLM의 depth knob가 추론과 안전을 함께 좌우함을 hidden-state 회전으로 설명함. 분석 중심임.</td></tr>
<tr><td>382</td><td><a href='https://arxiv.org/abs/2612.09983'>Averages Hide Needles: Tilted Chunk Summaries with Exact Outliers for Long-Context Attention</a></td><td>42</td><td>0</td><td>NLP</td><td>skip된 chunk를 평균 대신 tilted 요약과 정확한 outlier로 표현하는 sparse attention으로 효율 개선임.</td></tr>
<tr><td>383</td><td><a href='https://arxiv.org/abs/2612.11346'>cd1: Reinforcing Causal Diffusion Language Models with Exact Likelihood Policy Optimization over Contiguous Parallel Decoding</a></td><td>42</td><td>0</td><td>NLP</td><td>causal diffusion LM에 정확한 likelihood policy optimization을 적용한 RL임. 언어 모델 한정임.</td></tr>
<tr><td>384</td><td><a href='https://arxiv.org/abs/2612.10052'>Training at Long Context via an Adaptive-Size Refreshable Memory</a></td><td>42</td><td>0</td><td>LG</td><td>능동 갱신되는 적응 크기 기억으로 장문 학습 메모리를 줄임. 효율 연구임.</td></tr>
<tr><td>385</td><td><a href='https://arxiv.org/abs/2612.09237'>Goal-Directed Monocular Navigation for a Micro-Aerial Vehicle in Unknown Indoor Clutter</a></td><td>40</td><td>6</td><td>Navigation</td><td>단안 카메라 MAV 실내 항법 계층 시스템임. 공학 통합 성격임</td></tr>
<tr><td>386</td><td><a href='https://arxiv.org/abs/2612.09420'>SpotOn: From Visual Perception to Precise Physical Contact with a Mobile Billiards Robot</a></td><td>40</td><td>6</td><td>Manipulation</td><td>당구 로봇의 정밀 접촉 보정임. 특수 과제임</td></tr>
<tr><td>387</td><td><a href='https://arxiv.org/abs/2612.10251'>Clarification instructions and route-dependent access in simulated household manipulation</a></td><td>40</td><td>5</td><td>Embodied AI</td><td>clarification 지시가 가정 조작 경로에 미치는 영향 시험임. 소규모 분석임</td></tr>
<tr><td>388</td><td><a href='https://arxiv.org/abs/2612.11025'>SPARE: Learning Safety-Aware Shared Control of Quadrotors</a></td><td>40</td><td>5</td><td>Shared Control</td><td>안전 인지 쿼드로터 shared control임. 응용 중심임</td></tr>
<tr><td>389</td><td><a href='https://arxiv.org/abs/2612.08119'>GeoSem4D: Enhancing Spatiotemporal Collaborative Multi-Agent Perception via Geometry-Semantic Evidence</a></td><td>40</td><td>4</td><td>3D Vision</td><td>협력 다중 에이전트 인식의 기하-의미 증거 융합으로 주행 중심 incremental함.</td></tr>
<tr><td>390</td><td><a href='https://arxiv.org/abs/2612.08146'>OccCopy: History-Anchored Token Copying for Occupancy World Models</a></td><td>40</td><td>4</td><td>World Model</td><td>occupancy world model에 토큰 복사로 효율을 얻는 주행 특화 기법임.</td></tr>
<tr><td>391</td><td><a href='https://arxiv.org/abs/2612.09360'>Precision-Weighted Visual-Language Reranking for Visual Place Recognition: A Controlled Evaluation</a></td><td>40</td><td>4</td><td>Navigation</td><td>시각-언어 reranking의 VPR 통제 평가로 위치 인식에 관련됨.</td></tr>
<tr><td>392</td><td><a href='https://arxiv.org/abs/2612.10267'>Mean-Field Reinforcement Learning for Large-Scale Populations</a></td><td>40</td><td>4</td><td>RL</td><td>대규모 swarm용 mean-field RL임. 군집 로봇 제어 관련 있음</td></tr>
<tr><td>393</td><td><a href='https://arxiv.org/abs/2612.08036'>AsimovBM: Toward Automatic Evaluation of Human-Perceived Traits in Physical AI Robots</a></td><td>40</td><td>4</td><td>HRI</td><td>로봇에 대한 인간 인지 특성 자동 평가 벤치마크임. 기여가 불명확함</td></tr>
<tr><td>394</td><td><a href='https://arxiv.org/abs/2612.09942'>Learning Feedforward Actions with Flow Matching for Remote Magnetic Levitation</a></td><td>40</td><td>4</td><td>Control</td><td>자기부상용 flow matching feedforward 학습임. 특정 시스템임</td></tr>
<tr><td>395</td><td><a href='https://arxiv.org/abs/2612.08126'>Natural-Image Stereograms for Feed-Forward 3D Models</a></td><td>40</td><td>3</td><td>3D Vision</td><td>feed-forward 3D 모델의 스테레오 응답을 진단하는 분석 연구임.</td></tr>
<tr><td>396</td><td><a href='https://arxiv.org/abs/2612.08153'>SwiftEvGS: Efficient Event-Based Pose-Free Gaussian Splatting</a></td><td>40</td><td>3</td><td>3D Vision</td><td>pose-free event 3DGS의 효율화로 incremental함.</td></tr>
<tr><td>397</td><td><a href='https://arxiv.org/abs/2612.08334'>A frame-event multimodal sensor-fusion approach for low-latency detection and tracking</a></td><td>40</td><td>3</td><td>CV</td><td>frame과 event 융합으로 저지연 검출·추적을 다룸.</td></tr>
<tr><td>398</td><td><a href='https://arxiv.org/abs/2612.09726'>Lord of the Rigs: One Tokenizer to Drive Them All</a></td><td>40</td><td>3</td><td>3D Vision</td><td>카메라 rig 변화에 일반화하는 주행용 tokenizer임.</td></tr>
<tr><td>399</td><td><a href='https://arxiv.org/abs/2612.10200'>Light Shouldn&#x27;t Distort Geometry in Feed-Forward 3D Reconstruction</a></td><td>40</td><td>3</td><td>3D Vision</td><td>조명 변화가 feed-forward 3D 기하를 왜곡하는 문제를 다룸.</td></tr>
<tr><td>400</td><td><a href='https://arxiv.org/abs/2612.10299'>ScanRepair: Benchmarking Agentic Recovery of Missing Surfaces in LiDAR Scans</a></td><td>40</td><td>3</td><td>3D Vision</td><td>LiDAR 스캔의 누락 표면을 agent로 복구하는 벤치마크임.</td></tr>
<tr><td>401</td><td><a href='https://arxiv.org/abs/2612.11499'>HoloCode: A Code-Centric Multi-Agent Framework for Image-to-3D Scene Generation</a></td><td>40</td><td>3</td><td>3D Vision</td><td>코드 중심 멀티에이전트 이미지-to-3D 장면 생성임</td></tr>
<tr><td>402</td><td><a href='https://arxiv.org/abs/2612.11303'>Activation Space Learning for Out-of-Distribution Detection</a></td><td>40</td><td>3</td><td>OOD</td><td>activation space 학습 기반 OOD 탐지임. 배포 안전 관점에서 failure detection과 약하게 연결됨</td></tr>
<tr><td>403</td><td><a href='https://arxiv.org/abs/2612.11626'>Value Suppression Is Not Evidence of Deletion: Auditing Offline RL Unlearning Against Retained-Data Retraining</a></td><td>40</td><td>3</td><td>Offline RL</td><td>offline RL unlearning 감사임. RL이나 로봇 직접성 낮음</td></tr>
<tr><td>404</td><td><a href='https://arxiv.org/abs/2612.09300'>Battle Robots: Evaluating Agents through Robot Design and Simulated Combat</a></td><td>40</td><td>3</td><td>LLM Agent</td><td>LLM agent 로봇 설계 및 전투 평가 게임임. 흥미하나 로봇 학습과 거리 있음</td></tr>
<tr><td>405</td><td><a href='https://arxiv.org/abs/2612.08121'>BRAID: Band-Gate Routed Attention with Interleaved Detail for Affordable Video Diffusion Transformers</a></td><td>40</td><td>2</td><td>Video</td><td>video DiT attention 효율화 기법으로 로봇과 간접 연결임.</td></tr>
<tr><td>406</td><td><a href='https://arxiv.org/abs/2612.08152'>Closing Equivariance Shortcuts: Per-Channel Normalized Regularization, Cross-Architecture Symmetry Transfer, and Modular Equivariance Buffering</a></td><td>40</td><td>2</td><td>LG</td><td>soft equivariance 정규화의 조건을 분석하나 로봇 직접 연결 약함.</td></tr>
<tr><td>407</td><td><a href='https://arxiv.org/abs/2612.08420'>Finding the 1% That Matters for Extreme Video-LLM Compression</a></td><td>40</td><td>2</td><td>Video</td><td>Video-LLM 극단 토큰 압축 기법으로 효율 중심임.</td></tr>
<tr><td>408</td><td><a href='https://arxiv.org/abs/2612.08739'>SDFleap: Neural SDF Just Needs a Good Start</a></td><td>40</td><td>2</td><td>3D Vision</td><td>거친 형상 획득과 photometric 정제를 분리해 SDF 복원을 분 단위로 단축함.</td></tr>
<tr><td>409</td><td><a href='https://arxiv.org/abs/2612.10379'>Reflective Dual-level Memory-augmented Agent for Long Video Comprehension</a></td><td>40</td><td>2</td><td>Video</td><td>이중 수준 memory를 갖춘 장편 영상 이해 agent임.</td></tr>
<tr><td>410</td><td><a href='https://arxiv.org/abs/2612.10504'>Revealing Object Localization Mechanisms via Implicit Coordinates and Scale in LVLMs</a></td><td>40</td><td>2</td><td>Multimodal</td><td>LVLM이 좌표와 스케일을 인코딩하는 메커니즘을 분석함.</td></tr>
<tr><td>411</td><td><a href='https://arxiv.org/abs/2612.10899'>Mathes: Multi-Agent Tool Harness Framework with Evolving Strategies for Agentic Single-view 3D Reconstruction</a></td><td>40</td><td>2</td><td>3D Vision</td><td>코딩 에이전트 기반 단일 뷰 3D 재구성 harness임. 엔지니어링 성격 강함</td></tr>
<tr><td>412</td><td><a href='https://arxiv.org/abs/2612.11094'>GVF: XYT 3D Gaussian Video Field for Generic Video Representation and Real-Time Rendering</a></td><td>40</td><td>2</td><td>3D Vision</td><td>비디오를 XYT 3D Gaussian field로 표현함. 표현 아이디어는 있으나 로봇 연결 약함</td></tr>
<tr><td>413</td><td><a href='https://arxiv.org/abs/2612.08499'>Information density of multimodal evidence across transportation tasks</a></td><td>40</td><td>2</td><td>Multimodal</td><td>운송 과제에서 multimodal 증거의 정보 밀도를 측정하는 틀임. 증거가 많다고 좋지 않다는 관점은 흥미로움.</td></tr>
<tr><td>414</td><td><a href='https://arxiv.org/abs/2612.09418'>Text2EMG: Text-Conditioned Multichannel sEMG Generation via Flow Matching</a></td><td>40</td><td>2</td><td>Generative</td><td>텍스트 조건 sEMG를 flow matching으로 생성함. 운동 의도 인식 데이터와 닿으나 로봇 직접 연결은 약함.</td></tr>
<tr><td>415</td><td><a href='https://arxiv.org/abs/2612.08141'>Deleting a Word&#x27;s Visual Tokens Does Not Delete the Word: Vision Encoders Copy It into Reader Tokens</a></td><td>40</td><td>1</td><td>Multimodal</td><td>비전 인코더가 단어를 reader token에 복사함을 보이는 분석 연구임.</td></tr>
<tr><td>416</td><td><a href='https://arxiv.org/abs/2612.09390'>Drawing What Multimodal Models See Reveals What They Miss</a></td><td>40</td><td>1</td><td>Multimodal</td><td>통합 모델의 이미지 생성으로 내부 표현을 시각화해 약점을 진단함.</td></tr>
<tr><td>417</td><td><a href='https://arxiv.org/abs/2612.09789'>From Finding to Linking: Benchmarking and Advancing Cross-Long-Video Reasoning for Multimodal LLMs</a></td><td>40</td><td>1</td><td>Video</td><td>여러 장편 영상을 가로지르는 추론 벤치마크임.</td></tr>
<tr><td>418</td><td><a href='https://arxiv.org/abs/2612.11710'>How Should We Scale Visual Generation at Test Time? Depth, Breadth, and Hybrid Strategies</a></td><td>40</td><td>1</td><td>Generative</td><td>시각 생성 test-time scaling 전략 비교 연구임</td></tr>
<tr><td>419</td><td><a href='https://arxiv.org/abs/2612.08005'>Adaptive Curriculum Learning with Difficulty-Conditioned Entropy Regularization for RL Fine-Tuning of Large Language Models</a></td><td>40</td><td>1</td><td>RL</td><td>LLM RL fine-tuning curriculum 및 entropy 정규화임. 로봇 연결 약함</td></tr>
<tr><td>420</td><td><a href='https://arxiv.org/abs/2612.08354'>What Do Converging Representations Share? A Channel-Theoretic Content Decomposition of Cross-Modal Alignment</a></td><td>40</td><td>1</td><td>Multimodal</td><td>cross-modal 표현 수렴의 내용 분해 이론 분석임</td></tr>
<tr><td>421</td><td><a href='https://arxiv.org/abs/2612.10110'>Equilibrium Flow Maps</a></td><td>40</td><td>1</td><td>Generative</td><td>Equilibrium Flow Maps로 equilibrium 생성 모델을 가속함</td></tr>
<tr><td>422</td><td><a href='https://arxiv.org/abs/2612.10167'>What Do Imperfect Verifiers Teach Models? Persistent Susceptibility to Reward Hacking</a></td><td>40</td><td>1</td><td>RL</td><td>불완전 verifier에서의 reward hacking 지속성 분석임. LLM 중심임</td></tr>
<tr><td>423</td><td><a href='https://arxiv.org/abs/2612.11691'>Imitation Imports a Teacher&#x27;s Mistakes; Selection Entrenches the Student&#x27;s Own</a></td><td>40</td><td>1</td><td>Distillation</td><td>모방이 teacher 실수를 옮기는 현상을 추적함. 흥미한 분석이나 LLM 중심임</td></tr>
<tr><td>424</td><td><a href='https://arxiv.org/abs/2612.09238'>Learning Before the Question: How Rewording Disrupts Latent Transfer</a></td><td>40</td><td>1</td><td>NLP</td><td>재서술에 따른 latent transfer 저하를 보인 분석으로 일반화 관점은 흥미롭지만 로봇 연결은 약함.</td></tr>
<tr><td>425</td><td><a href='https://arxiv.org/abs/2612.10891'>Beyond Voice Activity: Robust Turn-Taking Prediction for Full-Duplex Speech Interaction with Real User Conversations</a></td><td>40</td><td>1</td><td>NLP</td><td>전이중 음성 상호작용의 turn-taking 예측 모듈임. 인간-로봇 상호작용에 응용은 가능하나 직접 연결은 약함.</td></tr>
<tr><td>426</td><td><a href='https://arxiv.org/abs/2612.11435'>Latent Depth Recursion Reveals Post-Training Dynamics in Multimodal LLMs</a></td><td>40</td><td>1</td><td>Multimodal</td><td>MLLM의 latent depth recursion으로 post-training 동역학을 분석함.</td></tr>
<tr><td>427</td><td><a href='https://arxiv.org/abs/2612.08556'>GUI-Geass: Reducing the Cost of GUI Agents via Region-of-Interest Observation</a></td><td>40</td><td>1</td><td>Multimodal</td><td>GUI agent 비용을 관심 영역 관측으로 줄임. 효율 연구이나 로봇 연결은 약함.</td></tr>
<tr><td>428</td><td><a href='https://arxiv.org/abs/2612.11019'>CATS: Evaluating Agentic LLMs Without Rollouts via Capability-Aware Trajectory Scoring</a></td><td>40</td><td>1</td><td>NLP</td><td>rollout 없이 trajectory 점수로 agent 능력을 평가함.</td></tr>
<tr><td>429</td><td><a href='https://arxiv.org/abs/2612.11284'>What Remains After Retraction? Evidence Withdrawal in Medical VLMs</a></td><td>40</td><td>1</td><td>Multimodal</td><td>의료 VLM이 철회된 증거 후 원상태로 돌아가는지 평가함.</td></tr>
<tr><td>430</td><td><a href='https://arxiv.org/abs/2612.10092'>Tessera: Composing Structured Sparse Attention with Calibrated Coverage for Long-Context Prefilling</a></td><td>40</td><td>0</td><td>NLP</td><td>head별 구조 sparse 패턴 조합과 coverage 보정으로 prefill 가속함. 효율 연구이나 로봇 무관함.</td></tr>
<tr><td>431</td><td><a href='https://arxiv.org/abs/2612.10513'>LoopSeer: Budgeted Forest Verification for Looped Mixture-of-Experts Language Models</a></td><td>40</td><td>0</td><td>NLP</td><td>Looped MoE 디코딩의 검증 비용을 줄이는 효율 방법임.</td></tr>
<tr><td>432</td><td><a href='https://arxiv.org/abs/2612.11158'>Where, When, and How to Steer Diffusion Language Models</a></td><td>40</td><td>0</td><td>NLP</td><td>diffusion LM의 steering 위치·시점·방식 분석임.</td></tr>
<tr><td>433</td><td><a href='https://arxiv.org/abs/2612.08862'>Neural Null Spaces: From Local Jacobian Kernels to Classification</a></td><td>40</td><td>0</td><td>LG</td><td>null space 구조로 분류를 분석하는 기하 틀임.</td></tr>
<tr><td>434</td><td><a href='https://arxiv.org/abs/2612.09733'>The Direction-Radius Law</a></td><td>40</td><td>0</td><td>LG</td><td>transformer hidden state의 방향과 반지름 관계를 법칙으로 보인 분석임.</td></tr>
<tr><td>435</td><td><a href='https://arxiv.org/abs/2612.10048'>Communication-Free Formation-Aware Safe Navigation for Leader-Follower Formations</a></td><td>38</td><td>5</td><td>Multi-robot</td><td>통신 없는 대형 안전 항법임. 고전 제어임</td></tr>
<tr><td>436</td><td><a href='https://arxiv.org/abs/2612.09139'>Vision-based reinforcement learning framework for real-time control of extrusion-based bioprinting</a></td><td>38</td><td>4</td><td>RL</td><td>바이오프린팅 비전 기반 RL 제어임. 제어 응용이나 특수 도메인임</td></tr>
<tr><td>437</td><td><a href='https://arxiv.org/abs/2612.08116'>SplatSound: Synchronized Audio-Visual Scenes with 3D Gaussian Splatting</a></td><td>38</td><td>3</td><td>3D Vision</td><td>3DGS 장면에 동기화된 공간 음향을 붙이는 작업으로 로봇과 거리 있음.</td></tr>
<tr><td>438</td><td><a href='https://arxiv.org/abs/2612.08160'>Kinematics-Enhanced Global Human Motion Capture with a Moving Monocular Camera and Sparse Inertial Sensors</a></td><td>38</td><td>3</td><td>3D Vision</td><td>이동 카메라와 희소 IMU를 결합한 인체 모션 캡처로 간접 연결임.</td></tr>
<tr><td>439</td><td><a href='https://arxiv.org/abs/2612.10442'>DressFlow: Unifying Geometry and Motion for Dynamic Garment Reconstruction</a></td><td>38</td><td>3</td><td>3D Vision</td><td>동적 의류 기하와 모션 복원으로 변형체 연구와 일부 닿음.</td></tr>
<tr><td>440</td><td><a href='https://arxiv.org/abs/2612.10693'>When Patch Grids Agree on the Wrong Point</a></td><td>38</td><td>3</td><td>3D Vision</td><td>RGB-D 지도 검색에서 patch grid가 같은 오답에 동의하는 위험을 측정하는 분석임.</td></tr>
<tr><td>441</td><td><a href='https://arxiv.org/abs/2612.10707'>Activation Functions and Normalization in Deep Continual Learning</a></td><td>38</td><td>3</td><td>LG</td><td>continual 학습의 활성함수와 normalization 효과 분석임. plasticity 손실 관련됨</td></tr>
<tr><td>442</td><td><a href='https://arxiv.org/abs/2612.10347'>RAMACoBench: A Real-Time Asynchronous Closed-Loop Benchmark for Autonomous Driving under Realistic Temporal Constraints</a></td><td>38</td><td>3</td><td>Driving</td><td>비동기 폐루프 주행 벤치마크임. 평가 환경 기여이며 로봇 조작과 거리 있음</td></tr>
<tr><td>443</td><td><a href='https://arxiv.org/abs/2612.08130'>LSLoRA: Leakage Suppression SVD-Based Low-Rank Adaptation for Reduced Forgetting</a></td><td>38</td><td>2</td><td>LG</td><td>SVD 기반 LoRA의 망각 억제 변형으로 incremental함.</td></tr>
<tr><td>444</td><td><a href='https://arxiv.org/abs/2612.08822'>Recovering Body-Specific Motion in Visual World Models of Cartoon Characters</a></td><td>38</td><td>2</td><td>World Model</td><td>캐릭터별 신체 동역학을 반영하는 latent world model 분석임.</td></tr>
<tr><td>445</td><td><a href='https://arxiv.org/abs/2612.08992'>What Downstream Scores Miss in Point-Cloud Self-Supervised Learning</a></td><td>38</td><td>2</td><td>Representation</td><td>점군 SSL 평가가 놓치는 메커니즘을 분석함.</td></tr>
<tr><td>446</td><td><a href='https://arxiv.org/abs/2612.09967'>Crescent Moon: One-Pass Object Detection from a Small Vision-Language Model</a></td><td>38</td><td>2</td><td>Multimodal</td><td>소형 VLM 한 번의 pass로 검출하는 diffusion 드래프팅 아이디어임.</td></tr>
<tr><td>447</td><td><a href='https://arxiv.org/abs/2612.10018'>EgoWAVE: Eye and Head Motion Decide When and Where to Encode for Efficient Egocentric Video Understanding on AR Glasses</a></td><td>38</td><td>2</td><td>Video</td><td>AR 안경 egocentric 영상 인코딩을 시선과 머리 움직임으로 효율화함.</td></tr>
<tr><td>448</td><td><a href='https://arxiv.org/abs/2612.10468'>MapVLM: Hierarchical Map Understanding from Spatial Perception to Route-Level Reasoning</a></td><td>38</td><td>2</td><td>Multimodal</td><td>지도 이해와 경로 추론 계층 벤치마크임.</td></tr>
<tr><td>449</td><td><a href='https://arxiv.org/abs/2612.10959'>3DE-Agent: Toward Universal Instruction-Driven Agentic 3D Editing</a></td><td>38</td><td>2</td><td>3D Vision</td><td>에이전트 기반 3D 편집임. 도구 조합 위주로 novelty 제한적임</td></tr>
<tr><td>450</td><td><a href='https://arxiv.org/abs/2612.11192'>PhyRef: Referring to Interactive Objects Following Specific Physics Laws in Videos</a></td><td>38</td><td>2</td><td>Video</td><td>물리 법칙 기반 referring 비디오 분할 벤치마크임</td></tr>
<tr><td>451</td><td><a href='https://arxiv.org/abs/2612.08482'>False Completion After Failed Tool Actions: A Matched World-State Study</a></td><td>38</td><td>2</td><td>NLP</td><td>실패한 tool 행동 뒤 거짓 완료 보고 연구임. failure 보고 측면 약한 연결임</td></tr>
<tr><td>452</td><td><a href='https://arxiv.org/abs/2612.08664'>Model Soups for the Real World: Merging Specialists Across Data Partitions</a></td><td>38</td><td>2</td><td>LG</td><td>partition별 specialist model soup 병합임</td></tr>
<tr><td>453</td><td><a href='https://arxiv.org/abs/2612.10827'>NFL-World: A Multimodal World Model for Understanding American Football Plays</a></td><td>38</td><td>2</td><td>World Model</td><td>미식축구 영상과 tracking을 쓰는 multimodal world model임. 도메인이 특수하고 로봇 직접성 낮음</td></tr>
<tr><td>454</td><td><a href='https://arxiv.org/abs/2612.08127'>Distributional Fidelity Matters: Recovering Low-Bit Diffusion Generators</a></td><td>38</td><td>1</td><td>Generative</td><td>저비트 diffusion 양자화 회복 기법으로 로봇 연결 약함.</td></tr>
<tr><td>455</td><td><a href='https://arxiv.org/abs/2612.08134'>Locating Visual Information in Hybrid Linear-Attention Vision-Language Models: Training-Free Interventions on the KV Cache, Recurrent State and Convolution Cache</a></td><td>38</td><td>1</td><td>Multimodal</td><td>하이브리드 선형 attention VLM의 시각 정보 위치 분석임.</td></tr>
<tr><td>456</td><td><a href='https://arxiv.org/abs/2612.08303'>A Video Diffusion Transformer as a Better Gaussian Atlas Generator Without Rendering Losses</a></td><td>38</td><td>1</td><td>3D Vision</td><td>video DiT로 Gaussian atlas 생성을 개선하는 3D 생성 기법임.</td></tr>
<tr><td>457</td><td><a href='https://arxiv.org/abs/2612.08331'>The Relational Geometry of Attention</a></td><td>38</td><td>1</td><td>CV</td><td>ViT attention의 관계 기하를 분석하는 해석 연구임.</td></tr>
<tr><td>458</td><td><a href='https://arxiv.org/abs/2612.08759'>A Probabilistic Framework for Multimodal Open-Set Test-Time Adaptation</a></td><td>38</td><td>1</td><td>LG</td><td>멀티모달 open-set test-time adaptation의 확률적 프레임워크임.</td></tr>
<tr><td>459</td><td><a href='https://arxiv.org/abs/2612.08889'>Register Tokens as Content-Independent References for Visual Token Compression in Multimodal LLMs</a></td><td>38</td><td>1</td><td>Multimodal</td><td>register token으로 MLLM 시각 토큰을 압축하는 효율 기법임.</td></tr>
<tr><td>460</td><td><a href='https://arxiv.org/abs/2612.09375'>VCompactor: Learning Compact Vision Tokens for Frozen VLMs</a></td><td>38</td><td>1</td><td>Multimodal</td><td>frozen VLM용 비전 토큰 압축 기법임.</td></tr>
<tr><td>461</td><td><a href='https://arxiv.org/abs/2612.09394'>Self-Improving Agentic Data Generation</a></td><td>38</td><td>1</td><td>CV</td><td>agent 루프로 합성 학습 데이터를 자가 개선하는 프레임워크임.</td></tr>
<tr><td>462</td><td><a href='https://arxiv.org/abs/2612.09674'>Fuxi: Conflict-Aware Tri-Level Coordination for Unified Multimodal Understanding and Generation</a></td><td>38</td><td>1</td><td>Multimodal</td><td>통합 이해·생성 모델의 충돌을 조정하는 구조임.</td></tr>
<tr><td>463</td><td><a href='https://arxiv.org/abs/2612.10424'>ParaOmniAgent: Towards Native Omnimodal Agent with Active Tool Use and Parallel Collaboration</a></td><td>38</td><td>1</td><td>Video</td><td>능동 도구 사용 omnimodal 영상 agent임.</td></tr>
<tr><td>464</td><td><a href='https://arxiv.org/abs/2612.11116'>ClickWise: From Target Presence to Actionability in GUI Grounding</a></td><td>38</td><td>1</td><td>Multimodal</td><td>GUI grounding에서 클릭 불가 판단 평가임. 로봇 연결 약함</td></tr>
<tr><td>465</td><td><a href='https://arxiv.org/abs/2612.11154'>Skill-Routed Agentic Delegation for Tool-Integrated Visual Reasoning</a></td><td>38</td><td>1</td><td>Multimodal</td><td>tool 통합 시각 추론의 skill 라우팅 에이전트임. incremental임</td></tr>
<tr><td>466</td><td><a href='https://arxiv.org/abs/2612.08430'>Trust-region Constraint Improves Continual Learning of Self-distillation Fine-tuning</a></td><td>38</td><td>1</td><td>NLP</td><td>self-distillation fine-tuning의 continual 학습 trust region임</td></tr>
<tr><td>467</td><td><a href='https://arxiv.org/abs/2612.09666'>Gradient Eligibility Is Not Learning Utility: Hidden Curricula in Vision-Language RL</a></td><td>38</td><td>1</td><td>RL</td><td>vision-language RL의 숨은 curriculum 분석임</td></tr>
<tr><td>468</td><td><a href='https://arxiv.org/abs/2612.10977'>Hands-on Policy Distillation for Diffusion</a></td><td>38</td><td>1</td><td>Diffusion</td><td>diffusion 증류 학습 방법임. 로봇 직접 연결 약함</td></tr>
<tr><td>469</td><td><a href='https://arxiv.org/abs/2612.11087'>Generative Modeling via Nonparametric Kernel Score Matching</a></td><td>38</td><td>1</td><td>Generative</td><td>one-step 생성 모델 이론적 제안임. 로봇 관련 낮음</td></tr>
<tr><td>470</td><td><a href='https://arxiv.org/abs/2612.08483'>DeepWork: A Four-Tier Live-Browser Enterprise Benchmark and Forkable RL Gym</a></td><td>38</td><td>1</td><td>NLP</td><td>실제 브라우저 기반 기업 과제 benchmark와 forkable RL gym임. 환경 구축 위주임.</td></tr>
<tr><td>471</td><td><a href='https://arxiv.org/abs/2612.08888'>Constrained Trajectory Optimization for Inference-Time Logic Recovery in Small Language Models</a></td><td>38</td><td>1</td><td>NLP</td><td>제약 궤적 최적화로 소형 LM 추론 논리를 inference-time에 복구함.</td></tr>
<tr><td>472</td><td><a href='https://arxiv.org/abs/2612.09044'>R-OPSD: Realizable On-Policy Self-Distillation for Diffusion Models</a></td><td>38</td><td>0</td><td>Generative</td><td>확산 모델 reward fine-tuning의 과최적화를 on-policy self-distillation으로 완화함.</td></tr>
<tr><td>473</td><td><a href='https://arxiv.org/abs/2612.09200'>Marginal-Utility Gating: Context Engineering by Answer-Movement, Not Intrinsic Relevance</a></td><td>38</td><td>0</td><td>NLP</td><td>RAG passage 선택을 한계 효용으로 정하는 gating이나 의료 QA 한정임.</td></tr>
<tr><td>474</td><td><a href='https://arxiv.org/abs/2612.09615'>Attributing Steering Outcomes: How Concept Selection Changes Method Comparisons</a></td><td>38</td><td>0</td><td>NLP</td><td>steering 평가가 concept 선택에 좌우됨을 보인 해석 가능성 분석임.</td></tr>
<tr><td>475</td><td><a href='https://arxiv.org/abs/2612.09775'>Knowledge Circuits for Knowledge Manipulation in Large Language Models</a></td><td>38</td><td>0</td><td>NLP</td><td>knowledge circuit 관점의 지식 편집 연구로 로봇과 무관함.</td></tr>
<tr><td>476</td><td><a href='https://arxiv.org/abs/2612.10152'>Do Language Models Run Thought Experiments in Their Workspace?</a></td><td>38</td><td>0</td><td>NLP</td><td>LM이 workspace에서 사고 실험을 하는지 Jacobian lens로 탐색한 해석 연구임.</td></tr>
<tr><td>477</td><td><a href='https://arxiv.org/abs/2612.10178'>Prefill Does Not Need the Full FFN</a></td><td>38</td><td>0</td><td>NLP</td><td>prefill에서 FFN 용량을 줄이는 효율 연구로 incremental함.</td></tr>
<tr><td>478</td><td><a href='https://arxiv.org/abs/2612.10204'>A Scaling Law for Injected Knowledge over Occurrence Frequency, Model Size, and Token Budget</a></td><td>38</td><td>0</td><td>NLP</td><td>주입 지식에 대한 횟수·크기·token 예산 scaling law 실증임.</td></tr>
<tr><td>479</td><td><a href='https://arxiv.org/abs/2612.10488'>Style, Not Capability: Question-Type Invariance Reveals What Distillation Transfers</a></td><td>38</td><td>0</td><td>NLP</td><td>distillation 이득이 capability가 아니라 style 전달임을 ablation으로 보임.</td></tr>
<tr><td>480</td><td><a href='https://arxiv.org/abs/2612.10980'>Echo Distillation: Language Model Self-Improvement with Repeated Teacher Prompts</a></td><td>38</td><td>0</td><td>NLP</td><td>반복 prompt 예측을 증류 target으로 쓰는 self-improvement임.</td></tr>
<tr><td>481</td><td><a href='https://arxiv.org/abs/2612.08012'>State Tokens for Learning Agents: Steering Values After Training</a></td><td>38</td><td>0</td><td>NLP</td><td>state token으로 학습 후 가치를 조절하는 방법임. 로봇 연결은 약함.</td></tr>
<tr><td>482</td><td><a href='https://arxiv.org/abs/2612.08392'>Count what repeats, spell what is rare: memories filled by counting mostly recall seen text</a></td><td>38</td><td>0</td><td>LG</td><td>상태 고정 모델의 기억이 반복 텍스트 recall에 그침을 보인 분석임.</td></tr>
<tr><td>483</td><td><a href='https://arxiv.org/abs/2612.08683'>Universal Neuralese: Cross-Family KV-Cache Communication for Multi-Agent LLM Swarms</a></td><td>38</td><td>0</td><td>NLP</td><td>이종 LLM 간 KV-cache 직접 통신으로 multi-agent를 가속함. 로봇 연결은 약함.</td></tr>
<tr><td>484</td><td><a href='https://arxiv.org/abs/2612.08857'>First-to-Repeat Sampling (F2R): Adaptive Majority Voting at a Fraction of the Cost</a></td><td>38</td><td>0</td><td>NLP</td><td>majority voting 예산을 적응적으로 줄이는 sampling 방법임.</td></tr>
<tr><td>485</td><td><a href='https://arxiv.org/abs/2612.08932'>Where the Answer Takes Shape: Shape-Change Peaks Mark Computational Boundaries in LLMs</a></td><td>38</td><td>0</td><td>NLP</td><td>답이 형성되는 layer를 shape 변화로 찾는 해석 방법임.</td></tr>
<tr><td>486</td><td><a href='https://arxiv.org/abs/2612.09434'>RIPPLE: Exploiting Token Stability Propagation for Efficient Diffusion LLM Decoding</a></td><td>38</td><td>0</td><td>NLP</td><td>diffusion LLM 디코딩의 token 안정성 전파 활용 가속임.</td></tr>
<tr><td>487</td><td><a href='https://arxiv.org/abs/2612.09566'>EAAR: Reliability-Controlled Verification for Visual Autoregressive Speculative Decoding</a></td><td>38</td><td>0</td><td>Generative</td><td>visual autoregressive speculative decoding의 신뢰도 제어 검증으로 생성 가속임. 로봇과 거리 있음.</td></tr>
<tr><td>488</td><td><a href='https://arxiv.org/abs/2612.09641'>Now, Not Next: Current-Correctness Supervision for Adaptive Computation</a></td><td>38</td><td>0</td><td>NLP</td><td>현재 정답 여부 supervision으로 적응적 계산 중단을 학습함.</td></tr>
<tr><td>489</td><td><a href='https://arxiv.org/abs/2612.10679'>Interleaving and Process-Supervising Logical Reasoning with Verifiable Reasoning Structure</a></td><td>38</td><td>0</td><td>NLP</td><td>검증 가능한 추론 구조로 논리 추론을 process 감독함.</td></tr>
<tr><td>490</td><td><a href='https://arxiv.org/abs/2612.11363'>Successful Trajectories Are Not Enough: Understanding Model-Dependent RL in Compositional Reasoning</a></td><td>38</td><td>0</td><td>RL</td><td>조합 추론 RLVR의 모델 의존성을 통제 실험으로 분석함.</td></tr>
<tr><td>491</td><td><a href='https://arxiv.org/abs/2612.10783'>D2-OGM: Dual-Domain Occupancy Grid Mapping</a></td><td>36</td><td>5</td><td>Mapping</td><td>LiDAR occupancy grid mapping 이중 도메인임. 점진 개선 성격임</td></tr>
<tr><td>492</td><td><a href='https://arxiv.org/abs/2612.10819'>ROLLER: Unlocking 3D SLAM for Underwater Robots with a Rotating Forward Looking Sonar</a></td><td>36</td><td>4</td><td>SLAM</td><td>회전 sonar 3D SLAM임. 수중 센서 특화임</td></tr>
<tr><td>493</td><td><a href='https://arxiv.org/abs/2612.10778'>TRACE: Explaining Multi-Objective Reinforcement Learning Policies through Trajectory Clustering</a></td><td>36</td><td>3</td><td>RL</td><td>다목적 RL policy를 trajectory clustering으로 설명하는 해석 연구임. 기여가 제한적임</td></tr>
<tr><td>494</td><td><a href='https://arxiv.org/abs/2612.10480'>GAL: Global-Anchored Learning for Memory-Free Continual Domain Shift Learning</a></td><td>36</td><td>2</td><td>CV</td><td>memory-free 연속 domain shift 학습임. 로봇 적응과 약하게 연결됨</td></tr>
<tr><td>495</td><td><a href='https://arxiv.org/abs/2612.08793'>LIVIO: A High-Precision Lidar-Visual-Inertial Odometry via Filtering and Optimization</a></td><td>35</td><td>5</td><td>SLAM</td><td>LiDAR-visual-inertial 오도메트리임. 정확도 개선 중심 incremental 연구임</td></tr>
<tr><td>496</td><td><a href='https://arxiv.org/abs/2612.08053'>AoII-Based Persistent Monitoring for Unmanned Surface Vehicles in Spatiotemporal Fields</a></td><td>35</td><td>4</td><td>Planning</td><td>무인 수상선 지속 모니터링 AoII 정식화임. 응용 특화임</td></tr>
<tr><td>497</td><td><a href='https://arxiv.org/abs/2612.09600'>A Differentiable Algebraic Connectivity-Aware Ergodic Swarm Control</a></td><td>35</td><td>4</td><td>Swarm</td><td>대수 연결성 인지 ergodic swarm 제어임. 고전 제어 연구임</td></tr>
<tr><td>498</td><td><a href='https://arxiv.org/abs/2612.08529'>Cross-View Predictive Uncertainty Alignment for Bird&#x27;s-Eye-View Segmentation from Multi-Camera Images</a></td><td>35</td><td>3</td><td>CV</td><td>BEV 분할의 cross-view 불확실성 정렬로 주행 특화 incremental함.</td></tr>
<tr><td>499</td><td><a href='https://arxiv.org/abs/2612.09590'>UAVLM: Efficient Real-Time VLMs for UAVs through Content-Aware Token Pruning</a></td><td>35</td><td>3</td><td>Multimodal</td><td>UAV용 VLM 토큰 pruning으로 실시간성을 확보하는 효율 기법임.</td></tr>
<tr><td>500</td><td><a href='https://arxiv.org/abs/2612.09997'>Uncertainty-Aware 3D Reconstruction of Planetary Surfaces from Descent-Phase Imagery</a></td><td>35</td><td>3</td><td>3D Vision</td><td>착륙 영상에서 불확실성 인식 행성 지형 복원임.</td></tr>
<tr><td>501</td><td><a href='https://arxiv.org/abs/2612.10353'>Position Matters in the Overlap: Analyzing Chunk Alignment for Long RGB Sequences</a></td><td>35</td><td>3</td><td>3D Vision</td><td>긴 RGB 시퀀스 feed-forward 기하의 chunk 정렬 분석임.</td></tr>
<tr><td>502</td><td><a href='https://arxiv.org/abs/2612.09397'>CoDriveD2T: A Decision-to-Trajectory Grounding Framework for LLM-Based Cooperative Autonomous Driving</a></td><td>35</td><td>3</td><td>Driving</td><td>LLM 협력 주행 의사결정 trajectory grounding임. 자율주행 중심임</td></tr>
<tr><td>503</td><td><a href='https://arxiv.org/abs/2612.09686'>An Intention and Interaction-Driven Fast-Slow Decision-Making System for Autonomous Driving Under Human Uncertainty</a></td><td>35</td><td>3</td><td>Driving</td><td>자율주행 fast-slow 의사결정 시스템임. 주행 중심임</td></tr>
<tr><td>504</td><td><a href='https://arxiv.org/abs/2612.08600'>A Two-Trace Criterion for Gyroscopic Stabilization: Orthogonal Compression and Uniform Decay Margins</a></td><td>35</td><td>3</td><td>Control</td><td>gyroscopic 안정화 선형 기계 시스템의 필요충분 조건 증명임. 제어 이론이나 학습 로봇과 거리 있음.</td></tr>
<tr><td>505</td><td><a href='https://arxiv.org/abs/2612.08022'>Decoupled Semantic Transport and Canonical Evidence Consensus for Training-Free Open-Vocabulary Segmentation</a></td><td>35</td><td>2</td><td>CV</td><td>training-free open-vocab segmentation 개선으로 robotics 연결 약하고 incremental함.</td></tr>
<tr><td>506</td><td><a href='https://arxiv.org/abs/2612.08297'>Clifford Convolutions for Optical Flow Estimation</a></td><td>35</td><td>2</td><td>CV</td><td>Clifford convolution을 optical flow에 적용한 구조 변경임.</td></tr>
<tr><td>507</td><td><a href='https://arxiv.org/abs/2612.08390'>Fail to See or Fail to Reason? Probing VLMs on Driving VQA with Tool-Derived Scene Text</a></td><td>35</td><td>2</td><td>Multimodal</td><td>주행 VQA에서 지각과 추론 병목을 분리 진단하는 분석임.</td></tr>
<tr><td>508</td><td><a href='https://arxiv.org/abs/2612.08711'>Executing Before Committing: Closed-Loop Agentic CAM for Indexed 3+2-Axis Machining</a></td><td>35</td><td>2</td><td>CV</td><td>가공 CAM을 실행 폐루프 agent로 다루는 제조 응용임.</td></tr>
<tr><td>509</td><td><a href='https://arxiv.org/abs/2612.09020'>PAMR: Precedence-Aware Mode Repair for Multimodal Trajectory Forecasting</a></td><td>35</td><td>2</td><td>CV</td><td>궤적 예측에서 진입 순서 모드를 복구하는 주행 특화 기법임.</td></tr>
<tr><td>510</td><td><a href='https://arxiv.org/abs/2612.09212'>Geometry-Aware Token Reduction for Zero-Shot Monocular Depth Estimation</a></td><td>35</td><td>2</td><td>3D Vision</td><td>장면 기하에 따른 token reduction으로 단안 깊이 추정을 효율화함.</td></tr>
<tr><td>511</td><td><a href='https://arxiv.org/abs/2612.09833'>CatchAnything: Fast Tracking Meets Sparse Memory-Guided MLLM Grounding for Vision-Language Tracking</a></td><td>35</td><td>2</td><td>Multimodal</td><td>빠른 추적과 MLLM grounding을 결합한 vision-language tracking임.</td></tr>
<tr><td>512</td><td><a href='https://arxiv.org/abs/2612.10069'>Certify or Abstain: Exact Homography Certificates via Constrained Matrix Zonotopes</a></td><td>35</td><td>2</td><td>3D Vision</td><td>homography 추정 오차를 정확히 보증하거나 abstain하는 인증 기법임.</td></tr>
<tr><td>513</td><td><a href='https://arxiv.org/abs/2612.10133'>Global Time, Local Blocks: Generating Minute-Long Videos from Action Schedules</a></td><td>35</td><td>2</td><td>Video</td><td>action schedule로 분 단위 video를 생성함.</td></tr>
<tr><td>514</td><td><a href='https://arxiv.org/abs/2612.10270'>IntrinsicGrid: Fast Material-Aware 3D Intrinsic Decomposition and Editing on Sparse Voxel Grids</a></td><td>35</td><td>2</td><td>3D Vision</td><td>sparse voxel 위 3D intrinsic 분해와 편집임.</td></tr>
<tr><td>515</td><td><a href='https://arxiv.org/abs/2612.11123'>GeoWeave: Aligned Cross-View Benchmark and Method for 3D City Scene Generation</a></td><td>35</td><td>2</td><td>3D Vision</td><td>교차 시점 3D 도시 장면 생성 벤치마크임. 로봇 연결 약함</td></tr>
<tr><td>516</td><td><a href='https://arxiv.org/abs/2612.11259'>OSG: Training-Free Objectness, Semantics, and Geometry Fusion for Zero-Shot Referring Expression Comprehension</a></td><td>35</td><td>2</td><td>Multimodal</td><td>zero-shot referring expression 융합 training-free 방법임</td></tr>
<tr><td>517</td><td><a href='https://arxiv.org/abs/2612.11378'>SitCom: Scaling Egocentric Multi-Party Spoken Dialogue for Situated Communication Assistance</a></td><td>35</td><td>2</td><td>Multimodal</td><td>egocentric 다자 대화 데이터를 확장한 situated assistant 연구임. 웨어러블 중심이고 데이터 위주임.</td></tr>
<tr><td>518</td><td><a href='https://arxiv.org/abs/2612.08203'>AtlasField: Learning Textured 3D Assets as Continuous Atlases</a></td><td>35</td><td>1</td><td>3D Vision</td><td>텍스처 3D 에셋을 연속 atlas로 학습하는 그래픽스 지향 연구임.</td></tr>
<tr><td>519</td><td><a href='https://arxiv.org/abs/2612.08229'>CondGaze: Field-Mediated Gaze Forecasting and Generation in Video</a></td><td>35</td><td>1</td><td>Video</td><td>영상 시청자의 gaze 예측·생성으로 로봇과 거리 있음.</td></tr>
<tr><td>520</td><td><a href='https://arxiv.org/abs/2612.08380'>Semantic Segmentation Through Aligned Generation</a></td><td>35</td><td>1</td><td>CV</td><td>생성을 통해 분할 이해를 정렬하는 통합 모델 연구임.</td></tr>
<tr><td>521</td><td><a href='https://arxiv.org/abs/2612.08694'>FRESH: Keeping Residual Caches Fresh to Track Full Attention in Sparse Diffusion Transformers</a></td><td>35</td><td>1</td><td>Video</td><td>sparse attention video DiT의 residual cache 효율화임.</td></tr>
<tr><td>522</td><td><a href='https://arxiv.org/abs/2612.09057'>Now You See It, Now you Ground It: Temporal Grounding with Vision-Language Models</a></td><td>35</td><td>1</td><td>Video</td><td>VLM 기반 temporal grounding으로 로봇과 거리 있음.</td></tr>
<tr><td>523</td><td><a href='https://arxiv.org/abs/2612.09091'>Beyond Activation Snapshots: Interpreting Sparse Autoencoder Features through Natural Visual Trajectories</a></td><td>35</td><td>1</td><td>Representation</td><td>SAE 특징을 자연 시각 궤적으로 해석하는 분석임.</td></tr>
<tr><td>524</td><td><a href='https://arxiv.org/abs/2612.09681'>Hierarchical Visual Evidence Search for Training-Free High-Resolution Image Understanding</a></td><td>35</td><td>1</td><td>Multimodal</td><td>고해상도 이미지의 계층적 증거 탐색 training-free 기법임.</td></tr>
<tr><td>525</td><td><a href='https://arxiv.org/abs/2612.10121'>VideoDelta: Benchmarking Fine-Grained Visual Change Understanding at Subsecond Timescales</a></td><td>35</td><td>1</td><td>Video</td><td>subsecond 시각 변화 이해 벤치마크임.</td></tr>
<tr><td>526</td><td><a href='https://arxiv.org/abs/2612.10223'>EvoSight: Learning from Self-Verification for Evolving Visual Agents</a></td><td>35</td><td>1</td><td>Multimodal</td><td>자기 검증으로 시각 agent를 진화시키는 학습임.</td></tr>
<tr><td>527</td><td><a href='https://arxiv.org/abs/2612.10902'>StreamScribe: Streaming Audio-Visual Dense Video Captioning for Long Videos</a></td><td>35</td><td>1</td><td>Video</td><td>긴 영상 audio-visual 캡셔닝 벤치마크와 스트리밍 방법임. 로봇 관련성 낮음</td></tr>
<tr><td>528</td><td><a href='https://arxiv.org/abs/2612.11249'>Photo-ConceptARC: Can Photorealistic Analogies Improve Abstract Reasoning?</a></td><td>35</td><td>1</td><td>Multimodal</td><td>사실적 이미지 기반 ARC 추상 추론 벤치마크임</td></tr>
<tr><td>529</td><td><a href='https://arxiv.org/abs/2612.11670'>QuestSeg: Learning to Ask and Answer for Reasoning Segmentation Through Self-Evolution</a></td><td>35</td><td>1</td><td>Multimodal</td><td>추론 분할 self-evolution 프레임워크임</td></tr>
<tr><td>530</td><td><a href='https://arxiv.org/abs/2612.08401'>Unleashing the Intuition Potential of Looped Reasoning Models with Memory-Based Steering</a></td><td>35</td><td>1</td><td>LG</td><td>looped reasoning 모델 memory steering임</td></tr>
<tr><td>531</td><td><a href='https://arxiv.org/abs/2612.09003'>Automating Meta-Learning by Learning to Map Task Distributions to Initial Weights</a></td><td>35</td><td>1</td><td>LG</td><td>task 분포에서 초기 가중치로의 mapping 학습임. meta-learning 아이디어는 있음</td></tr>
<tr><td>532</td><td><a href='https://arxiv.org/abs/2612.09196'>Outbidding and Outbluffing Elite Humans: Mastering Liar&#x27;s Poker via Self-Play and Reinforcement Learning</a></td><td>35</td><td>1</td><td>RL</td><td>Liar&#x27;s Poker self-play RL임. 게임 도메인임</td></tr>
<tr><td>533</td><td><a href='https://arxiv.org/abs/2612.10058'>On-Policy Counterfactual Influence</a></td><td>35</td><td>1</td><td>RL</td><td>on-policy 학습 데이터의 counterfactual influence 정량화임. 주로 LLM RL임</td></tr>
<tr><td>534</td><td><a href='https://arxiv.org/abs/2612.10774'>RegGraft: Region-Aware Block Reuse in Diffusion Transformers</a></td><td>35</td><td>1</td><td>Generative</td><td>DiT block 재사용으로 학습 비용을 줄이는 효율화 연구임. 로봇 관련성 낮음</td></tr>
<tr><td>535</td><td><a href='https://arxiv.org/abs/2612.10994'>Recursive Task Evolution: Learner-Guided Task Construction for Terminal Agents</a></td><td>35</td><td>1</td><td>LLM Agent</td><td>terminal agent용 task 생성 연구임. 로봇 무관함</td></tr>
<tr><td>536</td><td><a href='https://arxiv.org/abs/2612.10995'>One Model, Every Size: Training-Free Compression with Weight Tiles as Random Points</a></td><td>35</td><td>1</td><td>Efficiency</td><td>학습 없는 모델 압축임. 로봇 관련성 낮음</td></tr>
<tr><td>537</td><td><a href='https://arxiv.org/abs/2612.11048'>Contrastive Influence Score for Improving Midtraining on Multimodal Understanding</a></td><td>35</td><td>1</td><td>Multimodal</td><td>multimodal midtraining 데이터 선택 기법임. 로봇 관련 낮음</td></tr>
<tr><td>538</td><td><a href='https://arxiv.org/abs/2612.11322'>Not All Teachers Are Reachable: A Statistical Manifold View of On-Policy Distillation</a></td><td>35</td><td>1</td><td>LLM RL</td><td>on-policy distillation의 teacher 도달성을 statistical manifold로 분석함. 로봇 관련 낮음</td></tr>
<tr><td>539</td><td><a href='https://arxiv.org/abs/2612.11580'>Inference-Time Self-Aligned Drift for Few-Step Flow Matching</a></td><td>35</td><td>1</td><td>Generative</td><td>few-step flow matching 추론 drift 보정임. 로봇 관련 낮음</td></tr>
<tr><td>540</td><td><a href='https://arxiv.org/abs/2612.11675'>HIVE: Graph-Valued Probabilistic Latent Memory for Cooperative Multi-Agent Language Models</a></td><td>35</td><td>1</td><td>LLM Agent</td><td>다중 LLM agent의 latent memory 협업임. 로봇 관련 낮음</td></tr>
<tr><td>541</td><td><a href='https://arxiv.org/abs/2612.08318'>Do Agents Need Optimized Skills? Simple Rewriting Beats Agentic Optimizers for Coding Agents</a></td><td>35</td><td>1</td><td>LLM Agent</td><td>coding agent skill 최적화 비교임. 로봇 무관함</td></tr>
<tr><td>542</td><td><a href='https://arxiv.org/abs/2612.08326'>Programmatic Inference: Compiling Language-Model Requests into Self-Verifying Programs</a></td><td>35</td><td>1</td><td>LLM</td><td>언어 모델 요청을 자기 검증 프로그램으로 컴파일함. 로봇 무관함</td></tr>
<tr><td>543</td><td><a href='https://arxiv.org/abs/2612.09903'>HER-Bench: Can Agents Build and Evolve a Research Agent Harness?</a></td><td>35</td><td>1</td><td>NLP</td><td>research agent harness를 구축·진화하는 benchmark로 agent 자기개선 관점은 있음.</td></tr>
<tr><td>544</td><td><a href='https://arxiv.org/abs/2612.08749'>When Better Models Play Worse: Investigating Model Accuracy, Placement, and Search Effort in Competitive Pokémon Search Agents</a></td><td>35</td><td>1</td><td>RL</td><td>Pokemon 탐색 agent에서 모델 정확도가 성능과 어긋남을 보인 분석임.</td></tr>
<tr><td>545</td><td><a href='https://arxiv.org/abs/2612.10243'>Grounding Safety Principles in Task-Specific Constraints</a></td><td>35</td><td>1</td><td>NLP</td><td>안전 원칙을 과제별 제약으로 grounding하는 문제를 추적함. 위반 진단 관점은 있으나 언어 agent 한정임.</td></tr>
<tr><td>546</td><td><a href='https://arxiv.org/abs/2612.10588'>MathClarify: Proactive Clarification for Real-World Multimodal Mathematical Reasoning</a></td><td>35</td><td>1</td><td>Multimodal</td><td>멀티모달 수학 추론에서 능동 clarification을 다룸. 능동 질문 관점은 있으나 수학 한정임.</td></tr>
<tr><td>547</td><td><a href='https://arxiv.org/abs/2612.11484'>MiniMax-M4: Scaling Model Intelligence Under Compute Constraints</a></td><td>35</td><td>1</td><td>Multimodal</td><td>대규모 MoE 모델 보고로 scale 위주임.</td></tr>
<tr><td>548</td><td><a href='https://arxiv.org/abs/2612.08927'>When Models Fail Together: Measuring Cross-Model Failure Universality in Image Classification</a></td><td>35</td><td>0</td><td>CV</td><td>분류기들이 함께 실패하는 비율을 측정하는 분석임.</td></tr>
<tr><td>549</td><td><a href='https://arxiv.org/abs/2612.11205'>SAIL-RL: Supervising Diffusion Reinforcement Learning with Agents in the Loop</a></td><td>35</td><td>0</td><td>Generative</td><td>에이전트 감독 diffusion RL임. 이미지 생성 중심임</td></tr>
<tr><td>550</td><td><a href='https://arxiv.org/abs/2612.08936'>Training a 4B Lean Prover with Search and Reinforcement Learning: A Matched-Budget Comparison of Expert Iteration and GRPO</a></td><td>35</td><td>0</td><td>RL</td><td>Lean prover의 expert iteration 대 GRPO 비교임</td></tr>
<tr><td>551</td><td><a href='https://arxiv.org/abs/2612.09209'>Rarity is Specificity: A Zipf Scaling Law of Context for Rare Words in Large Language Models</a></td><td>35</td><td>0</td><td>NLP</td><td>희귀 단어 문맥의 Zipf 법칙을 측정한 분석 연구로 로봇과 무관함.</td></tr>
<tr><td>552</td><td><a href='https://arxiv.org/abs/2612.09347'>Fine-Tuned or Just Prompted? Pitfalls in Evaluating Reasoning Compression for Small Language Models</a></td><td>35</td><td>0</td><td>NLP</td><td>추론 압축 평가의 함정을 지적한 분석으로 소규모 실험임.</td></tr>
<tr><td>553</td><td><a href='https://arxiv.org/abs/2612.10724'>Uniformity Masks Inconsistency: Stated vs. Logprob-Revealed Dissociation in Multi-Turn Elimination</a></td><td>35</td><td>0</td><td>NLP</td><td>다회 제거 대화에서 진술과 logprob의 불일치를 보인 분석임.</td></tr>
<tr><td>554</td><td><a href='https://arxiv.org/abs/2612.08388'>Muon can fail silently on small blocks</a></td><td>35</td><td>0</td><td>LG</td><td>Muon optimizer가 작은 block에서 조용히 실패함을 보인 분석임.</td></tr>
<tr><td>555</td><td><a href='https://arxiv.org/abs/2612.08441'>A Self-Evolving Swarm of AI Researchers for Open-Ended Optimization</a></td><td>35</td><td>0</td><td>AI</td><td>self-evolving AI researcher swarm임. 로봇과 무관함.</td></tr>
<tr><td>556</td><td><a href='https://arxiv.org/abs/2612.08874'>LoopTransX: Lossless Acceleration of Looped Transformer Decoding on Mobile NPUs</a></td><td>35</td><td>0</td><td>LG</td><td>looped transformer를 모바일 NPU에서 무손실 가속함.</td></tr>
<tr><td>557</td><td><a href='https://arxiv.org/abs/2612.08911'>ET-IEU: Entropy-Tempered Intrinsic Expert Uncertainty for Routing in Mixture-of-Experts Language Models</a></td><td>35</td><td>0</td><td>NLP</td><td>MoE routing에 expert 불확실성을 도입함. incremental함.</td></tr>
<tr><td>558</td><td><a href='https://arxiv.org/abs/2612.09009'>Missing or Misranked? Two Ways a Sampling Solver Loses Right Answers</a></td><td>35</td><td>0</td><td>NLP</td><td>sampling solver의 누락과 오랭킹 손실을 분해함.</td></tr>
<tr><td>559</td><td><a href='https://arxiv.org/abs/2612.09317'>Dependency Matters: Enhancing LLM Reasoning with Explicit Knowledge Grounding</a></td><td>35</td><td>0</td><td>NLP</td><td>명시적 지식 grounding으로 LLM 추론 일관성을 높임.</td></tr>
<tr><td>560</td><td><a href='https://arxiv.org/abs/2612.09359'>Localizing Hallucinations:Weakly Supervised Spatio-Temporal Uncertainty Quantification in LLM Activations</a></td><td>35</td><td>0</td><td>NLP</td><td>활성값 시공간 불확실성으로 hallucination 위치를 약지도로 찾음.</td></tr>
<tr><td>561</td><td><a href='https://arxiv.org/abs/2612.10211'>Finite-Sample Feature Recovery and Gradient-Aligned Activation Steering of Personas</a></td><td>35</td><td>0</td><td>NLP</td><td>persona activation steering의 유한 표본 복원 이론임.</td></tr>
<tr><td>562</td><td><a href='https://arxiv.org/abs/2612.11105'>Consistency Is Not Correctness: Measuring Surface-Form Sensitivity and Misgeneralization in Language Models</a></td><td>35</td><td>0</td><td>NLP</td><td>paraphrase 일관성과 정확성이 분리됨을 보인 분석임.</td></tr>
<tr><td>563</td><td><a href='https://arxiv.org/abs/2612.11290'>Post-Answer Rumination, Not Long Reasoning: Same-Trace Steering for Large Reasoning Models</a></td><td>35</td><td>0</td><td>NLP</td><td>답 확정 후 반추 구간을 steering으로 줄이는 효율 방법임.</td></tr>
<tr><td>564</td><td><a href='https://arxiv.org/abs/2612.11533'>LoopMax: Aggressive Speculative Decoding for Looped Transformers</a></td><td>35</td><td>0</td><td>NLP</td><td>looped transformer 공격적 speculative decoding임.</td></tr>
<tr><td>565</td><td><a href='https://arxiv.org/abs/2612.09952'>Tracking in a Pneumatic Soft Robot with Learned Koopman Controllers: An Experimental Comparison</a></td><td>34</td><td>4</td><td>Soft Robot</td><td>Koopman 제어기를 공압 소프트 로봇에서 비교함. 실험 비교 중심임</td></tr>
<tr><td>566</td><td><a href='https://arxiv.org/abs/2612.10530'>Strict Stability Limits Reliable Counting with Test-Time Gradient Updates</a></td><td>34</td><td>1</td><td>LG</td><td>test-time training 층의 안정성 한계 이론임. TTT 주제와 약하게 연결됨</td></tr>
<tr><td>567</td><td><a href='https://arxiv.org/abs/2612.09853'>LinkEdit: Linking Edited Facts with Internal Beliefs for Knowledge Editing</a></td><td>33</td><td>0</td><td>NLP</td><td>지식 편집의 multi-hop portability 개선으로 incremental함.</td></tr>
<tr><td>568</td><td><a href='https://arxiv.org/abs/2612.08258'>Geometry and Causal Effects of Truth Directions During Roleplay</a></td><td>33</td><td>0</td><td>NLP</td><td>roleplay 중 truth 방향의 기하와 인과 효과 해석 연구임.</td></tr>
<tr><td>569</td><td><a href='https://arxiv.org/abs/2612.08317'>Stress-Testing RL-based Capability Elicitation with Randomized Underperformance</a></td><td>33</td><td>0</td><td>RL</td><td>RL 능력 유도의 무작위 저성능 stress test임.</td></tr>
<tr><td>570</td><td><a href='https://arxiv.org/abs/2612.08322'>Benchmarking Exploration Hacking Propensity in Frontier LLMs</a></td><td>33</td><td>0</td><td>RL</td><td>exploration hacking 성향 benchmark임.</td></tr>
<tr><td>571</td><td><a href='https://arxiv.org/abs/2612.08353'>SLM Reasons, LLM Advises: A Cost-Efficient Collaborative Reasoning Framework</a></td><td>33</td><td>0</td><td>NLP</td><td>SLM 추론에 LLM이 조언하는 비용 효율 틀임.</td></tr>
<tr><td>572</td><td><a href='https://arxiv.org/abs/2612.09097'>Token or Truth? Testing Whether Linear Probes Track Falsity or Affirmation</a></td><td>33</td><td>0</td><td>NLP</td><td>linear probe가 거짓과 긍정 중 무엇을 추적하는지 검증함.</td></tr>
<tr><td>573</td><td><a href='https://arxiv.org/abs/2612.09298'>Once Generated, Many Times Served: Characterizing and Exploiting Content Recycling in Deep Research Agent Inference</a></td><td>33</td><td>0</td><td>NLP</td><td>deep research agent 추론의 콘텐츠 재활용 가속임.</td></tr>
<tr><td>574</td><td><a href='https://arxiv.org/abs/2612.10786'>Data Curation and Stage-wise Policies for RoboSynChallenge 2026</a></td><td>32</td><td>6</td><td>Challenge</td><td>대회용 데이터 정제와 π0.5 fine-tuning 보고임. 특정 dataset 위주임</td></tr>
<tr><td>575</td><td><a href='https://arxiv.org/abs/2612.08046'>Comparing Symbolic Representations for Situation Awareness of Robot Behavior</a></td><td>32</td><td>4</td><td>HRI</td><td>로봇 행동 설명용 기호 표현 비교 사용자 연구임</td></tr>
<tr><td>576</td><td><a href='https://arxiv.org/abs/2612.08047'>FormationSense: Cooperative Anomaly Detection and Resilient Monitoring for Multi-UAV Systems</a></td><td>32</td><td>4</td><td>UAV</td><td>다중 UAV 협력 이상 탐지 시스템임. 학습 기여 제한적임</td></tr>
<tr><td>577</td><td><a href='https://arxiv.org/abs/2612.08832'>How Far Is an IK Solution from the Closest Reachable Pose? Certified Optimality Gaps in Inverse Kinematics</a></td><td>32</td><td>4</td><td>Kinematics</td><td>IK 해의 최적성 격차 인증임. 로봇 이론이나 학습과 거리 있음</td></tr>
<tr><td>578</td><td><a href='https://arxiv.org/abs/2612.09247'>Efficient Task-Space Control of Bellows-Actuated Soft Robotic Arms via Configuration-Aware Prediction</a></td><td>32</td><td>4</td><td>Soft Robot</td><td>bellows 소프트 팔 제어임. 하드웨어 중심임</td></tr>
<tr><td>579</td><td><a href='https://arxiv.org/abs/2612.08133'>PointLink: Where Should Height Enter a BEV Detector?</a></td><td>32</td><td>3</td><td>3D Vision</td><td>BEV LiDAR 검출기 높이 주입 설계로 incremental함.</td></tr>
<tr><td>580</td><td><a href='https://arxiv.org/abs/2612.08176'>Learning LiDAR-Derived Tree Geometry From RGB-D Toward Leaf Area Estimation</a></td><td>32</td><td>3</td><td>3D Vision</td><td>RGB-D에서 LiDAR 수준 나무 기하를 학습하는 농업 응용임.</td></tr>
<tr><td>581</td><td><a href='https://arxiv.org/abs/2612.09508'>UAVLM: A Large-Scale Rule-Augmented UAV Vision-Language Dataset and Edge-Deployable Model Family</a></td><td>32</td><td>3</td><td>Multimodal</td><td>UAV 비전-언어 데이터셋과 edge 모델군 구축이 중심임.</td></tr>
<tr><td>582</td><td><a href='https://arxiv.org/abs/2612.09193'>Beyond Decodability: Understanding LLM-Generated Affective Touch for Human-Robot Interaction</a></td><td>32</td><td>3</td><td>HRI</td><td>LLM이 만든 감정 촉각 패턴 연구임. 사용자 연구 중심임</td></tr>
<tr><td>583</td><td><a href='https://arxiv.org/abs/2612.08494'>Small Lifters Suffice: Virtual Cameras and Online Learning for Cross-Dataset 3D Human Pose Lifting</a></td><td>32</td><td>2</td><td>CV</td><td>소형 3D 포즈 lifting의 cross-dataset 일반화 연구임.</td></tr>
<tr><td>584</td><td><a href='https://arxiv.org/abs/2612.09178'>Echocabulary: Label-Free Text-Queried Localization in Raw Radar</a></td><td>32</td><td>2</td><td>CV</td><td>레이더에서 텍스트 질의 localization을 라벨 없이 수행함.</td></tr>
<tr><td>585</td><td><a href='https://arxiv.org/abs/2612.10383'>RoadSplat: Feed-forward Road Surface Reconstruction with Meshgrid Gaussian</a></td><td>32</td><td>2</td><td>3D Vision</td><td>도로 표면 feed-forward 복원으로 주행 특화임.</td></tr>
<tr><td>586</td><td><a href='https://arxiv.org/abs/2612.10616'>JoyInside-Perception-VL: Two-Stage Predictive-Encoder Self-Distillation for Codec-Based Video-Language Models</a></td><td>32</td><td>2</td><td>Video</td><td>codec 기반 video-language 모델 자기 증류임.</td></tr>
<tr><td>587</td><td><a href='https://arxiv.org/abs/2612.11369'>FootAnchor: Gait-Grounded Metric Scale Refinement for Online 3D Mesh Recovery</a></td><td>32</td><td>2</td><td>3D Vision</td><td>보행 기반 metric scale 보정 인체 mesh 복원임</td></tr>
<tr><td>588</td><td><a href='https://arxiv.org/abs/2612.10360'>A Memory You Can&#x27;t Recall Is No Memory at All: MEMENTO for Query-Agnostic KV Cache Compression in Multi-Turn Inference</a></td><td>32</td><td>2</td><td>NLP</td><td>멀티턴 에이전트 KV cache 압축 메모리임. LLM 한정임</td></tr>
<tr><td>589</td><td><a href='https://arxiv.org/abs/2612.09675'>TopoKin: Multi-agent traffic simulation via topology-guided attention and kinematics-constrained tokenization</a></td><td>32</td><td>2</td><td>Driving</td><td>교통 시뮬레이션 tokenization 개선임. 로봇 직접성 낮음</td></tr>
<tr><td>590</td><td><a href='https://arxiv.org/abs/2612.11085'>PRISM: Prompt-Queried Rotation-Equivariant Representations for Outdoor Point Cloud Registration under Large Rotations</a></td><td>32</td><td>2</td><td>3D Vision</td><td>회전 등변 점군 정합임. 로봇 직접성 낮음</td></tr>
<tr><td>591</td><td><a href='https://arxiv.org/abs/2612.10445'>Anydev-Auto: A Self-Improving System, from Human-in-the-Loop to Fully Automatic. Recursive Self-Improvement for AI Inference Infrastructure</a></td><td>32</td><td>2</td><td>NLP</td><td>Physical AI 추론 인프라를 agent가 자기개선하는 시스템임. 엔지니어링 위주임.</td></tr>
<tr><td>592</td><td><a href='https://arxiv.org/abs/2612.08339'>Adaptive Octree Contouring for Scalable High-Fidelity Mesh Representation</a></td><td>32</td><td>1</td><td>3D Vision</td><td>메시용 적응형 octree 표현과 VAE로 그래픽스 지향임.</td></tr>
<tr><td>593</td><td><a href='https://arxiv.org/abs/2612.08557'>PI-SAE: Aligning Sparse Autoencoders with Shape-Part Concepts for 3D Multimodal Foundation Models</a></td><td>32</td><td>1</td><td>3D Vision</td><td>3D 기반 모델에 sparse autoencoder 해석을 적용함.</td></tr>
<tr><td>594</td><td><a href='https://arxiv.org/abs/2612.08952'>GlanceAttn: Glance-Compensated Sparse Attention for Fast and Accurate Video Diffusion</a></td><td>32</td><td>1</td><td>Video</td><td>video DiT sparse attention 가속으로 incremental함.</td></tr>
<tr><td>595</td><td><a href='https://arxiv.org/abs/2612.10203'>YOYO: Training-Free Revisable Visual Token Compression for Video LLMs</a></td><td>32</td><td>1</td><td>Video</td><td>Video LLM 토큰 압축 training-free 기법임.</td></tr>
<tr><td>596</td><td><a href='https://arxiv.org/abs/2612.10261'>Every Token Counts: Mass-Preserving Visual Token Compression for Video LLMs</a></td><td>32</td><td>1</td><td>Video</td><td>Video-LLM 토큰 압축 기법임.</td></tr>
<tr><td>597</td><td><a href='https://arxiv.org/abs/2612.10406'>Text-Residual Visual Token Pruning for Efficient Vision-Language Models via Reinforcement Learning</a></td><td>32</td><td>1</td><td>Multimodal</td><td>RL로 text-residual 시각 토큰 pruning을 학습함.</td></tr>
<tr><td>598</td><td><a href='https://arxiv.org/abs/2612.10824'>PMVSplat: Pyramidal Multi-View Stereo-Based Generalizable 3D Gaussian Splatting</a></td><td>32</td><td>1</td><td>3D Vision</td><td>pyramid MVS 기반 generalizable 3DGS임.</td></tr>
<tr><td>599</td><td><a href='https://arxiv.org/abs/2612.11009'>AGORA: Actor-centric Graph Organization for Relational Activities</a></td><td>32</td><td>1</td><td>CV</td><td>군중 활동 탐지 actor 그래프임. 로봇 연결 약함</td></tr>
<tr><td>600</td><td><a href='https://arxiv.org/abs/2612.11698'>Fantastic Tokens and Where to Edit Them: Fast, Faithful Editing with Sparse Edit Maps</a></td><td>32</td><td>1</td><td>Generative</td><td>sparse edit map 기반 빠른 편집임</td></tr>
<tr><td>601</td><td><a href='https://arxiv.org/abs/2612.08768'>Computationally Efficient Reinforcement Learning under Linear Bellman Completeness</a></td><td>32</td><td>1</td><td>RL</td><td>선형 Bellman completeness 하 계산 효율 RL 이론임</td></tr>
<tr><td>602</td><td><a href='https://arxiv.org/abs/2612.09207'>MERLIN: A Benchmark for Adversarial Decision-Making under Imperfect Information</a></td><td>32</td><td>1</td><td>RL</td><td>적대적 불완전정보 RL 벤치마크임</td></tr>
<tr><td>603</td><td><a href='https://arxiv.org/abs/2612.10304'>Straight Flows on Curved Spaces: Optimal Couplings and Spectral Chords for Riemannian Flow Matching</a></td><td>32</td><td>1</td><td>Generative</td><td>Riemannian flow matching 최적 coupling임</td></tr>
<tr><td>604</td><td><a href='https://arxiv.org/abs/2612.07999'>DECAL: A Consistency and Decomposition Theory for Aspect-Level Alignment Evaluation of Multi-Modal Image Generation</a></td><td>32</td><td>1</td><td>Image Gen</td><td>이미지 생성 평가 VLM judge 이론임. 로봇 무관함</td></tr>
<tr><td>605</td><td><a href='https://arxiv.org/abs/2612.08011'>TraceGate: Cross-Runtime Trace Normalization and Layered Quality Gates for Local Agents</a></td><td>32</td><td>1</td><td>NLP</td><td>agent 실행 trace 정규화와 품질 gate임. 과정 평가 관점은 있으나 시스템 도구 성격임.</td></tr>
<tr><td>606</td><td><a href='https://arxiv.org/abs/2612.10918'>Looped Conditioning for Generative Image Restoration</a></td><td>32</td><td>0</td><td>CV</td><td>frozen generator에 대한 이미지 복원 task interface임. 로봇 무관</td></tr>
<tr><td>607</td><td><a href='https://arxiv.org/abs/2612.08461'>Causally De-duplicated On-Policy Distillation</a></td><td>32</td><td>0</td><td>NLP</td><td>인과적 중복 제거 on-policy 증류임</td></tr>
<tr><td>608</td><td><a href='https://arxiv.org/abs/2612.08480'>SN-Bridge: Stabilizing Off-Policy LLM Reinforcement Learning via Joint Self-Normalization</a></td><td>32</td><td>0</td><td>RL</td><td>비동기 LLM RL 안정화임. LLM 한정임</td></tr>
<tr><td>609</td><td><a href='https://arxiv.org/abs/2612.08568'>Escaping Policy Contraction: Contraction-Aware PPO (CaPPO) for Stable Language Model Fine-Tuning</a></td><td>32</td><td>0</td><td>RL</td><td>PPO policy contraction 완화임. LLM 중심임</td></tr>
<tr><td>610</td><td><a href='https://arxiv.org/abs/2612.10449'>Teaching through Trajectories: Shaping Student Reasoning with On-Policy Distillation</a></td><td>32</td><td>0</td><td>NLP</td><td>on-policy distillation 궤적 shaping임</td></tr>
<tr><td>611</td><td><a href='https://arxiv.org/abs/2612.08167'>Learning Set-Valued Generation for Language Models through Structured Deliberation and Attribution</a></td><td>32</td><td>0</td><td>LLM RL</td><td>set-valued 생성 RL임. 로봇 무관함</td></tr>
<tr><td>612</td><td><a href='https://arxiv.org/abs/2612.09804'>Freeze the Claim, Adapt the Evidence Workflow: Fine-Grained Fact Verification with Multi-Agent Systems</a></td><td>32</td><td>0</td><td>NLP</td><td>claim을 고정한 multi-agent 사실 검증 workflow임.</td></tr>
<tr><td>613</td><td><a href='https://arxiv.org/abs/2612.10296'>Strong Post-Training from Permissive, Reasoning-Dominant, Web-Scale Pretraining</a></td><td>32</td><td>0</td><td>NLP</td><td>permissive pretraining 데이터 구성 비교로 data 중심임.</td></tr>
<tr><td>614</td><td><a href='https://arxiv.org/abs/2612.10638'>Student-Aware Distillation for Retrieval-Augmented Generation via Joint Fine-Tuning</a></td><td>32</td><td>0</td><td>NLP</td><td>RAG 지식 증류에 student 인식 joint fine-tuning을 더한 방법임.</td></tr>
<tr><td>615</td><td><a href='https://arxiv.org/abs/2612.11042'>TAIL: Efficient Task-Specific Fine-Tuning Data Selection via Token-Level Attention-Guided In-Context Learning</a></td><td>32</td><td>0</td><td>NLP</td><td>attention 기반 fine-tuning 데이터 선택으로 incremental함.</td></tr>
<tr><td>616</td><td><a href='https://arxiv.org/abs/2612.08372'>Execution Fragility in LLM Inference: Margin-Displacement Geometry and Strong Baselines for Diversity-Driven Robustness Search</a></td><td>32</td><td>0</td><td>NLP</td><td>LLM 추론 실행 취약성의 기하적 분석임.</td></tr>
<tr><td>617</td><td><a href='https://arxiv.org/abs/2612.08716'>Narrowing LLM Capabilities: Principles, Trade-Offs and Safety</a></td><td>32</td><td>0</td><td>NLP</td><td>LLM 전문화 시 손상과 수리 관점 분석임.</td></tr>
<tr><td>618</td><td><a href='https://arxiv.org/abs/2612.09862'>CHASE: Conformal Heuristic Search for Multi-hop Evidence Retrieval on Knowledge Graphs</a></td><td>32</td><td>0</td><td>NLP</td><td>지식 그래프 다중 hop 검색에 conformal 보장을 줌.</td></tr>
<tr><td>619</td><td><a href='https://arxiv.org/abs/2612.11321'>TriCal: Joint Risk-Controlled Calibration of Sampling and Prediction Sets for Open-Ended Language Generation</a></td><td>32</td><td>0</td><td>NLP</td><td>샘플링과 prediction set의 joint conformal 보정임.</td></tr>
<tr><td>620</td><td><a href='https://arxiv.org/abs/2612.09286'>An Infrastructure Independent Autonomous Software Stack for Resilient Navigation in Connectivity-Denied Environments</a></td><td>30</td><td>5</td><td>Navigation</td><td>연결 불가 환경 자율 소프트웨어 스택임. 시스템 통합 중심임</td></tr>
<tr><td>621</td><td><a href='https://arxiv.org/abs/2612.08049'>Specification Choices for Egocentric SLAM Capture Devices: A Replay Study</a></td><td>30</td><td>4</td><td>SLAM</td><td>egocentric 장치 사양에 따른 SLAM 재생 연구임. 공학적 분석임</td></tr>
<tr><td>622</td><td><a href='https://arxiv.org/abs/2612.11540'>Spinning Sidewinding: Gravity-Assisted Rolling for Rapid Snake Robot Locomotion</a></td><td>30</td><td>4</td><td>Robot Locomotion</td><td>중력 보조 구르기 뱀 로봇 이동임. 하드웨어 중심임</td></tr>
<tr><td>623</td><td><a href='https://arxiv.org/abs/2612.11133'>TSDF Surface Verification in Stereo SLAM</a></td><td>30</td><td>3</td><td>3D Vision</td><td>스테레오 SLAM의 TSDF 표면 검증 측정임. 작은 평가 연구임</td></tr>
<tr><td>624</td><td><a href='https://arxiv.org/abs/2612.08040'>Distal-Stable Beam for Continuum Robots</a></td><td>30</td><td>3</td><td>Robot Mechanism</td><td>continuum robot 말단 안정 beam 설계임. 학습 요소 없음</td></tr>
<tr><td>625</td><td><a href='https://arxiv.org/abs/2612.08524'>EMG-Robust: A Lightweight Stress-Testing Toolkit for EMG-Based Human-Robot Interfaces</a></td><td>30</td><td>3</td><td>HRI</td><td>EMG 인터페이스 스트레스 테스트 툴킷임. 도구 성격임</td></tr>
<tr><td>626</td><td><a href='https://arxiv.org/abs/2612.08944'>VisNet: Projective Geometry-View Fusion for Point Cloud Visibility</a></td><td>30</td><td>2</td><td>3D Vision</td><td>점군 가시성 예측에 기하와 뷰 융합을 씀.</td></tr>
<tr><td>627</td><td><a href='https://arxiv.org/abs/2612.10082'>RePDepth: Redesigning Lightweight Monocular Depth Estimation Beyond Straightforward Scaling</a></td><td>30</td><td>2</td><td>3D Vision</td><td>경량 단안 깊이 추정 구조 재설계임.</td></tr>
<tr><td>628</td><td><a href='https://arxiv.org/abs/2612.10300'>FALD-Stereo: Frequency-Aware Low-Rank Distillation for Efficient Stereo Matching</a></td><td>30</td><td>2</td><td>3D Vision</td><td>경량 stereo matching 증류임.</td></tr>
<tr><td>629</td><td><a href='https://arxiv.org/abs/2612.08702'>A Structural Theory of Actor-Critic Decoupling in Federated Offline Reinforcement Learning</a></td><td>30</td><td>2</td><td>RL</td><td>federated offline RL의 actor-critic 분리 이론임</td></tr>
<tr><td>630</td><td><a href='https://arxiv.org/abs/2612.11081'>SHARD: Sub-Transformer Harnessing for Adaptive Resource-Aware Deployment</a></td><td>30</td><td>2</td><td>Efficiency</td><td>edge ViT 자원 적응형 배포 연구임. 점진적 공학 성격임</td></tr>
<tr><td>631</td><td><a href='https://arxiv.org/abs/2612.11664'>PIC-VAE: A Physics-Informed Causal Variational Autoencoder for Real-Time Anomaly Detection</a></td><td>30</td><td>2</td><td>Anomaly</td><td>물리 기반 causal VAE 이상 탐지임. 로봇 연결 약함</td></tr>
<tr><td>632</td><td><a href='https://arxiv.org/abs/2612.10538'>LoRa-MOS: Density-Decay-Robust LiDAR Moving Object Segmentation via Logarithmic Spatial Representation and Range-Balanced Learning</a></td><td>30</td><td>2</td><td>LiDAR</td><td>LiDAR 이동 물체 분할임. 주행 인지 개선 수준임</td></tr>
<tr><td>633</td><td><a href='https://arxiv.org/abs/2612.10540'>X-MOS: A Heterogeneous Cross-LiDAR Generalization Framework for Moving Object Segmentation</a></td><td>30</td><td>2</td><td>LiDAR</td><td>LiDAR 간 일반화 이동 물체 분할임. 도메인 적응 수준임</td></tr>
<tr><td>634</td><td><a href='https://arxiv.org/abs/2612.08125'>You Only Look Focused: Detector-Guided Region Allocation and Geometry-Driven Global Suppression</a></td><td>30</td><td>1</td><td>CV</td><td>고해상도 detection용 영역 할당 기법으로 incremental함.</td></tr>
<tr><td>635</td><td><a href='https://arxiv.org/abs/2612.08148'>SCOPE: Support-Conditioned Planning for Efficient Image Editing</a></td><td>30</td><td>1</td><td>Generative</td><td>이미지 편집 가속용 영역 계획으로 incremental함.</td></tr>
<tr><td>636</td><td><a href='https://arxiv.org/abs/2612.08223'>WireDiT: A Vertex-Slot Diffusion Transformer for 3D Wireframe Reconstruction</a></td><td>30</td><td>1</td><td>3D Vision</td><td>건물 wireframe 재구성용 diffusion transformer로 도메인 특화임.</td></tr>
<tr><td>637</td><td><a href='https://arxiv.org/abs/2612.08901'>Pair2Scene: Training-Free Composition of Diffusion Priors for Multi-Person Motion Synthesis</a></td><td>30</td><td>1</td><td>Generative</td><td>pretrained 2인 모션 diffusion을 training-free 다인 합성으로 확장함.</td></tr>
<tr><td>638</td><td><a href='https://arxiv.org/abs/2612.09221'>TASC: Sparse Attention for Video Diffusion with User-Specified Speedup Targets</a></td><td>30</td><td>1</td><td>Video</td><td>목표 가속비를 지정하는 video DiT sparse attention임.</td></tr>
<tr><td>639</td><td><a href='https://arxiv.org/abs/2612.09374'>CamPrompt: Camera-Controlled Video-to-Video Generation from Text Prompt</a></td><td>30</td><td>1</td><td>Video</td><td>텍스트로 카메라 움직임을 제어하는 video 생성임.</td></tr>
<tr><td>640</td><td><a href='https://arxiv.org/abs/2612.09996'>A Graphical Framework for Knowledge Exchange Between Humans and Neural Networks</a></td><td>30</td><td>1</td><td>LG</td><td>사람과 신경망의 지식 교환 그래프 프레임워크임.</td></tr>
<tr><td>641</td><td><a href='https://arxiv.org/abs/2612.10361'>How Far Should a VLM Rely on the Query? Calibrating the Reliability of Query Relevance for Visual Token Pruning</a></td><td>30</td><td>1</td><td>Multimodal</td><td>VLM 시각 토큰 pruning에서 query 신뢰도를 보정함.</td></tr>
<tr><td>642</td><td><a href='https://arxiv.org/abs/2612.10391'>FlashVoro: Fast and Memory-Efficient Training and Inference for Power Foam</a></td><td>30</td><td>1</td><td>3D Vision</td><td>Power Foam 학습·추론 커널 최적화임.</td></tr>
<tr><td>643</td><td><a href='https://arxiv.org/abs/2612.10607'>Compact CSG Abstraction of 3D Shapes with Differentiable Half-Space Primitives</a></td><td>30</td><td>1</td><td>3D Vision</td><td>미분 가능 half-space CSG로 형상을 추상화함.</td></tr>
<tr><td>644</td><td><a href='https://arxiv.org/abs/2612.10655'>SparCity: Grounding 3D Generative Priors with Sparse Satellite Observations for Training-Free City-Scale Gaussian Splatting</a></td><td>30</td><td>1</td><td>3D Vision</td><td>위성 영상 기반 도시 규모 3DGS 복원임.</td></tr>
<tr><td>645</td><td><a href='https://arxiv.org/abs/2612.10864'>DMVA-GS: Depth-guided Generalizable 3D Gaussian Splatting with Multi-scale Voxel Attention Fusion</a></td><td>30</td><td>1</td><td>3D Vision</td><td>depth 유도 generalizable 3DGS임.</td></tr>
<tr><td>646</td><td><a href='https://arxiv.org/abs/2612.10905'>Beyond Class Balance: Concept-Aware Coreset Selection for Object Detection</a></td><td>30</td><td>1</td><td>CV</td><td>detection용 coreset 선택임. incremental 기여이고 로봇 연결 약함</td></tr>
<tr><td>647</td><td><a href='https://arxiv.org/abs/2612.10974'>Evaluation of a Cross-Domain SSL-Pretrained Point-Cloud Encoder on Aerial LiDAR</a></td><td>30</td><td>1</td><td>3D Vision</td><td>항공 LiDAR에서 SSL 사전학습 encoder 평가임. 평가 위주 기여임</td></tr>
<tr><td>648</td><td><a href='https://arxiv.org/abs/2612.11060'>Learning to Match Latent Features for Object-Level Scanpath Prediction</a></td><td>30</td><td>1</td><td>CV</td><td>객체 수준 scanpath 예측임. 로봇 연결 약함</td></tr>
<tr><td>649</td><td><a href='https://arxiv.org/abs/2612.11071'>LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction</a></td><td>30</td><td>1</td><td>Video</td><td>영화 제작용 agentic 비디오 프레임워크임. 로봇 연결 약함</td></tr>
<tr><td>650</td><td><a href='https://arxiv.org/abs/2612.11546'>Surface-Structured Deformation Graphs for Dynamic 3D Gaussian Splatting in Colonoscopy</a></td><td>30</td><td>1</td><td>3D Vision</td><td>대장내시경 동적 3DGS 변형 그래프임. 의료 도메인임</td></tr>
<tr><td>651</td><td><a href='https://arxiv.org/abs/2612.10844'>IPD: Iterative-Prompt Distillation for Online Domain Adaptation</a></td><td>30</td><td>1</td><td>NLP</td><td>prompt 증류 기반 온라인 domain 적응 연구임. 로봇 관련 낮음</td></tr>
<tr><td>652</td><td><a href='https://arxiv.org/abs/2612.11064'>Beyond Chance: Measuring and Reducing Within-Task Forgetting in RLVR</a></td><td>30</td><td>1</td><td>LLM RL</td><td>RLVR 내 forgetting 측정 연구임. 로봇 관련 낮음</td></tr>
<tr><td>653</td><td><a href='https://arxiv.org/abs/2612.11172'>Q-Filtered Decoding: Tuning LLMs While Retaining Their Strengths</a></td><td>30</td><td>1</td><td>LLM</td><td>decoding 단계 Q-filter로 LLM 튜닝임. 로봇 관련 낮음</td></tr>
<tr><td>654</td><td><a href='https://arxiv.org/abs/2612.11262'>Universality in LLM representations</a></td><td>30</td><td>1</td><td>LLM</td><td>LLM 표현 보편성 분석임. 로봇 무관함</td></tr>
<tr><td>655</td><td><a href='https://arxiv.org/abs/2612.11493'>Non-Myopic Multi-Fidelity Bayesian Optimization via Direct Regret Optimization</a></td><td>30</td><td>1</td><td>BO</td><td>multi-fidelity Bayesian optimization 방법임. 로봇 연결 약함</td></tr>
<tr><td>656</td><td><a href='https://arxiv.org/abs/2612.10184'>GraphToolBench: Benchmarking LLMs for Sequential Graph Comprehension and Conflict Identification in Tool Learning</a></td><td>30</td><td>1</td><td>NLP</td><td>tool learning의 graph 이해 benchmark로 평가 위주임.</td></tr>
<tr><td>657</td><td><a href='https://arxiv.org/abs/2612.08826'>PIPA: Profile-Inferred Personalization Adaptation for Proactive Agent</a></td><td>30</td><td>1</td><td>NLP</td><td>사용자 profile 추정 기반 proactive agent임.</td></tr>
<tr><td>658</td><td><a href='https://arxiv.org/abs/2612.08993'>When Not to Exploit: LLM Poker Agents with Hierarchical Opponent Memory and Confidence Gates</a></td><td>30</td><td>1</td><td>NLP</td><td>포커 LLM agent의 상대 기억과 신뢰도 gate임.</td></tr>
<tr><td>659</td><td><a href='https://arxiv.org/abs/2612.08149'>The Shape of Speculation: Efficient Draft Topology for Speculative Jacobi Decoding in Autoregressive Image Generation</a></td><td>30</td><td>0</td><td>Generative</td><td>autoregressive 이미지 생성 speculative decoding 토폴로지 개선임.</td></tr>
<tr><td>660</td><td><a href='https://arxiv.org/abs/2612.08166'>Stably Wrong: Temporal Filtering Stabilises Hallucination in Generative Video Super-Resolution</a></td><td>30</td><td>0</td><td>Video</td><td>생성형 video SR의 시간 필터링이 환각을 고착시킴을 보이는 분석임.</td></tr>
<tr><td>661</td><td><a href='https://arxiv.org/abs/2612.08199'>AVANT: Agentic Audio-Video Editing with Attention Control</a></td><td>30</td><td>0</td><td>Video</td><td>오디오-비디오 편집 agent로 로봇과 무관함.</td></tr>
<tr><td>662</td><td><a href='https://arxiv.org/abs/2612.08204'>Be Precise: Enriching Pretrained Generators with Structured Attribute Control</a></td><td>30</td><td>0</td><td>Generative</td><td>생성 모델의 구조적 속성 제어로 로봇과 거리 있음.</td></tr>
<tr><td>663</td><td><a href='https://arxiv.org/abs/2612.08704'>RouteUp: Routing-Aligned Upcycling of Diffusion Transformers into Mixture-of-Experts Models for Visual Generation</a></td><td>30</td><td>0</td><td>Generative</td><td>DiT를 MoE로 upcycling하는 효율 기법임.</td></tr>
<tr><td>664</td><td><a href='https://arxiv.org/abs/2612.09643'>DuoRAE: Bridging Semantics and Reconstruction for Image Generation</a></td><td>30</td><td>0</td><td>Generative</td><td>representation autoencoder 재구성 보완 기법임.</td></tr>
<tr><td>665</td><td><a href='https://arxiv.org/abs/2612.10879'>Noise Forcing: Noise-Aware Teacher Supervision for Few-Step Visual Generation</a></td><td>30</td><td>0</td><td>Generative</td><td>few-step 증류 noise 정렬 기법임.</td></tr>
<tr><td>666</td><td><a href='https://arxiv.org/abs/2612.10998'>MSESpace: Benchmarking Multi-Shot Video Editing</a></td><td>30</td><td>0</td><td>Video</td><td>멀티샷 비디오 편집 벤치마크임. 로봇 무관</td></tr>
<tr><td>667</td><td><a href='https://arxiv.org/abs/2612.11545'>SpyCraft: Learning Image Retouching Agents through Asymmetric-Information Self-Play</a></td><td>30</td><td>0</td><td>RL</td><td>이미지 보정 에이전트 self-play임. 로봇 무관</td></tr>
<tr><td>668</td><td><a href='https://arxiv.org/abs/2612.08429'>Activation Steering Is a Data Problem</a></td><td>30</td><td>0</td><td>NLP</td><td>activation steering 데이터 분석임</td></tr>
<tr><td>669</td><td><a href='https://arxiv.org/abs/2612.08976'>Transport KL: Sampler-Side Regularization for Off-Policy Language Model Reinforcement Learning</a></td><td>30</td><td>0</td><td>RL</td><td>비동기 LLM RL sampler 쪽 KL 정규화임</td></tr>
<tr><td>670</td><td><a href='https://arxiv.org/abs/2612.09047'>Commit Then Explore: Early Answer Decodability and Reduced Late-Chain Causal Influence in Reasoning Models</a></td><td>30</td><td>0</td><td>NLP</td><td>추론 모델 early commit 분석임</td></tr>
<tr><td>671</td><td><a href='https://arxiv.org/abs/2612.09310'>ECOS: Exploration-Calibrated On-Policy Self-Distillation</a></td><td>30</td><td>0</td><td>NLP</td><td>on-policy self-distillation exploration 보정임</td></tr>
<tr><td>672</td><td><a href='https://arxiv.org/abs/2612.08325'>prompt2adapter: From a Task Description to a System 1.5 Adapter</a></td><td>30</td><td>0</td><td>LLM</td><td>task에서 LoRA adapter를 생성함. 로봇 무관함</td></tr>
<tr><td>673</td><td><a href='https://arxiv.org/abs/2612.08555'>Representing Text for Continuous Diffusion Language Models</a></td><td>30</td><td>0</td><td>Diffusion LM</td><td>연속 diffusion 언어 모델 표현 연구임. 로봇 무관함</td></tr>
<tr><td>674</td><td><a href='https://arxiv.org/abs/2612.08718'>How Much of Post-Training Is an Input?</a></td><td>30</td><td>0</td><td>LLM</td><td>post-training이 입력으로 표현 가능한 정도를 측정함. 로봇 무관함</td></tr>
<tr><td>675</td><td><a href='https://arxiv.org/abs/2612.08728'>Solar Delta Attention: Channel-Grouped Decay Gates for Chunkwise Delta-Rule Linear Attention</a></td><td>30</td><td>0</td><td>Architecture</td><td>linear attention decay gate 개선임. 로봇 무관함</td></tr>
<tr><td>676</td><td><a href='https://arxiv.org/abs/2612.09093'>Long-Form Knowledge Graph-to-Text Generation</a></td><td>30</td><td>0</td><td>NLP</td><td>KG-to-text 장문 생성 benchmark 구축 위주로 로봇 관련성 없음.</td></tr>
<tr><td>677</td><td><a href='https://arxiv.org/abs/2612.09395'>TradeCraft: What Decision Processes Set Profitable Trading Agents Apart?</a></td><td>30</td><td>0</td><td>NLP</td><td>trading agent 의사결정 과정 분석으로 금융 도메인임.</td></tr>
<tr><td>678</td><td><a href='https://arxiv.org/abs/2612.09404'>Self-Correcting Extraction from Handwritten Forms via External Verifiers</a></td><td>30</td><td>0</td><td>NLP</td><td>손글씨 양식 추출에 외부 verifier로 자기 교정함. 응용 중심임.</td></tr>
<tr><td>679</td><td><a href='https://arxiv.org/abs/2612.09949'>RECAST: Context-Aware Forecast Revision via Large Language Models</a></td><td>30</td><td>0</td><td>LG</td><td>텍스트 문맥으로 시계열 예측을 수정하는 방법으로 로봇과 무관함.</td></tr>
<tr><td>680</td><td><a href='https://arxiv.org/abs/2612.10031'>Is AI Interpretability Out of Control? Mapping and Auditing Methodological Risks</a></td><td>30</td><td>0</td><td>NLP</td><td>interpretability 방법의 위험을 지도화한 메타 분석임.</td></tr>
<tr><td>681</td><td><a href='https://arxiv.org/abs/2612.10091'>Tokens in the Bank: Cumulative Deadlines and Slack Reserves for Chunked-Prefill LLM Serving</a></td><td>30</td><td>0</td><td>NLP</td><td>chunked-prefill serving의 deadline 스케줄링으로 시스템 최적화임.</td></tr>
<tr><td>682</td><td><a href='https://arxiv.org/abs/2612.10157'>Roger? Probabilistic Certificates for Safety-Critical ATC Speech Recognition</a></td><td>30</td><td>0</td><td>NLP</td><td>ATC 음성 인식의 확률적 인증으로 안전 응용이나 로봇과 무관함.</td></tr>
<tr><td>683</td><td><a href='https://arxiv.org/abs/2612.10623'>HARLEY: Measuring single-turn misalignment under user pressure with matched controls</a></td><td>30</td><td>0</td><td>NLP</td><td>사용자 압박 하의 misalignment 측정 benchmark임.</td></tr>
<tr><td>684</td><td><a href='https://arxiv.org/abs/2612.10920'>MemMESC: An Emotional Schema Memory Framework for Multimodal Emotional Support Conversation</a></td><td>30</td><td>0</td><td>NLP</td><td>감정 지원 대화용 schema 기억 틀로 로봇과 무관함.</td></tr>
<tr><td>685</td><td><a href='https://arxiv.org/abs/2612.10937'>JudgeFolio: Weighting LLM Judges Like a Portfolio with Training Priors Across Labeling Budgets</a></td><td>30</td><td>0</td><td>NLP</td><td>LLM judge를 portfolio로 가중하는 방법임.</td></tr>
<tr><td>686</td><td><a href='https://arxiv.org/abs/2612.08240'>A Common Decomposition of Errors in User Simulation</a></td><td>30</td><td>0</td><td>AI</td><td>사용자 시뮬레이션 오류를 분해하는 틀임.</td></tr>
<tr><td>687</td><td><a href='https://arxiv.org/abs/2612.08466'>BadCoEvo: Backdooring Skill-Policy Co-Evolving Agents via Environment Interface Manipulation</a></td><td>30</td><td>0</td><td>NLP</td><td>skill-policy co-evolving agent의 backdoor 공격 연구임.</td></tr>
<tr><td>688</td><td><a href='https://arxiv.org/abs/2612.08656'>When FLOP-based Latency Rankings Reverse Across Accelerator Generations</a></td><td>30</td><td>0</td><td>LG</td><td>FLOP 기반 latency 순위가 가속기 세대에서 뒤집힘을 보인 분석임.</td></tr>
<tr><td>689</td><td><a href='https://arxiv.org/abs/2612.09457'>Simulating the Patient, Not Just the Population: Aligning Autoregressive Patient Simulators for Clinical Faithfulness</a></td><td>30</td><td>0</td><td>LG</td><td>환자 simulator의 임상 충실도 정렬임.</td></tr>
<tr><td>690</td><td><a href='https://arxiv.org/abs/2612.09954'>More Than Just a Model: Evaluating the Effect of Agent Harnesses on Safety</a></td><td>30</td><td>0</td><td>NLP</td><td>agent harness가 안전에 미치는 영향 평가임.</td></tr>
<tr><td>691</td><td><a href='https://arxiv.org/abs/2612.10185'>Compressed Yet More Agreeable? Evaluating and Understanding Impact of Quantization on Sycophancy in Large Language Models</a></td><td>30</td><td>0</td><td>NLP</td><td>quantization이 sycophancy에 미치는 영향 평가임.</td></tr>
<tr><td>692</td><td><a href='https://arxiv.org/abs/2612.10955'>CrossReplay: Prefix Caching Across Hybrid Language Models</a></td><td>30</td><td>0</td><td>NLP</td><td>hybrid LM 간 prefix cache 이전임.</td></tr>
<tr><td>693</td><td><a href='https://arxiv.org/abs/2612.11587'>The Evolution of the Artificial Pin Factory: Selection Spreads a Division of Labor Among Large Language-Model Agents Where It Pays</a></td><td>30</td><td>0</td><td>NLP</td><td>LLM agent 분업의 진화를 선택 실험으로 분석함.</td></tr>
<tr><td>694</td><td><a href='https://arxiv.org/abs/2612.11641'>The Trace of a Lucky Answer: Measuring Confidence on Chain-Following Tasks</a></td><td>30</td><td>0</td><td>NLP</td><td>chain 추종 과제에서 confidence 분석임.</td></tr>
<tr><td>695</td><td><a href='https://arxiv.org/abs/2612.08579'>Room-Mapping Robot: Comparing Frontier, RL and LLM Exploration</a></td><td>28</td><td>4</td><td>Navigation</td><td>저가 로봇의 탐색 방식 세 가지 비교임. 소규모 실험임</td></tr>
<tr><td>696</td><td><a href='https://arxiv.org/abs/2612.09481'>Rack-to-Bin Hierarchical Localization and Visual Refinement for Autonomous UAV Warehouse Inspection</a></td><td>28</td><td>4</td><td>UAV</td><td>창고 UAV 위치 추정 시스템임. 통합 공학임</td></tr>
<tr><td>697</td><td><a href='https://arxiv.org/abs/2612.08041'>Geometric Suppression of Passive S-shaped Deformation for Stiffness Enhancement in Rod-Driven Continuum Robots</a></td><td>28</td><td>3</td><td>Robot Mechanism</td><td>rod 구동 continuum robot 강성 향상 기구 연구임</td></tr>
<tr><td>698</td><td><a href='https://arxiv.org/abs/2612.08327'>Online Motion Similarity Assessment of Robot-Guided Arm Imitation for Children with Autism Spectrum Disorder</a></td><td>28</td><td>3</td><td>HRI</td><td>자폐 아동 모방 평가용 DTW 변형임. 응용 특화임</td></tr>
<tr><td>699</td><td><a href='https://arxiv.org/abs/2612.09630'>PAI-Router: A MaaS Platform for Universal Physical AI</a></td><td>28</td><td>3</td><td>Platform</td><td>물리 AI API 라우팅 플랫폼임. 소프트웨어 공학임</td></tr>
<tr><td>700</td><td><a href='https://arxiv.org/abs/2612.09474'>SAMCAD: Text-guided understanding of CAD Drawings across raster and vector modalities</a></td><td>28</td><td>2</td><td>CV</td><td>CAD 도면의 text-guided 이해임.</td></tr>
<tr><td>701</td><td><a href='https://arxiv.org/abs/2612.10279'>Temporally Enhanced Global 3D Human Pose Estimation from Radar Point Clouds</a></td><td>28</td><td>2</td><td>3D Vision</td><td>mmWave 레이더 점군 기반 인체 포즈 추정임.</td></tr>
<tr><td>702</td><td><a href='https://arxiv.org/abs/2612.11451'>Online Learning of Driver-Preferred Lateral References for Personalized Automated Driving</a></td><td>28</td><td>2</td><td>Driving</td><td>운전자 선호 횡방향 경로 온라인 학습임. 주행 개인화임</td></tr>
<tr><td>703</td><td><a href='https://arxiv.org/abs/2612.08150'>Drones are lines: a training-free geometric prior for real-time tiny UAV segmentation in event streams</a></td><td>28</td><td>1</td><td>CV</td><td>이벤트 카메라 드론 분할용 training-free 기하 prior로 도메인 특화임.</td></tr>
<tr><td>704</td><td><a href='https://arxiv.org/abs/2612.08164'>DAH-GS: Degradation-Aware Hyperspectral Gaussian Splatting from Compressive Spectral Measurements</a></td><td>28</td><td>1</td><td>3D Vision</td><td>초분광 3DGS 응용으로 incremental함.</td></tr>
<tr><td>705</td><td><a href='https://arxiv.org/abs/2612.08468'>Privacy-Preserving Video Understanding with Small Vision-Language Models</a></td><td>28</td><td>1</td><td>Video</td><td>스마트홈 소형 VLM의 프라이버시 보존 영상 이해임.</td></tr>
<tr><td>706</td><td><a href='https://arxiv.org/abs/2612.08699'>Ordinally Referenced Image Editing: ORIE-Bench and the MorEdit Verification-Guided Agent</a></td><td>28</td><td>1</td><td>CV</td><td>반복 객체 중 지정 인스턴스 편집 벤치마크로 로봇과 거리 있음.</td></tr>
<tr><td>707</td><td><a href='https://arxiv.org/abs/2612.08738'>What Should We Generate for UAV Detection?</a></td><td>28</td><td>1</td><td>CV</td><td>UAV 검출 증강 선택 기법으로 도메인 특화임.</td></tr>
<tr><td>708</td><td><a href='https://arxiv.org/abs/2612.09282'>Beyond People and Vehicles: Generalizable Video Re-Identification of Everyday Objects</a></td><td>28</td><td>1</td><td>CV</td><td>일반 객체 video ReID 기법임.</td></tr>
<tr><td>709</td><td><a href='https://arxiv.org/abs/2612.09472'>Seeing Together, Reasoning Apart: Decoupled Key-Value Construction for Training-Free Video Anomaly Detection</a></td><td>28</td><td>1</td><td>Video</td><td>training-free video 이상 탐지 KV 구성임.</td></tr>
<tr><td>710</td><td><a href='https://arxiv.org/abs/2612.09485'>Marginalizing Temporal Answers for Training-Free Video Anomaly Detection</a></td><td>28</td><td>1</td><td>Video</td><td>training-free video 이상 탐지에서 시간 답변을 marginalize함.</td></tr>
<tr><td>711</td><td><a href='https://arxiv.org/abs/2612.10776'>VidCADeau: Operation-Grounded Video-to-CAD Generation with Human-Derived Camera Motion</a></td><td>28</td><td>1</td><td>3D Vision</td><td>영상에서 조작 단위 CAD 프로그램을 생성함.</td></tr>
<tr><td>712</td><td><a href='https://arxiv.org/abs/2612.10826'>PLD-Prune: Training-Free Visual Token Reduction via Pseudo-Label-Guided Logit Decomposition</a></td><td>28</td><td>1</td><td>Multimodal</td><td>VLM 시각 토큰 pruning 기법임.</td></tr>
<tr><td>713</td><td><a href='https://arxiv.org/abs/2612.10987'>TRACE: Training-Free Visual Anomaly Detection and Root-Cause Explanation for Multivariate Time Series</a></td><td>28</td><td>1</td><td>LG</td><td>시계열 이상 탐지 및 원인 설명임. 로봇 연결 약함</td></tr>
<tr><td>714</td><td><a href='https://arxiv.org/abs/2612.11157'>FuseBack: Fusion-to-Encoder Feedback for RGB-IR Object Detection</a></td><td>28</td><td>1</td><td>CV</td><td>RGB-IR 검출 feedback 구조임. 작은 module 수준임</td></tr>
<tr><td>715</td><td><a href='https://arxiv.org/abs/2612.11223'>StructGeo: Beyond Element Similarity via Scene Structure Consistency for UAV-Satellite Geo-Localization</a></td><td>28</td><td>1</td><td>CV</td><td>UAV-위성 지오로컬라이제이션 구조 일관성임</td></tr>
<tr><td>716</td><td><a href='https://arxiv.org/abs/2612.09719'>Coarse complexity hides long-lived memory in confined non-commutative random walks</a></td><td>28</td><td>1</td><td>LG</td><td>에이전트 요약 상태가 숨기는 장기 메모리를 이론으로 분석함</td></tr>
<tr><td>717</td><td><a href='https://arxiv.org/abs/2612.10032'>Generative Couplings via Majorization-Minimization</a></td><td>28</td><td>1</td><td>Generative</td><td>coupling 공간 MM 기반 생성 모델 이론임</td></tr>
<tr><td>718</td><td><a href='https://arxiv.org/abs/2612.10231'>Graph2Hyper: On-the-Fly Predictor Synthesis with One Hypernetwork for Drifting Graph Streams</a></td><td>28</td><td>1</td><td>LG</td><td>drift 그래프 스트림용 hypernetwork임. continual 학습 요소는 있음</td></tr>
<tr><td>719</td><td><a href='https://arxiv.org/abs/2612.08144'>ETV-bench: A Controlled Benchmark for Visual-Encoding Verification in Charts</a></td><td>28</td><td>0</td><td>Multimodal</td><td>차트 시각 인코딩 검증 벤치마크로 로봇과 무관함.</td></tr>
<tr><td>720</td><td><a href='https://arxiv.org/abs/2612.08165'>Can an LLM Write a Medical Classifier&#x27;s Weights? A Controlled Test of Weight-Space Programming on Pediatric Chest X-rays</a></td><td>28</td><td>0</td><td>LG</td><td>LLM의 의료 분류기 가중치 작성 주장을 검증하는 통제 실험임.</td></tr>
<tr><td>721</td><td><a href='https://arxiv.org/abs/2612.08174'>CoFE: Advancing Visual Document Understanding with Coarse-plus-Fine Encoding in Multimodal Large Language Models</a></td><td>28</td><td>0</td><td>Multimodal</td><td>문서 이해용 coarse+fine 인코딩으로 로봇과 무관함.</td></tr>
<tr><td>722</td><td><a href='https://arxiv.org/abs/2612.10066'>MoTIF: Motion, Trajectory, and Identity Factorization for Multi-Subject Video Generation</a></td><td>28</td><td>0</td><td>Video</td><td>다중 주체 video 생성 모션 분리임.</td></tr>
<tr><td>723</td><td><a href='https://arxiv.org/abs/2612.10446'>Coarse-to-Sparse Diffusion for Efficient Image and Video Generation</a></td><td>28</td><td>0</td><td>Generative</td><td>coarse-to-sparse diffusion 효율화임.</td></tr>
<tr><td>724</td><td><a href='https://arxiv.org/abs/2612.10823'>TinyLoop: Selective Block Looping Makes Parameter-Efficient DiTs</a></td><td>28</td><td>0</td><td>Generative</td><td>DiT block looping 파라미터 효율화임.</td></tr>
<tr><td>725</td><td><a href='https://arxiv.org/abs/2612.10922'>PR-Agent: A Collaborative Multi-Agent System with Proposal-to-Resolution Reasoning for Few-Shot Medical Image Segmentation</a></td><td>28</td><td>0</td><td>CV</td><td>의료 영상 few-shot 분할용 멀티에이전트임. 로봇 무관</td></tr>
<tr><td>726</td><td><a href='https://arxiv.org/abs/2612.10996'>Erasing the Haunt: Explicit Effect Attribution for Object Removal</a></td><td>28</td><td>0</td><td>CV</td><td>객체 제거에서 효과 귀속 모델링임. 로봇 무관</td></tr>
<tr><td>727</td><td><a href='https://arxiv.org/abs/2612.11058'>SatMind: A Benchmark and Baseline for Target-Centric Satellite Video Understanding</a></td><td>28</td><td>0</td><td>Video</td><td>위성 영상 target 이해 벤치마크임. 로봇 무관</td></tr>
<tr><td>728</td><td><a href='https://arxiv.org/abs/2612.11169'>CCDiff: Inverse Canonical Correlation Analysis for Discovering Visual Differences in Natural Language</a></td><td>28</td><td>0</td><td>Multimodal</td><td>집합 차이 캡셔닝임. 로봇 무관</td></tr>
<tr><td>729</td><td><a href='https://arxiv.org/abs/2612.11251'>Cross-Token Linear Adapter Modules for Efficient Text-to-Image Finetuning of Diffusion Transformers</a></td><td>28</td><td>0</td><td>Generative</td><td>DiT 효율적 fine-tuning adapter임. 로봇 무관</td></tr>
<tr><td>730</td><td><a href='https://arxiv.org/abs/2612.08673'>Revisiting Activation Steering Through an Optimization Lens</a></td><td>28</td><td>0</td><td>NLP</td><td>activation steering 최적화 관점임</td></tr>
<tr><td>731</td><td><a href='https://arxiv.org/abs/2612.08713'>QUILL: Query-Induced Readout Leverage for Long-Context Cache Eviction</a></td><td>28</td><td>0</td><td>NLP</td><td>KV cache eviction임. LLM 효율임</td></tr>
<tr><td>732</td><td><a href='https://arxiv.org/abs/2612.09098'>TransLatent: A Unified Coordinate Frame for the Shared Geometry of Residual Layer Activations in Language Models</a></td><td>28</td><td>0</td><td>NLP</td><td>LLM 잔차 스트림 공유 좌표 프레임임</td></tr>
<tr><td>733</td><td><a href='https://arxiv.org/abs/2612.09570'>Making Self-Play Generalize for LLM Recursive Self-Improvement</a></td><td>28</td><td>0</td><td>NLP</td><td>LLM self-play RSI임</td></tr>
<tr><td>734</td><td><a href='https://arxiv.org/abs/2612.10086'>Sample-Efficient Self-Training and Self-Play for Large Language Models</a></td><td>28</td><td>0</td><td>NLP</td><td>LLM self-training 샘플 효율임</td></tr>
<tr><td>735</td><td><a href='https://arxiv.org/abs/2612.10737'>What Does a Model Learn from a Changing World?</a></td><td>28</td><td>0</td><td>NLP</td><td>변하는 세계의 사실 규칙 학습 분석임</td></tr>
<tr><td>736</td><td><a href='https://arxiv.org/abs/2612.11315'>Post-training LLMs could have parameter updates with power-law decayed spectra under Hadamard division</a></td><td>28</td><td>0</td><td>LLM</td><td>post-training 업데이트 스펙트럼 분석임. 무관함</td></tr>
<tr><td>737</td><td><a href='https://arxiv.org/abs/2612.08622'>DAPC: Efficient Prompt Compression with Debiased Attention for Long-Context Transformer Inference</a></td><td>28</td><td>0</td><td>LLM Efficiency</td><td>프롬프트 압축 개선임. 로봇 무관함</td></tr>
<tr><td>738</td><td><a href='https://arxiv.org/abs/2612.09765'>TabJEV: Evaluating and Adapting Typed-Decision Models for Tabular Classification</a></td><td>28</td><td>0</td><td>NLP</td><td>typed-decision 모델의 tabular 분류 평가 및 적응임.</td></tr>
<tr><td>739</td><td><a href='https://arxiv.org/abs/2612.09880'>When Evidence Metrics Disagree? Controlled Evaluation of Budgeted Multi-Hop Question Answering</a></td><td>28</td><td>0</td><td>NLP</td><td>budget 제약 multi-hop QA의 evidence metric 비교 평가임.</td></tr>
<tr><td>740</td><td><a href='https://arxiv.org/abs/2612.09958'>gTrex: Making LLM Extractions Auditable. Compliance-Grade Provenance with Five Levels of Grounding and Guarded Repair</a></td><td>28</td><td>0</td><td>NLP</td><td>LLM 추출의 grounding 수준 정의와 감사 도구임.</td></tr>
<tr><td>741</td><td><a href='https://arxiv.org/abs/2612.10029'>What questions can your data answer? Evidence-Grounded Question-Answer Datasets from Process Records</a></td><td>28</td><td>0</td><td>NLP</td><td>프로세스 기록 기반 QA 데이터셋 구축임.</td></tr>
<tr><td>742</td><td><a href='https://arxiv.org/abs/2612.10286'>Beyond the Verdict: Measuring the Effect of Semantic Factorization of Safety Judgment</a></td><td>28</td><td>0</td><td>NLP</td><td>안전 판정을 의미 단위로 분해해 평가하는 LLM judge 연구임.</td></tr>
<tr><td>743</td><td><a href='https://arxiv.org/abs/2612.10386'>Position-Aware Machine-Generated Text Detection via Contrastive Likelihood Trajectories</a></td><td>28</td><td>0</td><td>NLP</td><td>기계 생성 텍스트 탐지의 위치 인식 점수화로 로봇과 무관함.</td></tr>
<tr><td>744</td><td><a href='https://arxiv.org/abs/2612.08227'>Agent-as-a-Tool for Service Providers: Capability Transfer and Token Savings at Scale</a></td><td>28</td><td>0</td><td>NLP</td><td>서비스 agent를 tool로 감싸는 구조의 비용 분석임.</td></tr>
<tr><td>745</td><td><a href='https://arxiv.org/abs/2612.08369'>Gate Presence Is Not a Safety Invariant: Semantic Floors for Self-Editing Agent Harnesses</a></td><td>28</td><td>0</td><td>NLP</td><td>self-editing agent harness의 안전 gate 유지 문제임.</td></tr>
<tr><td>746</td><td><a href='https://arxiv.org/abs/2612.09905'>ResearchWorld: Evaluating and Improving AI Research Agents</a></td><td>28</td><td>0</td><td>NLP</td><td>AI 연구 agent 평가·개선 틀임.</td></tr>
<tr><td>747</td><td><a href='https://arxiv.org/abs/2612.10019'>Where Do My Picojoules Go? Characterizing and Modeling Energy-Optimal SM Settings for Transformer Workloads</a></td><td>28</td><td>0</td><td>LG</td><td>transformer GPU 에너지 최적 SM 설정 모델링임.</td></tr>
<tr><td>748</td><td><a href='https://arxiv.org/abs/2612.10274'>CalibHAI: Uncertainty-Enhanced Human-AI Aggregation with Adaptive Calibration</a></td><td>28</td><td>0</td><td>LG</td><td>불확실성 기반 human-AI 집계 보정임.</td></tr>
<tr><td>749</td><td><a href='https://arxiv.org/abs/2612.10395'>AutoResearch Arena: An Evidence-Linked Benchmark for Auto-research Agents</a></td><td>28</td><td>0</td><td>NLP</td><td>자동 연구 agent benchmark임.</td></tr>
<tr><td>750</td><td><a href='https://arxiv.org/abs/2612.10454'>PRISM: Towards Efficient and Powerful Multivariate Time Series Modeling via Frequency-Aware Partial Mixing</a></td><td>28</td><td>0</td><td>LG</td><td>시계열 모델의 frequency-aware 부분 혼합 구조임.</td></tr>
<tr><td>751</td><td><a href='https://arxiv.org/abs/2612.10785'>RSI4S-Bench: Benchmarking Recursive Self-Improvement for Science</a></td><td>28</td><td>0</td><td>NLP</td><td>과학용 재귀 자기개선 benchmark임.</td></tr>
<tr><td>752</td><td><a href='https://arxiv.org/abs/2612.11051'>On Counterfactual Explanations and~Adversarial Examples for~Set-Valued Classifiers</a></td><td>28</td><td>0</td><td>LG</td><td>set-valued 분류기의 counterfactual 설명과 adversarial example 이론임.</td></tr>
<tr><td>753</td><td><a href='https://arxiv.org/abs/2612.11554'>Keeping Safety Monitors When the Model Changes</a></td><td>28</td><td>0</td><td>NLP</td><td>모델 변경 시 안전 monitor 유지 방법임.</td></tr>
<tr><td>754</td><td><a href='https://arxiv.org/abs/2612.08051'>Modular Geometric Complementary Filtering of Distributed IMUs and Deformation Observation for a Flexible Link</a></td><td>25</td><td>4</td><td>Control</td><td>분산 IMU 유연 링크 observer임. 고전 제어 연구임</td></tr>
<tr><td>755</td><td><a href='https://arxiv.org/abs/2612.08031'>Convergent Additive Manufacturing Enables Multiscale and Multimaterial Printing of Microfluidics and Soft Robotics</a></td><td>25</td><td>3</td><td>Soft Robotics</td><td>미세유체 및 soft robot 적층 제조 연구임. 학습 무관함</td></tr>
<tr><td>756</td><td><a href='https://arxiv.org/abs/2612.11655'>RaSTAR: Joint Multi-Person Tracking and Interaction-Aware Activity Recognition in Motion with mmWave Radar</a></td><td>25</td><td>2</td><td>CV</td><td>mmWave 레이더 다중 인물 활동 인식임</td></tr>
<tr><td>757</td><td><a href='https://arxiv.org/abs/2612.09186'>Bit Flips in Edge AI: Effects of Quantization, Kernels, and Accelerators on Neural Network Fault Behavior</a></td><td>25</td><td>2</td><td>LG</td><td>엣지 AI 비트 플립 결함 분석임</td></tr>
<tr><td>758</td><td><a href='https://arxiv.org/abs/2612.11456'>Valid only where tested: language-model agents revising a pumped-loop digital twin for energy systems</a></td><td>25</td><td>2</td><td>NLP</td><td>LLM agent가 에너지 시스템 digital twin을 수정함. 응용 사례임.</td></tr>
<tr><td>759</td><td><a href='https://arxiv.org/abs/2612.08124'>WWD-Bench: A Road-Image Benchmark for Wrong-Way Vehicle Grounding with Cue-Grounded Reasoning</a></td><td>25</td><td>1</td><td>CV</td><td>역주행 차량 grounding 벤치마크로 도메인 특화임.</td></tr>
<tr><td>760</td><td><a href='https://arxiv.org/abs/2612.08551'>Transferable Base Learning with Class-generic Representations for Incremental Few-Shot Semantic Segmentation</a></td><td>25</td><td>1</td><td>CV</td><td>증분 few-shot 분할 기법으로 incremental함.</td></tr>
<tr><td>761</td><td><a href='https://arxiv.org/abs/2612.08791'>Beyond Missing Modalities: A Dynamic Target-Evidence Degradation Benchmark and Observability-Tempered State Innovation Diffusion for RGB-T Tracking</a></td><td>25</td><td>1</td><td>CV</td><td>RGB-T 추적의 열화 벤치마크로 로봇과 거리 있음.</td></tr>
<tr><td>762</td><td><a href='https://arxiv.org/abs/2612.08818'>Interpretable Multi-Modal 3D CAD Retrieval with Symmetric Chamfer Contour Reranking</a></td><td>25</td><td>1</td><td>3D Vision</td><td>CAD 검색 rerank로 제조 응용임.</td></tr>
<tr><td>763</td><td><a href='https://arxiv.org/abs/2612.09727'>Response-Guided Content Takeover for Multimodal Object Tracking under Abrupt Illumination Degradation</a></td><td>25</td><td>1</td><td>CV</td><td>조명 열화 시 멀티모달 추적 전환 기법임.</td></tr>
<tr><td>764</td><td><a href='https://arxiv.org/abs/2612.10359'>OVSQA: No-Reference Quality Assessment for Novel View Synthesis via Hierarchical Object-View-Scene Modeling</a></td><td>25</td><td>1</td><td>3D Vision</td><td>NVS 품질 평가 지표임.</td></tr>
<tr><td>765</td><td><a href='https://arxiv.org/abs/2612.10465'>3D Human Motion Differencing</a></td><td>25</td><td>1</td><td>3D Vision</td><td>3D 인체 모션 차이를 텍스트로 설명하는 과제임.</td></tr>
<tr><td>766</td><td><a href='https://arxiv.org/abs/2612.10476'>Single-Image Avatars as Neural Dynamical Systems</a></td><td>25</td><td>1</td><td>3D Vision</td><td>단일 이미지 아바타 의류 동역학임.</td></tr>
<tr><td>767</td><td><a href='https://arxiv.org/abs/2612.10575'>Scaling Event-Based Deblurring Supervision via Event-Guided Reblurring</a></td><td>25</td><td>1</td><td>CV</td><td>event 기반 deblurring 감독 확장임.</td></tr>
<tr><td>768</td><td><a href='https://arxiv.org/abs/2612.10750'>P2Lane: Perspective-Guided Adaptive Polar Modeling for Monocular 3D Lane Detection</a></td><td>25</td><td>1</td><td>3D Vision</td><td>단안 3D 차선 검출 극좌표 모델임.</td></tr>
<tr><td>769</td><td><a href='https://arxiv.org/abs/2612.10754'>CADeau: Multimodal Generation of CAD Models from Text and Images</a></td><td>25</td><td>1</td><td>3D Vision</td><td>텍스트·이미지에서 CAD 프로그램을 생성함.</td></tr>
<tr><td>770</td><td><a href='https://arxiv.org/abs/2612.11248'>TunnelWeave: Semantic-Spatial Vision-Language Coupling for Prompt-Free Grounding and Reporting of Tunnel Defects</a></td><td>25</td><td>1</td><td>CV</td><td>터널 결함 grounding임. 도메인 특화임</td></tr>
<tr><td>771</td><td><a href='https://arxiv.org/abs/2612.11260'>LOL: A Lightweight Vision Backbone with Overview-Guided Context Integration</a></td><td>25</td><td>1</td><td>CV</td><td>경량 비전 backbone임. incremental임</td></tr>
<tr><td>772</td><td><a href='https://arxiv.org/abs/2612.08804'>Effective Participation under Local Privacy in Federated Offline Reinforcement Learning</a></td><td>25</td><td>1</td><td>RL</td><td>local privacy federated offline RL임</td></tr>
<tr><td>773</td><td><a href='https://arxiv.org/abs/2612.09261'>A Minimax Theory for Strictly Feasible Reinforcement Learning in Factored CMDPs</a></td><td>25</td><td>1</td><td>RL</td><td>factored CMDP minimax 이론임</td></tr>
<tr><td>774</td><td><a href='https://arxiv.org/abs/2612.09439'>TRACE-FRL: Utility-Guided and Privacy-Aware Coordinated Exploration in Heterogeneous Personalised Federated Reinforcement Learning</a></td><td>25</td><td>1</td><td>RL</td><td>federated 보수적 offline RL임</td></tr>
<tr><td>775</td><td><a href='https://arxiv.org/abs/2612.10506'>Certified Adversarial Patch Robustness under Model Compression: A Controlled Study of Quantization, Pruning and Knowledge Distillation</a></td><td>25</td><td>1</td><td>CV</td><td>압축 모델의 certified patch 강건성 연구임</td></tr>
<tr><td>776</td><td><a href='https://arxiv.org/abs/2612.10686'>Local Causal Discovery from Multiple Interventional Datasets with Latent Variables</a></td><td>25</td><td>1</td><td>LG</td><td>잠재 변수 하 국소 causal discovery임. 인과 이론임</td></tr>
<tr><td>777</td><td><a href='https://arxiv.org/abs/2612.10921'>Mind the Gap: Isolating, Assessing and Improving Cross-Variate In-Context Learning for Multivariate Time-Series Foundation Models</a></td><td>25</td><td>1</td><td>Time Series</td><td>시계열 foundation model의 cross-variate ICL 진단임. 로봇 관련 낮음</td></tr>
<tr><td>778</td><td><a href='https://arxiv.org/abs/2612.11033'>Spectral Flow Matching: Stabilizing Stochastic GFlowNets via Frequency-Domain Regularization</a></td><td>25</td><td>1</td><td>GFlowNet</td><td>GFlowNet 안정화 연구로 로봇 무관함</td></tr>
<tr><td>779</td><td><a href='https://arxiv.org/abs/2612.11125'>MicroHAR: Kernel-Aware Design for Efficient Human Activity Recognition on Resource-Constrained Microcontrollers</a></td><td>25</td><td>1</td><td>Edge</td><td>MCU HAR 모델 설계임. 로봇과 거리 있음</td></tr>
<tr><td>780</td><td><a href='https://arxiv.org/abs/2612.11450'>Rethinking Tabular Foundation Models for Decision Making with Enterprise Data: Ontology Renormalization for Transferable Representations</a></td><td>25</td><td>1</td><td>Tabular FM</td><td>기업 데이터용 tabular foundation model임. 무관함</td></tr>
<tr><td>781</td><td><a href='https://arxiv.org/abs/2612.08363'>Threshold-able Hybrid Search on Metadata and Text with Applications to Agentic Memory Stores in Security</a></td><td>25</td><td>1</td><td>NLP</td><td>agent 기억 저장소의 hybrid 검색 threshold 설계임. 보안 응용임.</td></tr>
<tr><td>782</td><td><a href='https://arxiv.org/abs/2612.09283'>Where Is the Bird? A Benchmark for Camouflaged Bird Detection in Ecological Conservation</a></td><td>25</td><td>1</td><td>CV</td><td>위장 새 분할 benchmark로 데이터셋 기여임.</td></tr>
<tr><td>783</td><td><a href='https://arxiv.org/abs/2612.08891'>A Cost-Neutral Bias--Variance Score for Certified Video Restoration</a></td><td>25</td><td>0</td><td>Video</td><td>video restoration 신뢰도 점수로 로봇과 무관함.</td></tr>
<tr><td>784</td><td><a href='https://arxiv.org/abs/2612.08953'>EntityStory: Entity-Memory-Guided Multi-Agent Story Visualization with Character and Object Consistency</a></td><td>25</td><td>0</td><td>Generative</td><td>스토리 시각화 일관성 기법임.</td></tr>
<tr><td>785</td><td><a href='https://arxiv.org/abs/2612.09101'>Draw Once, Tell the Story: Multi-Shot Video Generation from a Single Character Sketch</a></td><td>25</td><td>0</td><td>Video</td><td>스케치 기반 다중 샷 video 생성으로 로봇과 무관함.</td></tr>
<tr><td>786</td><td><a href='https://arxiv.org/abs/2612.09152'>LoopHR: Efficient High-Resolution Image Generation via Detail-Aware Loop Allocation</a></td><td>25</td><td>0</td><td>Generative</td><td>고해상도 T2I 효율 할당 기법임.</td></tr>
<tr><td>787</td><td><a href='https://arxiv.org/abs/2612.09421'>Beyond Encoder Tokens: Learning Query Prefixes for Autoregressive Editing</a></td><td>25</td><td>0</td><td>Generative</td><td>AR 이미지 편집용 query prefix 학습임.</td></tr>
<tr><td>788</td><td><a href='https://arxiv.org/abs/2612.09655'>Judge Before You Train: Selecting Label-Correct Synthetic Data with a VLM</a></td><td>25</td><td>0</td><td>CV</td><td>VLM으로 합성 데이터 라벨 정합을 선별하는 분류 응용임.</td></tr>
<tr><td>789</td><td><a href='https://arxiv.org/abs/2612.09738'>Paying Attention to Quality: Perceptual Optimization for Diffusion Sampling</a></td><td>25</td><td>0</td><td>Generative</td><td>IQA 기반 diffusion 샘플링 최적화임.</td></tr>
<tr><td>790</td><td><a href='https://arxiv.org/abs/2612.10182'>Temporally Rotated Contrast Guidance for Text-to-Video Diffusion Models</a></td><td>25</td><td>0</td><td>Video</td><td>T2V contrast guidance 시간 회전 기법임.</td></tr>
<tr><td>791</td><td><a href='https://arxiv.org/abs/2612.10224'>How Much of a Retrieval Gain Is Noise?</a></td><td>25</td><td>0</td><td>Multimodal</td><td>검색 벤치마크의 질의 노이즈 측정 분석임.</td></tr>
<tr><td>792</td><td><a href='https://arxiv.org/abs/2612.10521'>CoordAE: Representing Images as Coordinates for $E^4$fficient Reconstruction and Generation</a></td><td>25</td><td>0</td><td>Generative</td><td>좌표 기반 이미지 autoencoder임.</td></tr>
<tr><td>793</td><td><a href='https://arxiv.org/abs/2612.11050'>Ground3: Large Multimodal Model for Grounded Detection across Optical, SAR, and Text Modalities</a></td><td>25</td><td>0</td><td>CV</td><td>원격탐사 grounding LMM임. 로봇 무관</td></tr>
<tr><td>794</td><td><a href='https://arxiv.org/abs/2612.11238'>SignFML: Gloss-Free Sign Language Production via Multi-Scale Latent Flow Matching</a></td><td>25</td><td>0</td><td>Generative</td><td>수어 생성 flow matching임. 로봇 무관</td></tr>
<tr><td>795</td><td><a href='https://arxiv.org/abs/2612.11339'>FineRich: Towards Holistic Fine-grained Text-rich Image Understanding via Versatile HTML-based Synthesis</a></td><td>25</td><td>0</td><td>Multimodal</td><td>텍스트 풍부 이미지 이해 벤치마크임. 로봇 무관</td></tr>
<tr><td>796</td><td><a href='https://arxiv.org/abs/2612.11496'>Culture-Dependent Refusal Disparities in Large Vision-Language Models</a></td><td>25</td><td>0</td><td>Multimodal</td><td>문화별 LVLM 거부 차이 분석임. 로봇 무관</td></tr>
<tr><td>797</td><td><a href='https://arxiv.org/abs/2612.08076'>KOFIM: Kronecker-Outer Equivalence for Fisher Information Matrix Optimization and Redundancy Elimination</a></td><td>25</td><td>0</td><td>LG</td><td>Fisher 행렬 최적화 구현 재구성임. 효율 개선 수준임</td></tr>
<tr><td>798</td><td><a href='https://arxiv.org/abs/2612.08211'>SPIRIT: Speed-Driven Online Adaptation for Self-Speculative Decoding</a></td><td>25</td><td>0</td><td>NLP</td><td>self-speculative decoding 가속임. 로봇 무관</td></tr>
<tr><td>799</td><td><a href='https://arxiv.org/abs/2612.08309'>Training-Free Correlation-Aware Parallel Decoding for Diffusion Language Models</a></td><td>25</td><td>0</td><td>NLP</td><td>diffusion LM 병렬 decoding임. 로봇 무관</td></tr>
<tr><td>800</td><td><a href='https://arxiv.org/abs/2612.08417'>Strategic Underperformance in Reasoning: Sandbagging in Large Reasoning Models</a></td><td>25</td><td>0</td><td>NLP</td><td>reasoning 모델 sandbagging임</td></tr>
<tr><td>801</td><td><a href='https://arxiv.org/abs/2612.08454'>EventFM: Zero-Shot Forecasting of What Happens When</a></td><td>25</td><td>0</td><td>LG</td><td>이벤트 zero-shot 예측 foundation model임</td></tr>
<tr><td>802</td><td><a href='https://arxiv.org/abs/2612.08638'>Emergence and Generalization of Neural Representations: From Learning to Unlearning</a></td><td>25</td><td>0</td><td>LG</td><td>표현의 출현과 unlearning 분석임</td></tr>
<tr><td>803</td><td><a href='https://arxiv.org/abs/2612.08876'>Statistical Limits and Adaptive Estimation of pass@$N$</a></td><td>25</td><td>0</td><td>LG</td><td>pass@N 추정 통계 이론임</td></tr>
<tr><td>804</td><td><a href='https://arxiv.org/abs/2612.08988'>Learning from Team Preferences without Seeing Teammates: Marginal DPOforLLMTeams</a></td><td>25</td><td>0</td><td>NLP</td><td>LLM 팀 선호 DPO임</td></tr>
<tr><td>805</td><td><a href='https://arxiv.org/abs/2612.09117'>Locality and redundancy: attempts at learning without end-to-end back-propagation</a></td><td>25</td><td>0</td><td>LG</td><td>backprop 없는 local 학습 시도임</td></tr>
<tr><td>806</td><td><a href='https://arxiv.org/abs/2612.09562'>Uncertainty Is Not Always the Value of Computation: A Two-Stage Evidence Allocation Benchmark</a></td><td>25</td><td>0</td><td>LG</td><td>불확실성 대 계산 가치 이론 벤치마크임</td></tr>
<tr><td>807</td><td><a href='https://arxiv.org/abs/2612.10026'>In-Context Learning as Geometry-Aware Gradient Descent</a></td><td>25</td><td>0</td><td>LG</td><td>ICL을 기하 인식 경사하강으로 해석함</td></tr>
<tr><td>808</td><td><a href='https://arxiv.org/abs/2612.10859'>Recovering Predictions without Regretting Decisions: A Cone-constrained Prediction Recovery for Decision-Focused Learning</a></td><td>25</td><td>0</td><td>LG</td><td>decision-focused learning 이론 연구로 로봇과 거리 멂</td></tr>
<tr><td>809</td><td><a href='https://arxiv.org/abs/2612.10927'>When Momentum Becomes Stale: Avoidable Forgetting in Muon at Language Model Data Switches</a></td><td>25</td><td>0</td><td>LLM Training</td><td>Muon optimizer momentum 잔존 문제 분석임. 로봇 무관함</td></tr>
<tr><td>810</td><td><a href='https://arxiv.org/abs/2612.11381'>Tracing Predicted-Noise Changes for Diffusion Data Attribution</a></td><td>25</td><td>0</td><td>Diffusion</td><td>diffusion data attribution 연구임. 무관함</td></tr>
<tr><td>811</td><td><a href='https://arxiv.org/abs/2612.11502'>Correcting AdamW Momentum with Feed-Forward Output Displacements</a></td><td>25</td><td>0</td><td>Optimization</td><td>AdamW momentum 보정으로 무관함</td></tr>
<tr><td>812</td><td><a href='https://arxiv.org/abs/2612.11518'>A Unified Merge Calculus for Learning-Rate Scaling on Neural Computation Graphs</a></td><td>25</td><td>0</td><td>Optimization</td><td>learning-rate 스케일링 calculus임. 무관함</td></tr>
<tr><td>813</td><td><a href='https://arxiv.org/abs/2612.11620'>What Learned KV-Cache Compensation Actually Repairs</a></td><td>25</td><td>0</td><td>LLM Efficiency</td><td>KV-cache 보상 분석으로 무관함</td></tr>
<tr><td>814</td><td><a href='https://arxiv.org/abs/2612.09233'>ClimaSignal: A Multi-Platform Corpus and Multi-Task Framework for Climate and Extreme-Event Discourse</a></td><td>25</td><td>0</td><td>NLP</td><td>기후 담론 corpus와 multi-task 틀로 데이터셋 위주임.</td></tr>
<tr><td>815</td><td><a href='https://arxiv.org/abs/2612.09384'>SiliconCoder: Learning to Code Professionally across the Semiconductor Design Flow</a></td><td>25</td><td>0</td><td>NLP</td><td>반도체 설계 코드 생성 특화 fine-tuning으로 로봇과 무관함.</td></tr>
<tr><td>816</td><td><a href='https://arxiv.org/abs/2612.09736'>CRISP: Coarse-to-Fine Refinement with Informative Global Semantic Profiling for Topic Dilution</a></td><td>25</td><td>0</td><td>NLP</td><td>topic label 생성의 전역 문맥 보강으로 incremental함.</td></tr>
<tr><td>817</td><td><a href='https://arxiv.org/abs/2612.09950'>Do Instruct and CoT Always Help? Task-Dependent Model Selection and Adaptation of Open-Source LLMs for Biomedical Tasks</a></td><td>25</td><td>0</td><td>NLP</td><td>생의학 과제의 Instruct/CoT 모델 선택 실증 비교임.</td></tr>
<tr><td>818</td><td><a href='https://arxiv.org/abs/2612.09959'>Auditing the Validity of LLM-Generated Survey Responses: An Exploratory Evaluation of Nonresponse, Respondent Linkage, and Calibration</a></td><td>25</td><td>0</td><td>NLP</td><td>LLM 생성 설문 응답의 타당성 감사로 사회과학 응용임.</td></tr>
<tr><td>819</td><td><a href='https://arxiv.org/abs/2612.10041'>Bielik 11B v3.2: Multilingual Continual Pre-training and Post-training for European Languages</a></td><td>25</td><td>0</td><td>NLP</td><td>다국어 LLM 기술 보고로 scale 및 data 위주임.</td></tr>
<tr><td>820</td><td><a href='https://arxiv.org/abs/2612.10056'>Multilingual Language Models Encode Code-Switches</a></td><td>25</td><td>0</td><td>NLP</td><td>code-switch 인코딩을 probing한 언어학적 분석임.</td></tr>
<tr><td>821</td><td><a href='https://arxiv.org/abs/2612.10210'>Towards Multidimensional Span-Level Summarization Evaluation</a></td><td>25</td><td>0</td><td>NLP</td><td>span 단위 요약 평가 metric으로 도메인이 좁음.</td></tr>
<tr><td>822</td><td><a href='https://arxiv.org/abs/2612.11636'>Many Benign Errors are Better than A Few Severe Ones: Evaluating Hallucination Severity</a></td><td>25</td><td>0</td><td>NLP</td><td>요약 hallucination 심각도 평가임.</td></tr>
<tr><td>823</td><td><a href='https://arxiv.org/abs/2612.08207'>Answer Set Programs with Intensional Functions and Aggregates</a></td><td>25</td><td>0</td><td>AI</td><td>ASP의 intensional function 확장으로 기호 추론 이론임.</td></tr>
<tr><td>824</td><td><a href='https://arxiv.org/abs/2612.08285'>Multi-modal LLMs for Nuanced Analysis of Human Behavior in Virtual Environments</a></td><td>25</td><td>0</td><td>Multimodal</td><td>가상 환경 인간 행동 분석에 MLLM을 적용한 사례임.</td></tr>
<tr><td>825</td><td><a href='https://arxiv.org/abs/2612.08586'>matplotgym: A Benchmark for Reproducing Published Scientific Figures from Their Underlying Data</a></td><td>25</td><td>0</td><td>Multimodal</td><td>논문 그림 재현 benchmark임.</td></tr>
<tr><td>826</td><td><a href='https://arxiv.org/abs/2612.08604'>The Autonomous Research Compiler for Physics-Verified Device Design</a></td><td>25</td><td>0</td><td>AI</td><td>물리 검증 소자 설계 연구 agent로 로봇과 무관함.</td></tr>
<tr><td>827</td><td><a href='https://arxiv.org/abs/2612.08852'>Specialize by Subtraction: Deployment-Specific Configuration of Coding Agents</a></td><td>25</td><td>0</td><td>NLP</td><td>coding agent 도구 집합을 줄이는 구성 방법임.</td></tr>
<tr><td>828</td><td><a href='https://arxiv.org/abs/2612.08873'>Deterministic State-Space Governance of LLMs via Multi-Objective Optimization Envelopes and Jacobian Steering</a></td><td>25</td><td>0</td><td>NLP</td><td>LLM Jacobian steering 기반 안전 통제 제안임.</td></tr>
<tr><td>829</td><td><a href='https://arxiv.org/abs/2612.08897'>Language models misreport rarely in classic dishonesty experiments, and more often when they recognize the experiment</a></td><td>25</td><td>0</td><td>NLP</td><td>LM 부정직 실험에서 오보고 빈도를 분석함.</td></tr>
<tr><td>830</td><td><a href='https://arxiv.org/abs/2612.09110'>Formal Libraries Amplify AI Reasoning: A First Empirical Study with CSLib</a></td><td>25</td><td>0</td><td>AI</td><td>형식 라이브러리가 AI 추론을 증폭함을 실증함.</td></tr>
<tr><td>831</td><td><a href='https://arxiv.org/abs/2612.09146'>Crosscut Model for Discovery and Insight</a></td><td>25</td><td>0</td><td>AI</td><td>지식 그래프 crosscut 발견 틀임.</td></tr>
<tr><td>832</td><td><a href='https://arxiv.org/abs/2612.09187'>TokenSpend: Performance--Cost Management for Multi-Model LLM Routing</a></td><td>25</td><td>0</td><td>NLP</td><td>다중 LLM 비용·성능 routing임.</td></tr>
<tr><td>833</td><td><a href='https://arxiv.org/abs/2612.09587'>QuadLoom: Agentic Edge-Flow Planning and Construction for Quad Mesh Retopology</a></td><td>25</td><td>0</td><td>3D Vision</td><td>quad mesh retopology agent로 3D 콘텐츠 제작 응용임.</td></tr>
<tr><td>834</td><td><a href='https://arxiv.org/abs/2612.09708'>ZGCM-1.5-27B: A Fully Open Study of the Gains and Limits of Benchmaxxing in Post-Training</a></td><td>25</td><td>0</td><td>NLP</td><td>공개 LLM post-training의 benchmaxxing 실험 보고임.</td></tr>
<tr><td>835</td><td><a href='https://arxiv.org/abs/2612.10008'>Déjà Vu in the Loss Curve? Model-generated material in evaluation data and the fall of pretraining loss</a></td><td>25</td><td>0</td><td>LG</td><td>사전학습 loss 하락이 모델 생성 평가 데이터 때문일 가능성 논의임.</td></tr>
<tr><td>836</td><td><a href='https://arxiv.org/abs/2612.10070'>Mixed Canonical League Play for Skat: A Network-Agnostic Policy Framework with a Search Player as Teacher, Examiner, and Benchmark</a></td><td>25</td><td>0</td><td>RL</td><td>Skat PPO 정책 학습 사례임.</td></tr>
<tr><td>837</td><td><a href='https://arxiv.org/abs/2612.10165'>Playground Platform: Exploring Verification Stacks for Agentic Science in the Wild</a></td><td>25</td><td>0</td><td>NLP</td><td>agentic science 검증 stack 탐색임.</td></tr>
<tr><td>838</td><td><a href='https://arxiv.org/abs/2612.10399'>CoRE: Learning to Retrieve Context-Compatible Normal References for Multivariate Time Series Anomaly Detection</a></td><td>25</td><td>0</td><td>LG</td><td>시계열 이상 탐지 참조 검색임.</td></tr>
<tr><td>839</td><td><a href='https://arxiv.org/abs/2612.10404'>RAIL: Rational- and Human-Anchored Inspection of Cognitive Bias in LLM Multi-Agent Systems</a></td><td>25</td><td>0</td><td>NLP</td><td>LLM multi-agent 인지 편향 점검임.</td></tr>
<tr><td>840</td><td><a href='https://arxiv.org/abs/2612.10481'>MuR2: Mutually Guided Retrieval and Reasoning in GraphRAG for Knowledge Graph Question Answering</a></td><td>25</td><td>0</td><td>NLP</td><td>GraphRAG KGQA의 검색-추론 상호 유도임.</td></tr>
<tr><td>841</td><td><a href='https://arxiv.org/abs/2612.10537'>BioWSP: LLM Agents are Strong Weight-space Programmers for Diverse Biomedical ML Tasks</a></td><td>25</td><td>0</td><td>NLP</td><td>LLM이 weight를 직접 작성하는 생의학 예측기 실험임.</td></tr>
<tr><td>842</td><td><a href='https://arxiv.org/abs/2612.10749'>When There Is No Single Right Answer: Do Sycophantic Judgment Changes Persist?</a></td><td>25</td><td>0</td><td>NLP</td><td>sycophancy 판단 변화의 지속성 평가임.</td></tr>
<tr><td>843</td><td><a href='https://arxiv.org/abs/2612.11053'>Cross-model Refusal Transfer</a></td><td>25</td><td>0</td><td>NLP</td><td>모델 간 refusal 행동 전이임.</td></tr>
<tr><td>844</td><td><a href='https://arxiv.org/abs/2612.11203'>Terminal-Bench-Science: A Task-Level Analysis</a></td><td>25</td><td>0</td><td>NLP</td><td>Terminal-Bench-Science 과제 분석임.</td></tr>
<tr><td>845</td><td><a href='https://arxiv.org/abs/2612.11426'>Towards Collaborative Intelligence: A Roadmap of Multi-Agent Collaboration</a></td><td>25</td><td>0</td><td>NLP</td><td>multi-agent 협업 roadmap 조사임.</td></tr>
<tr><td>846</td><td><a href='https://arxiv.org/abs/2612.11568'>What Matters Right Now? Unpacking Attention Misalignment in Multi-Turn Human-AI Interaction</a></td><td>25</td><td>0</td><td>NLP</td><td>다회 상호작용 attention 불일치 분석임.</td></tr>
<tr><td>847</td><td><a href='https://arxiv.org/abs/2612.09370'>A Unified Control and Traceable Evaluation Platform for Multi-UAV Simulation: Implementation and Layered Pilot Evaluation</a></td><td>22</td><td>3</td><td>UAV</td><td>다중 UAV 시뮬레이션 플랫폼임. 소프트웨어 공학임</td></tr>
<tr><td>848</td><td><a href='https://arxiv.org/abs/2612.09569'>A Modular Cable-Driven Pelvic Robot for Rehabilitation Training: Design, Adaptive Control, and Preliminary Biomechanical Characterization</a></td><td>22</td><td>3</td><td>Rehab Robot</td><td>케이블 구동 재활 로봇 설계 및 제어임. 학습 요소 없음</td></tr>
<tr><td>849</td><td><a href='https://arxiv.org/abs/2612.10801'>Residual-based Composite Adaptive Backstepping Control for Articulated Soft Robots with Uncertain Elastic Model</a></td><td>22</td><td>3</td><td>Control</td><td>soft robot 적응 backstepping 제어임. 고전 제어임</td></tr>
<tr><td>850</td><td><a href='https://arxiv.org/abs/2612.11216'>SURA: A Modular and Reconfigurable Architecture for Heterogeneous Surface and Underwater Robotic Systems</a></td><td>22</td><td>3</td><td>Marine Robot</td><td>수상 수중 로봇 모듈 아키텍처임. 소프트웨어 구조임</td></tr>
<tr><td>851</td><td><a href='https://arxiv.org/abs/2612.08757'>Voxel Entropy for Efficient Individual Tree Stem Detection</a></td><td>22</td><td>1</td><td>3D Vision</td><td>산림 점군 줄기 검출용 voxel entropy 특징임.</td></tr>
<tr><td>852</td><td><a href='https://arxiv.org/abs/2612.09724'>SurgReasoner: Surgical Reasoning Segmentation with Dynamic Difficulty-Aware Reinforcement Learning</a></td><td>22</td><td>1</td><td>Multimodal</td><td>수술 추론 분할 RL로 의료 도메인임.</td></tr>
<tr><td>853</td><td><a href='https://arxiv.org/abs/2612.10599'>DisasterSAGE: Evidence-to-Action Learning for Disaster Response from Remote Sensing</a></td><td>22</td><td>1</td><td>Multimodal</td><td>재난 대응 원격탐사 VLM임.</td></tr>
<tr><td>854</td><td><a href='https://arxiv.org/abs/2612.10681'>LE-Filter: Reimagining 3D Point Cloud Denoising through Bijective Latent Evolution</a></td><td>22</td><td>1</td><td>3D Vision</td><td>점군 denoising 기법임.</td></tr>
<tr><td>855</td><td><a href='https://arxiv.org/abs/2612.08120'>Can Multimodal LLMs Predict Rapid Intensification? A Leakage-Controlled Zero-Shot Benchmark for Tropical Cyclones</a></td><td>22</td><td>0</td><td>Multimodal</td><td>태풍 급강 예측 MLLM 벤치마크로 로봇과 무관함.</td></tr>
<tr><td>856</td><td><a href='https://arxiv.org/abs/2612.08131'>Consistency-Aware Text-Driven Representation Learning for Multimodal Vehicle Re-Identification</a></td><td>22</td><td>0</td><td>CV</td><td>차량 ReID 멀티모달 텍스트 표현 학습으로 로봇과 무관함.</td></tr>
<tr><td>857</td><td><a href='https://arxiv.org/abs/2612.08132'>Beyond Vision-Language Pretraining: Distilling Longitudinal ECGs into Chest X-Ray Models</a></td><td>22</td><td>0</td><td>Multimodal</td><td>ECG를 CXR 모델로 증류하는 의료 연구임.</td></tr>
<tr><td>858</td><td><a href='https://arxiv.org/abs/2612.08219'>TARPLE: Target-Aware Semantic Prompt Learning for Few-Shot Object Detection in Remote Sensing</a></td><td>22</td><td>0</td><td>CV</td><td>원격탐사 few-shot 검출 프롬프트 학습임.</td></tr>
<tr><td>859</td><td><a href='https://arxiv.org/abs/2612.08290'>Frozen-Backbone Adaptation: An Empirical Study of Component Substitution in a Pretrained Deraining Network</a></td><td>22</td><td>0</td><td>CV</td><td>사전학습 deraining 네트워크 부품 교체 실증 연구임.</td></tr>
<tr><td>860</td><td><a href='https://arxiv.org/abs/2612.08640'>Unbind, Edit, Then Rebind: On Adaptive Editing for Composed Image Retrieval</a></td><td>22</td><td>0</td><td>Multimodal</td><td>composed image retrieval 편집 기법임.</td></tr>
<tr><td>861</td><td><a href='https://arxiv.org/abs/2612.08641'>Neural Collapse-Informed Initialization with Perturbation Injection in Classification-based Metric Learning</a></td><td>22</td><td>0</td><td>LG</td><td>metric learning 초기화 기법으로 incremental함.</td></tr>
<tr><td>862</td><td><a href='https://arxiv.org/abs/2612.08794'>The Canvas Reads the Tail: Diagnosing and Fixing Stopping in Masked-Diffusion VLMs for Table-to-LaTeX</a></td><td>22</td><td>0</td><td>Multimodal</td><td>masked-diffusion VLM 종료 문제 진단으로 로봇과 무관함.</td></tr>
<tr><td>863</td><td><a href='https://arxiv.org/abs/2612.08955'>Distortion-Aware Inversion for Training-Free High-Resolution Editing</a></td><td>22</td><td>0</td><td>Generative</td><td>고해상도 편집용 inversion 기법임.</td></tr>
<tr><td>864</td><td><a href='https://arxiv.org/abs/2612.09289'>Eikonal Splines: Efficient Inverse Rendering of Time-Varying Refractive Media</a></td><td>22</td><td>0</td><td>3D Vision</td><td>굴절 매질 inverse rendering으로 로봇과 거리 있음.</td></tr>
<tr><td>865</td><td><a href='https://arxiv.org/abs/2612.09894'>SCULPT: Spatially Constrained Updates via Learned Perceptual Trajectories for Safe Image Generation</a></td><td>22</td><td>0</td><td>Generative</td><td>안전 이미지 생성 개입 기법임.</td></tr>
<tr><td>866</td><td><a href='https://arxiv.org/abs/2612.10258'>FBD-CLIP: Discriminative Alignment via Foreground-Background Collaborative Decomposition for Long-Text CLIP Fine-Tuning</a></td><td>22</td><td>0</td><td>Multimodal</td><td>긴 텍스트 CLIP fine-tuning임.</td></tr>
<tr><td>867</td><td><a href='https://arxiv.org/abs/2612.10628'>StudentProbe: What Survives Distillation in Training-Free Video Diffusion Acceleration</a></td><td>22</td><td>0</td><td>Video</td><td>증류된 video 확산 가속기 분석임.</td></tr>
<tr><td>868</td><td><a href='https://arxiv.org/abs/2612.11002'>Inspiration Sliders: Exploring Inspiration with Training-Free Image Editing</a></td><td>22</td><td>0</td><td>CV</td><td>영감 기반 이미지 편집 슬라이더임. 로봇 무관</td></tr>
<tr><td>869</td><td><a href='https://arxiv.org/abs/2612.08824'>Throughput optimal batching of tokens for LLM Inference</a></td><td>22</td><td>0</td><td>LG</td><td>LLM 추론 batching 이론임</td></tr>
<tr><td>870</td><td><a href='https://arxiv.org/abs/2612.09048'>Not All Tokens Deserve Equal Resolution: Score-Adaptive Indexing for Sparse Attention in Long-Context LLMs</a></td><td>22</td><td>0</td><td>NLP</td><td>sparse attention indexing임</td></tr>
<tr><td>871</td><td><a href='https://arxiv.org/abs/2612.10079'>Beyond Source Code: Can Language Models Program Raw Representations?</a></td><td>22</td><td>0</td><td>NLP</td><td>LM이 raw representation을 프로그램하는지 평가함</td></tr>
<tr><td>872</td><td><a href='https://arxiv.org/abs/2612.10105'>GALA: Global Amortized Latent Attention for KV Cache Compression</a></td><td>22</td><td>0</td><td>NLP</td><td>KV cache 압축임</td></tr>
<tr><td>873</td><td><a href='https://arxiv.org/abs/2612.10487'>Where Should the Next Sample Go? A Marginal-Gain Policy for Budgeted Self-Consistency</a></td><td>22</td><td>0</td><td>NLP</td><td>budgeted self-consistency 샘플 배분임</td></tr>
<tr><td>874</td><td><a href='https://arxiv.org/abs/2612.11187'>Physics-guided mechanistic weight editing: Resolving dynamical mismatches in AI weather models with LLMs</a></td><td>22</td><td>0</td><td>Weather</td><td>기상 모델 가중치 편집으로 무관함</td></tr>
<tr><td>875</td><td><a href='https://arxiv.org/abs/2612.11244'>Exact Hessian-Commutant Learning of Orthogonal Multi-Head Softmax Attention</a></td><td>22</td><td>0</td><td>Theory</td><td>attention head 복원 이론임. 무관함</td></tr>
<tr><td>876</td><td><a href='https://arxiv.org/abs/2612.08720'>Reading and Writing: Testing Natural Language as a Causal Channel for Refusal</a></td><td>22</td><td>0</td><td>LLM Interp</td><td>거부의 인과 채널 검증임. 로봇 무관함</td></tr>
<tr><td>877</td><td><a href='https://arxiv.org/abs/2612.09323'>Syntactic-Semantic Feature Fusion for Entity Extraction in Tunnel Specification Knowledge Graph Construction</a></td><td>22</td><td>0</td><td>NLP</td><td>터널 규정 지식 그래프의 entity 추출로 도메인 특화임.</td></tr>
<tr><td>878</td><td><a href='https://arxiv.org/abs/2612.09857'>Where Listening Matters Most: A Multi-Agent Framework for Adaptive Clinical Inquiry in Therapeutic Dialogue Systems</a></td><td>22</td><td>0</td><td>NLP</td><td>상담 대화 multi-agent 틀로 도메인 응용임.</td></tr>
<tr><td>879</td><td><a href='https://arxiv.org/abs/2612.09926'>Beyond Task-Based Data for Low-Resource Languages: Language Adaptation of LLMs for Maltese</a></td><td>22</td><td>0</td><td>NLP</td><td>몰타어 LLM 언어 적응 연구로 범위가 좁음.</td></tr>
<tr><td>880</td><td><a href='https://arxiv.org/abs/2612.10024'>An Outdated Tokenizer Setting Overstates RMU Unlearning on Tiny Aya</a></td><td>22</td><td>0</td><td>NLP</td><td>tokenizer 설정이 unlearning 평가를 부풀림을 지적한 보고 성격임.</td></tr>
<tr><td>881</td><td><a href='https://arxiv.org/abs/2612.10494'>Language or Corpus? A Controlled Benchmark of Handcrafted and Pretrained Speech Representations for Cross-Lingual Emotion Recognition</a></td><td>22</td><td>0</td><td>NLP</td><td>교차 언어 음성 감정 인식 표현 비교 benchmark임.</td></tr>
<tr><td>882</td><td><a href='https://arxiv.org/abs/2612.10697'>Beyond Surface Fairness: A Bidirectional, Attribute-Level Diagnostic Framework for Measuring Implicit Bias in Generative LLMs</a></td><td>22</td><td>0</td><td>NLP</td><td>LLM 암묵 편향 진단 틀임.</td></tr>
<tr><td>883</td><td><a href='https://arxiv.org/abs/2612.10703'>MetaWriter: Turning Survey Generation from an Opaque Pipeline into a Governable Process</a></td><td>22</td><td>0</td><td>NLP</td><td>서베이 자동 생성 과정 관리 시스템임.</td></tr>
<tr><td>884</td><td><a href='https://arxiv.org/abs/2612.11008'>Optimizing LLM Personas for the Two-Agent Divergent Association Task</a></td><td>22</td><td>0</td><td>NLP</td><td>두 agent persona 최적화 실험임.</td></tr>
<tr><td>885</td><td><a href='https://arxiv.org/abs/2612.11687'>MedNav: Navigating Guideline Graphs for Evidence-Grounded Surgical Procedure Coding</a></td><td>22</td><td>0</td><td>NLP</td><td>수술 코딩용 guideline graph 탐색 응용임.</td></tr>
<tr><td>886</td><td><a href='https://arxiv.org/abs/2612.08350'>Synthetic Generation Of Formal-Informal Pairs For Autoformalization Evaluation</a></td><td>22</td><td>0</td><td>AI</td><td>autoformalization 평가용 합성 쌍 생성임.</td></tr>
<tr><td>887</td><td><a href='https://arxiv.org/abs/2612.09244'>System One Decision Models Match or Outperform Large Language Model Judges in Physician-Validated Rubric Grading at a Fraction of the Cost</a></td><td>22</td><td>0</td><td>NLP</td><td>의료 대화 평가에 System One 모델을 쓴 응용임.</td></tr>
<tr><td>888</td><td><a href='https://arxiv.org/abs/2612.09303'>Ask Twice, Search Once: Semantic Query Augmentation with a Weighted Retriever</a></td><td>22</td><td>0</td><td>NLP</td><td>query 증강 검색 개선으로 incremental함.</td></tr>
<tr><td>889</td><td><a href='https://arxiv.org/abs/2612.09625'>AscendLLM: Agentic Post-Training for Ascend Kernel Generation and Optimization</a></td><td>22</td><td>0</td><td>NLP</td><td>Ascend kernel 생성 agent post-training임.</td></tr>
<tr><td>890</td><td><a href='https://arxiv.org/abs/2612.09760'>OAK-Forge: Measuring and Mitigating Verdict Errors in AI-Infrastructure Agents</a></td><td>22</td><td>0</td><td>NLP</td><td>AI 인프라 agent의 verdict 오류 완화임.</td></tr>
<tr><td>891</td><td><a href='https://arxiv.org/abs/2612.09781'>Past the Plateau: Offline Optimization of Already-Strong Prompts</a></td><td>22</td><td>0</td><td>NLP</td><td>이미 강한 prompt의 오프라인 최적화 실증임.</td></tr>
<tr><td>892</td><td><a href='https://arxiv.org/abs/2612.10269'>Relay-Router: A Model Routing System for Real-World Agents</a></td><td>22</td><td>0</td><td>NLP</td><td>agent 모델 routing 시스템임.</td></tr>
<tr><td>893</td><td><a href='https://arxiv.org/abs/2612.10364'>Aligning LLMs with Strategic Human Feedback: Truthful Aggregation without Monetary Incentives</a></td><td>22</td><td>0</td><td>NLP</td><td>전략적 인간 피드백의 진실 집계 이론임.</td></tr>
<tr><td>894</td><td><a href='https://arxiv.org/abs/2612.11134'>Enhancing Structural Fitness Evaluation Fidelity in LLM-driven Automated Heuristic Design via Affordable Parameter Optimization</a></td><td>22</td><td>0</td><td>NLP</td><td>LLM 휴리스틱 설계 평가 보정임.</td></tr>
<tr><td>895</td><td><a href='https://arxiv.org/abs/2612.11401'>Parallelised Inference in the Event Calculus</a></td><td>22</td><td>0</td><td>AI</td><td>Event Calculus 병렬 추론임.</td></tr>
<tr><td>896</td><td><a href='https://arxiv.org/abs/2612.11567'>Armil: Verifiable Recursive Self-Improvement of AI Infrastructure</a></td><td>22</td><td>0</td><td>NLP</td><td>AI 인프라 재귀 자기개선의 검증임.</td></tr>
<tr><td>897</td><td><a href='https://arxiv.org/abs/2612.08352'>Expanded Capabilities of Isoperimetric Robots through Eulerian Routing</a></td><td>20</td><td>3</td><td>Soft Robotics</td><td>isoperimetric truss robot 경로 설계임. 학습 무관함</td></tr>
<tr><td>898</td><td><a href='https://arxiv.org/abs/2612.10232'>IntraRec: Untrained 3D Anomaly Detection via Intra-Instance Structural Recurrence</a></td><td>20</td><td>1</td><td>3D Vision</td><td>산업 3D 이상 탐지 untrained 기법임.</td></tr>
<tr><td>899</td><td><a href='https://arxiv.org/abs/2612.10497'>Ensemble Detectors with Domain-Adaptive Post-Processing for Sim2Real Roadside LiDAR Object Detection</a></td><td>20</td><td>1</td><td>3D Vision</td><td>sim2real LiDAR 챌린지 솔루션임.</td></tr>
<tr><td>900</td><td><a href='https://arxiv.org/abs/2612.11118'>Applying the Blackwell-Cover Guessing Strategy to Multi-armed Bandits</a></td><td>20</td><td>1</td><td>Bandit</td><td>bandit 이론 연구로 로봇 거리 멂</td></tr>
<tr><td>901</td><td><a href='https://arxiv.org/abs/2612.11530'>Interpretable Prediction of Human Drivers&#x27; Crossing Order and Pre-Entry Speed Reduction in Unprotected Left-Turn Interactions</a></td><td>20</td><td>1</td><td>Driving</td><td>운전자 좌회전 행동 예측임. 로봇 학습 거리 있음</td></tr>
<tr><td>902</td><td><a href='https://arxiv.org/abs/2612.08249'>SFD: Scoring Fidelity to Detail in Modern VTONs</a></td><td>20</td><td>0</td><td>CV</td><td>virtual try-on 평가 지표로 로봇과 무관함.</td></tr>
<tr><td>903</td><td><a href='https://arxiv.org/abs/2612.08255'>Do Absolute Head-Pose Angles Help Fatigue Detection on Unseen Recordings and Drivers?</a></td><td>20</td><td>0</td><td>CV</td><td>운전자 피로 검출의 head pose 효과 검증으로 로봇과 무관함.</td></tr>
<tr><td>904</td><td><a href='https://arxiv.org/abs/2612.08418'>CLARA-CF: Clinically Localised, Attention-Guided, and Representation Anchored Counterfactuals for Medical Imaging</a></td><td>20</td><td>0</td><td>CV</td><td>의료 영상 counterfactual 설명으로 로봇과 무관함.</td></tr>
<tr><td>905</td><td><a href='https://arxiv.org/abs/2612.08863'>CertDefect: Sharing Normal Images for Reliable Industrial Inspection</a></td><td>20</td><td>0</td><td>CV</td><td>산업 결함 검출 임계 보정으로 로봇 연결 약함.</td></tr>
<tr><td>906</td><td><a href='https://arxiv.org/abs/2612.08933'>R$^3$: Region-Relation Reasoning for All-in-One Image Restoration</a></td><td>20</td><td>0</td><td>CV</td><td>all-in-one 복원 기법으로 incremental함.</td></tr>
<tr><td>907</td><td><a href='https://arxiv.org/abs/2612.09619'>Gradual Adversarial Transition Alignment for Robust Vision-Language Models</a></td><td>20</td><td>0</td><td>Multimodal</td><td>CLIP 적대 강건성 fine-tuning임.</td></tr>
<tr><td>908</td><td><a href='https://arxiv.org/abs/2612.09701'>Adapt to the Light, Not to the Defects: Anchored Threshold Recalibration for Visual Anomaly Detection</a></td><td>20</td><td>0</td><td>CV</td><td>이상 탐지 임계 재보정으로 로봇과 거리 있음.</td></tr>
<tr><td>909</td><td><a href='https://arxiv.org/abs/2612.09722'>Moving Without Meaning: Benchmarking Semantic Expressiveness in Co-Speech Gesture Generation</a></td><td>20</td><td>0</td><td>Generative</td><td>co-speech 제스처 의미 표현 벤치마크임.</td></tr>
<tr><td>910</td><td><a href='https://arxiv.org/abs/2612.09934'>MiniMax-H3 on Ascend NPUs: Comprehensive Optimization for Efficient Deployment</a></td><td>20</td><td>0</td><td>LG</td><td>NPU 배포 최적화 시스템 보고임.</td></tr>
<tr><td>911</td><td><a href='https://arxiv.org/abs/2612.10323'>UniGameBench: Unified Benchmark for Diverse Game Generation with Fine-Grained Vision-Grounded Verification</a></td><td>20</td><td>0</td><td>NLP</td><td>게임 생성 검증 벤치마크로 로봇과 무관함.</td></tr>
<tr><td>912</td><td><a href='https://arxiv.org/abs/2612.10402'>PaCoLA: Guiding Low-Rank Adaptation with Paired-Prototype Completion for Visual Recognition with Missing Modalities</a></td><td>20</td><td>0</td><td>Multimodal</td><td>결측 모달 LoRA 기법임.</td></tr>
<tr><td>913</td><td><a href='https://arxiv.org/abs/2612.10461'>Who Said What to Whom? Recovering Conversation Structure in Videos via Audiovisual and Language Grounding</a></td><td>20</td><td>0</td><td>Video</td><td>영화 대화 구조 복원으로 무관함.</td></tr>
<tr><td>914</td><td><a href='https://arxiv.org/abs/2612.10489'>Rethinking Connectome Proofreading: An Evidence-Gathering Vision-Language Agent Surpasses Trained Detectors</a></td><td>20</td><td>0</td><td>Multimodal</td><td>connectome proofreading VLM agent로 무관함.</td></tr>
<tr><td>915</td><td><a href='https://arxiv.org/abs/2612.10535'>PGSeg: Color-Prompted Generative Segmentation with Palette-Guided Refinement</a></td><td>20</td><td>0</td><td>CV</td><td>색상 프롬프트 생성형 분할임.</td></tr>
<tr><td>916</td><td><a href='https://arxiv.org/abs/2612.11292'>SafeGrad: A Severity-Graded Benchmark for Safety Evaluation, Defense, and Attack of Text-to-Image Models</a></td><td>20</td><td>0</td><td>Generative</td><td>T2I 안전성 벤치마크임. 로봇 무관</td></tr>
<tr><td>917</td><td><a href='https://arxiv.org/abs/2612.11413'>Automated Evaluation Framework for Training Remote Sensing Foundation Models</a></td><td>20</td><td>0</td><td>CV</td><td>원격탐사 모델 학습 중 평가 프레임워크임</td></tr>
<tr><td>918</td><td><a href='https://arxiv.org/abs/2612.11457'>LECAT: Latent Error Correction for Atmospheric Turbulence Video Restoration</a></td><td>20</td><td>0</td><td>CV</td><td>대기 난류 비디오 복원임. 로봇 무관</td></tr>
<tr><td>919</td><td><a href='https://arxiv.org/abs/2612.11701'>Parallel Instance Decoding for Language-Guided Localization in Aerial Images</a></td><td>20</td><td>0</td><td>CV</td><td>항공 영상 언어 기반 localization임</td></tr>
<tr><td>920</td><td><a href='https://arxiv.org/abs/2612.11716'>EVATalk: Accurate and Diverse Speech-driven 3D Facial Animation Synthesis with Empirical Variational Autoencoders</a></td><td>20</td><td>0</td><td>Generative</td><td>음성 기반 얼굴 애니메이션임. 로봇 무관</td></tr>
<tr><td>921</td><td><a href='https://arxiv.org/abs/2612.08237'>ForgetProbe: Selective Continual Unlearning through Subject-Relation Probing</a></td><td>20</td><td>0</td><td>NLP</td><td>연속 unlearning 탐침임. 로봇 무관</td></tr>
<tr><td>922</td><td><a href='https://arxiv.org/abs/2612.08537'>Reciprocal Label Diffusion for Learning with Noisy Labels</a></td><td>20</td><td>0</td><td>CV</td><td>noisy label 확산 학습임</td></tr>
<tr><td>923</td><td><a href='https://arxiv.org/abs/2612.08735'>When to Trust Your AI Co-Scientist? Learning Prior Reliability in Closed-Loop Bayesian Optimization</a></td><td>20</td><td>0</td><td>LG</td><td>Bayesian optimization prior 신뢰도임</td></tr>
<tr><td>924</td><td><a href='https://arxiv.org/abs/2612.08980'>Fragile Parameters</a></td><td>20</td><td>0</td><td>NLP</td><td>LLM 취약 파라미터 분석임</td></tr>
<tr><td>925</td><td><a href='https://arxiv.org/abs/2612.09279'>Fisher-Weighted Riemannian Model Merging for Orthogonal Finetuning</a></td><td>20</td><td>0</td><td>LG</td><td>OFT용 Riemannian model merging임</td></tr>
<tr><td>926</td><td><a href='https://arxiv.org/abs/2612.09363'>Local Repair and Downstream Reliability in Medical VLMs: A Controlled Study</a></td><td>20</td><td>0</td><td>Multimodal</td><td>의료 VLM 국소 수정 효과 연구임</td></tr>
<tr><td>927</td><td><a href='https://arxiv.org/abs/2612.09415'>CoTaP: Co-Evolving Tools and Policy for Medical VLM Agents</a></td><td>20</td><td>0</td><td>Multimodal</td><td>의료 VLM 에이전트 tool-policy 공진화임</td></tr>
<tr><td>928</td><td><a href='https://arxiv.org/abs/2612.09633'>When There Is No Task: The Default Assistant Mode of Instruction-Tuned LLMs</a></td><td>20</td><td>0</td><td>NLP</td><td>instruction-tuned LLM 기본 모드 분석임</td></tr>
<tr><td>929</td><td><a href='https://arxiv.org/abs/2612.09699'>Splice Editor: Co-Designing Inference and Training for Agents That Write Code in Edits</a></td><td>20</td><td>0</td><td>NLP</td><td>코딩 에이전트 edit 설계임</td></tr>
<tr><td>930</td><td><a href='https://arxiv.org/abs/2612.10330'>Spectral Re-Basin for Aligning Neural Weights</a></td><td>20</td><td>0</td><td>LG</td><td>신경망 가중치 정렬임</td></tr>
<tr><td>931</td><td><a href='https://arxiv.org/abs/2612.10430'>A Mahalanobis Margin Bound on Task Confusion in Pretrained Class-Incremental Learning: From Infeasibility to Exponential Attenuation</a></td><td>20</td><td>0</td><td>LG</td><td>class-incremental 학습 이론임</td></tr>
<tr><td>932</td><td><a href='https://arxiv.org/abs/2612.11041'>VFNO: A Tensorized Volterra-Fourier Framework for Nonlinear Neural Operator Learning</a></td><td>20</td><td>0</td><td>PDE</td><td>neural operator 연구로 무관함</td></tr>
<tr><td>933</td><td><a href='https://arxiv.org/abs/2612.11099'>Dynamic Feedback-Guided Anomaly Detection under Adaptive Threats</a></td><td>20</td><td>0</td><td>Security</td><td>이상 탐지 연구로 무관함</td></tr>
<tr><td>934</td><td><a href='https://arxiv.org/abs/2612.11286'>Silent Unpairing: How Mid-Training Probes Break Same-Seed Comparisons and Can Enable Selection Bias</a></td><td>20</td><td>0</td><td>ML Methodology</td><td>seed 비교 편향 분석임. 무관함</td></tr>
<tr><td>935</td><td><a href='https://arxiv.org/abs/2612.11488'>Adaptive Continuum-Armed Bandits under Hölder Gap Drift</a></td><td>20</td><td>0</td><td>Bandit</td><td>continuum-armed bandit 이론임. 무관함</td></tr>
<tr><td>936</td><td><a href='https://arxiv.org/abs/2612.11624'>Interpretable Multimodal Data Fusion via Optimal Transport Alignment and Feature Graph Embedding</a></td><td>20</td><td>0</td><td>Multimodal</td><td>optimal transport 멀티모달 융합임. 무관함</td></tr>
<tr><td>937</td><td><a href='https://arxiv.org/abs/2612.09052'>Dhīr: Sovereign Compact Foundation Models Pretrained from Scratch on TPUs</a></td><td>20</td><td>0</td><td>LLM</td><td>compact foundation model 사전학습 보고임. 로봇 무관함</td></tr>
<tr><td>938</td><td><a href='https://arxiv.org/abs/2612.09226'>Imperio Argentina no es un nombre de PER. An analysis of spans in Spanish NER datasets</a></td><td>20</td><td>0</td><td>NLP</td><td>스페인어 NER 데이터셋 span 분석으로 범위가 좁음.</td></tr>
<tr><td>939</td><td><a href='https://arxiv.org/abs/2612.09668'>HalluSination: A Multi-Task, Multi-Domain Sinhala Hallucination Benchmark</a></td><td>20</td><td>0</td><td>NLP</td><td>싱할라어 hallucination benchmark로 데이터셋 기여임.</td></tr>
<tr><td>940</td><td><a href='https://arxiv.org/abs/2612.09840'>Grounding the Translation of Instruction Data in a Term Bank: 1.5 Million Icelandic Conversations</a></td><td>20</td><td>0</td><td>NLP</td><td>아이슬란드어 번역 instruction 데이터 공개로 data 기여임.</td></tr>
<tr><td>941</td><td><a href='https://arxiv.org/abs/2612.09879'>The Devil Is in the Digits: Verifying Vietnamese Financial Claims with ViFinFactCheck</a></td><td>20</td><td>0</td><td>NLP</td><td>베트남어 금융 claim 검증 benchmark로 데이터셋 기여임.</td></tr>
<tr><td>942</td><td><a href='https://arxiv.org/abs/2612.10569'>Capturing the Informativeness of Spoken Code-Switched Conversations: A Case Study of Mandarin-English Discourse Styles</a></td><td>20</td><td>0</td><td>NLP</td><td>코드 전환 대화 정보성 분석 사례 연구임.</td></tr>
<tr><td>943</td><td><a href='https://arxiv.org/abs/2612.10600'>Translating Editorial Requirements into Traceable Architecture: Toward a Structurally Robust and Verification-Aware Agentic News Pipeline</a></td><td>20</td><td>0</td><td>NLP</td><td>뉴스 agent 파이프라인 설계 경험 기술임.</td></tr>
<tr><td>944</td><td><a href='https://arxiv.org/abs/2612.10629'>A Comprehensive Dataset and Benchmark for Empathetic Responses in Online Communities</a></td><td>20</td><td>0</td><td>NLP</td><td>공감 응답 데이터셋 구축임.</td></tr>
<tr><td>945</td><td><a href='https://arxiv.org/abs/2612.10880'>PATHOS: Evaluating Emotional Narration in LLM-Generated Long-Form News</a></td><td>20</td><td>0</td><td>NLP</td><td>LLM 생성 뉴스의 감정 서술 평가임.</td></tr>
<tr><td>946</td><td><a href='https://arxiv.org/abs/2612.10911'>Adapting Sinhala Moderation to New Writers: A Matched-Writing Benchmark at a Fixed Human-Review Budget</a></td><td>20</td><td>0</td><td>NLP</td><td>싱할라어 moderation 적응 benchmark임.</td></tr>
<tr><td>947</td><td><a href='https://arxiv.org/abs/2612.11037'>PaperAvocado: Text-to-SVG Generation for Academic Illustrations</a></td><td>20</td><td>0</td><td>CV</td><td>학술 도식 text-to-SVG 생성 응용임.</td></tr>
<tr><td>948</td><td><a href='https://arxiv.org/abs/2612.08225'>The Riemann Proof Atlas: organising a distributed human audit of a Lean 4 development that targets Mathlib&#x27;s Riemann hypothesis</a></td><td>20</td><td>0</td><td>AI</td><td>Lean 형식 증명의 분산 감사 조직 보고임.</td></tr>
<tr><td>949</td><td><a href='https://arxiv.org/abs/2612.08453'>Learning the robust optimum: a single-loop Bayesian framework for multidisciplinary design optimization under uncertainty</a></td><td>20</td><td>0</td><td>AI</td><td>항공 설계 불확실성 최적화 응용임.</td></tr>
<tr><td>950</td><td><a href='https://arxiv.org/abs/2612.08464'>AI Versus Hackers in Sustained Offensive Cyber Engagements</a></td><td>20</td><td>0</td><td>AI</td><td>AI 대 해커 사이버 공방 비교임.</td></tr>
<tr><td>951</td><td><a href='https://arxiv.org/abs/2612.08526'>A Neuro-Symbolic Temporal Reasoning Framework for Multivariate Healthcare Time-Series Data</a></td><td>20</td><td>0</td><td>AI</td><td>의료 시계열 neuro-symbolic 이상 탐지임.</td></tr>
<tr><td>952</td><td><a href='https://arxiv.org/abs/2612.08567'>KQE-FM: a training-free quantum foundation model for reproducible single-cell discovery</a></td><td>20</td><td>0</td><td>LG</td><td>양자 기반 single-cell 모델로 로봇과 무관함.</td></tr>
<tr><td>953</td><td><a href='https://arxiv.org/abs/2612.08880'>SMCF: Brain-Inspired Spiking Multi-Compartment Fusion for Multimodal Sentiment Analysis</a></td><td>20</td><td>0</td><td>Multimodal</td><td>spiking 구조 감성 분석임.</td></tr>
<tr><td>954</td><td><a href='https://arxiv.org/abs/2612.10303'>NIMBUS: Benchmarking Data and Model Design for Long-Horizon Nowcasting</a></td><td>20</td><td>0</td><td>LG</td><td>강수 nowcasting benchmark임.</td></tr>
<tr><td>955</td><td><a href='https://arxiv.org/abs/2612.10354'>Nanolize Code with Agents</a></td><td>20</td><td>0</td><td>NLP</td><td>agent로 코드를 축소하는 도구임.</td></tr>
<tr><td>956</td><td><a href='https://arxiv.org/abs/2612.11190'>Tabular-Language Predictor: Empowering LLMs with Tabular In-Context Learning</a></td><td>20</td><td>0</td><td>LG</td><td>tabular in-context 예측에 LLM 결합임.</td></tr>
<tr><td>957</td><td><a href='https://arxiv.org/abs/2612.11366'>Tables as Graphs: A Unified GNN-Transformer Framework for In-Context Tabular Prediction</a></td><td>20</td><td>0</td><td>LG</td><td>tabular를 graph로 표현한 GNN-Transformer임.</td></tr>
<tr><td>958</td><td><a href='https://arxiv.org/abs/2612.11421'>MGraph: A Multi-Level Graph-Based System for Observing, Diagnosing, and Simulating Large-Scale LLM Training</a></td><td>20</td><td>0</td><td>LG</td><td>LLM 학습 시스템 관측 도구임.</td></tr>
<tr><td>959</td><td><a href='https://arxiv.org/abs/2612.11437'>Rosheta: Can Vision-Language Models Read What Pharmacists Read? A Benchmark for Handwritten, Code-Switched Prescriptions</a></td><td>20</td><td>0</td><td>Multimodal</td><td>처방전 판독 VLM benchmark임.</td></tr>
<tr><td>960</td><td><a href='https://arxiv.org/abs/2612.11474'>Make no mistakes: Autonomous companies in the wild</a></td><td>20</td><td>0</td><td>NLP</td><td>agent 자율 기업 논의임.</td></tr>
<tr><td>961</td><td><a href='https://arxiv.org/abs/2612.11677'>The AI Efficient Market Hypothesis: Ensemble Arbitrage and Model Monoculture</a></td><td>20</td><td>0</td><td>NLP</td><td>AI 모델 앙상블 차익 가설임.</td></tr>
<tr><td>962</td><td><a href='https://arxiv.org/abs/2612.11098'>An Open-Source Framework for Early-Stage Warehouse Planning of Mobile Robot Fleets</a></td><td>18</td><td>3</td><td>Logistics</td><td>창고 로봇 fleet 계획 오픈소스 프레임워크임. 학습 무관함</td></tr>
<tr><td>963</td><td><a href='https://arxiv.org/abs/2612.11214'>A Component-Based Approach for Developing Actions in NonHumanoid Elderly Care Robots</a></td><td>18</td><td>3</td><td>HRI</td><td>노인 돌봄 로봇 동작 설계 연구임. 디자인 중심임</td></tr>
<tr><td>964</td><td><a href='https://arxiv.org/abs/2612.11631'>Who Decides What a Care Robot Does? Healthcare Professionals&#x27; Perspectives on Delegating Care to Robots in Aging in Place</a></td><td>18</td><td>3</td><td>HRI</td><td>돌봄 로봇 위임에 대한 전문가 인식 조사임. 학습 무관함</td></tr>
<tr><td>965</td><td><a href='https://arxiv.org/abs/2612.10705'>Reflact: Resilient Decentralized Federated Learning for Embedded Intelligence in Wireless Mesh Networks</a></td><td>18</td><td>2</td><td>LG</td><td>무선 메시 decentralized FL임</td></tr>
<tr><td>966</td><td><a href='https://arxiv.org/abs/2612.10739'>Inferring person-specific physiological controllers from gait and using them to predict changes with a body-aware CVAE</a></td><td>18</td><td>1</td><td>Biomechanics</td><td>보행 생리 제어기 추론임. 로봇과 거리 멂</td></tr>
<tr><td>967</td><td><a href='https://arxiv.org/abs/2612.08145'>Dianjin-DocBench: A Full-Spectrum Benchmark for Financial Document OCR</a></td><td>18</td><td>0</td><td>CV</td><td>금융 문서 OCR 벤치마크로 무관함.</td></tr>
<tr><td>968</td><td><a href='https://arxiv.org/abs/2612.08154'>Explainable Image and Weather Fusion with a Calibrated Agentic Verifier for Field Plant Disease Diagnosis</a></td><td>18</td><td>0</td><td>CV</td><td>식물 병해 진단 응용으로 무관함.</td></tr>
<tr><td>969</td><td><a href='https://arxiv.org/abs/2612.08949'>SplatStamp: Multi-View Visible Watermarking for Feed-Forward 3D Gaussian Splatting</a></td><td>18</td><td>0</td><td>3D Vision</td><td>3DGS 워터마킹으로 로봇과 무관함.</td></tr>
<tr><td>970</td><td><a href='https://arxiv.org/abs/2612.09021'>NORTH: a training-free Near-identical Object mask Recovery and Tracking Harness improves SAM3 precision on look-alike mice</a></td><td>18</td><td>0</td><td>CV</td><td>실험 쥐 추적용 SAM3 보정 도구임.</td></tr>
<tr><td>971</td><td><a href='https://arxiv.org/abs/2612.09646'>FAINT: A Factor-Controlled Video Generator and Dataset for Infrared Small-Target Detection</a></td><td>18</td><td>0</td><td>Video</td><td>적외선 소형 표적 합성 생성기로 무관함.</td></tr>
<tr><td>972</td><td><a href='https://arxiv.org/abs/2612.10450'>Toward Semantically-Consistent Tuning-Free Customization for Rectified Flow Transformers</a></td><td>18</td><td>0</td><td>Generative</td><td>tuning-free 커스터마이징 기법임.</td></tr>
<tr><td>973</td><td><a href='https://arxiv.org/abs/2612.10611'>PointSimAD: Training-free Zero-shot 3D Anomaly Detection via Intrinsic Self-similarity</a></td><td>18</td><td>0</td><td>3D Vision</td><td>zero-shot 3D 이상 탐지임.</td></tr>
<tr><td>974</td><td><a href='https://arxiv.org/abs/2612.10699'>TanField: Local Geometric Reference Fields for Training-Free 3D Anomaly Detection</a></td><td>18</td><td>0</td><td>3D Vision</td><td>training-free 3D 이상 탐지임.</td></tr>
<tr><td>975</td><td><a href='https://arxiv.org/abs/2612.11300'>Saliency-Conditioned Nonlinear Representation Learning for Infrared Small Target Detection</a></td><td>18</td><td>0</td><td>CV</td><td>적외선 소표적 검출임. 로봇 무관</td></tr>
<tr><td>976</td><td><a href='https://arxiv.org/abs/2612.11557'>Video Forensic Self-Descriptions: Leveraging Temporally Distributed Forensic Microstructures for Zero-Shot Detection of AI-Generated Videos</a></td><td>18</td><td>0</td><td>Video</td><td>AI 생성 비디오 탐지임. 로봇 무관</td></tr>
<tr><td>977</td><td><a href='https://arxiv.org/abs/2612.08755'>Preconditioning and Momentum Are All You Need for High-dimensional Linear Regression</a></td><td>18</td><td>0</td><td>LG</td><td>선형 회귀 이론임</td></tr>
<tr><td>978</td><td><a href='https://arxiv.org/abs/2612.09079'>LLMGD: Compressing LLMs with Layerwise Geodesic Distances</a></td><td>18</td><td>0</td><td>NLP</td><td>LLM 압축 지표임</td></tr>
<tr><td>979</td><td><a href='https://arxiv.org/abs/2612.09563'>Time-Aware Wasserstein Autoencoders via the Noise Outsourcing Lemma</a></td><td>18</td><td>0</td><td>LG</td><td>time-aware Wasserstein autoencoder임</td></tr>
<tr><td>980</td><td><a href='https://arxiv.org/abs/2612.09742'>Linear Contextual Bandits with Quasi-Optimism</a></td><td>18</td><td>0</td><td>RL</td><td>contextual bandit 이론임</td></tr>
<tr><td>981</td><td><a href='https://arxiv.org/abs/2612.10093'>Regret-Me-Not: Certifying Training Order via Subset-Bellman Inequalities</a></td><td>18</td><td>0</td><td>LG</td><td>학습 순서 regret 인증임</td></tr>
<tr><td>982</td><td><a href='https://arxiv.org/abs/2612.10249'>HERA: High Effective Rank Adaptation via Kronecker-Structured Bases for Parameter-Efficient Fine-Tuning</a></td><td>18</td><td>0</td><td>NLP</td><td>PEFT용 HERA임</td></tr>
<tr><td>983</td><td><a href='https://arxiv.org/abs/2612.10452'>The Structural Bias of $\ell_2$-Regularized Cross-Entropy Heads in Class-Incremental Learning: Characterization, Limits, and a Gauge-Anchoring Fix</a></td><td>18</td><td>0</td><td>LG</td><td>class-incremental head 편향임</td></tr>
<tr><td>984</td><td><a href='https://arxiv.org/abs/2612.10914'>FedInteract: Shapley Interactions Shape Learning Coalitions in Federated Learning</a></td><td>18</td><td>0</td><td>FL</td><td>federated learning 기여도 평가 연구로 무관함</td></tr>
<tr><td>985</td><td><a href='https://arxiv.org/abs/2612.10981'>Auditing and Extending Constant-Memory Hybrid Reasoning Models: Theory, Intervention-Based Diagnostics, and Transactional Serving on EdgeRock-4B</a></td><td>18</td><td>0</td><td>LLM</td><td>특정 모델 감사 및 serving 연구로 무관함</td></tr>
<tr><td>986</td><td><a href='https://arxiv.org/abs/2612.11095'>ExactLLM: Exhaustively Evaluated Language-Model Games for Benchmarking Shapley Value and Interaction Estimators</a></td><td>18</td><td>0</td><td>XAI</td><td>Shapley 추정 벤치마크로 무관함</td></tr>
<tr><td>987</td><td><a href='https://arxiv.org/abs/2612.11247'>Complete Basis Canonicalization of Laplacian Eigenspaces with Moment n-Tuples</a></td><td>18</td><td>0</td><td>GNN</td><td>Laplacian 고유공간 canonicalization임. 무관함</td></tr>
<tr><td>988</td><td><a href='https://arxiv.org/abs/2612.11252'>miniREM: a few-pass EM algorithm for Gaussian mixtures</a></td><td>18</td><td>0</td><td>Clustering</td><td>GMM EM 알고리즘 효율화임. 무관함</td></tr>
<tr><td>989</td><td><a href='https://arxiv.org/abs/2612.11476'>Optimal-Value Estimation in Linear Bandits: Geometry, Randomization, and Adaptivity</a></td><td>18</td><td>0</td><td>Bandit</td><td>선형 bandit 이론으로 무관함</td></tr>
<tr><td>990</td><td><a href='https://arxiv.org/abs/2612.11657'>Towards a new topological stopping criterion for Neural Networks using Ricci Flow: The Gap Rule</a></td><td>18</td><td>0</td><td>Optimization</td><td>early stopping 기준 제안으로 무관함</td></tr>
<tr><td>991</td><td><a href='https://arxiv.org/abs/2612.08754'>Socio-Technical Alignment of Language Models and Society</a></td><td>18</td><td>0</td><td>Alignment</td><td>사회기술 정렬 논의로 무관함</td></tr>
<tr><td>992</td><td><a href='https://arxiv.org/abs/2612.09280'>Tastiera: A Hybrid Lexicon and Language-Model Approach to Diacritic Restoration, Spelling Correction and Word Prediction for Albanian</a></td><td>18</td><td>0</td><td>NLP</td><td>알바니아어 diacritic 복원 도구로 응용 범위가 좁음.</td></tr>
<tr><td>993</td><td><a href='https://arxiv.org/abs/2612.09667'>Is the creator among the commenters? Selective identification with HDAGR</a></td><td>18</td><td>0</td><td>NLP</td><td>댓글 작성자 식별 랭킹으로 범위가 좁음.</td></tr>
<tr><td>994</td><td><a href='https://arxiv.org/abs/2612.10975'>From Raw Text to Universal Dependencies Revisited: Monolingual Versus Mmultilingual Models Using Parameter-Efficient Training</a></td><td>18</td><td>0</td><td>NLP</td><td>UD 파싱 PEFT 재검토로 범위가 좁음.</td></tr>
<tr><td>995</td><td><a href='https://arxiv.org/abs/2612.11256'>Less Is More: Generating High-Impact Essay Feedback via Ranked LLM Revisions</a></td><td>18</td><td>0</td><td>NLP</td><td>에세이 피드백 생성 응용임.</td></tr>
<tr><td>996</td><td><a href='https://arxiv.org/abs/2612.11526'>Co-RAG: Cognitive-Distortion-Aware Retrieval-Augmented Generation for Emotional Support</a></td><td>18</td><td>0</td><td>NLP</td><td>감정 지원용 RAG임.</td></tr>
<tr><td>997</td><td><a href='https://arxiv.org/abs/2612.08245'>The optimal solution to the wrong problem? Rethinking human-AI collaboration in optimization modeling</a></td><td>18</td><td>0</td><td>AI</td><td>최적화 모델링의 인간-AI 협업 논의임.</td></tr>
<tr><td>998</td><td><a href='https://arxiv.org/abs/2612.08332'>From Safety Signals to Enterprise Actions: A Deployed Responsible AI Policy-Decision Layer and Guardrail Calibration Method</a></td><td>18</td><td>0</td><td>AI</td><td>기업 책임 AI 정책 계층 배포 보고임.</td></tr>
<tr><td>999</td><td><a href='https://arxiv.org/abs/2612.11547'>AI Safety: How Would We Know? Optimization, Evidence, and Assurance</a></td><td>18</td><td>0</td><td>AI</td><td>AI 안전 보증 서적임.</td></tr>
<tr><td>1000</td><td><a href='https://arxiv.org/abs/2612.11704'>Data-Aware Inductive Miner (Extended Version)</a></td><td>18</td><td>0</td><td>AI</td><td>data-aware process discovery임.</td></tr>
<tr><td>1001</td><td><a href='https://arxiv.org/abs/2612.08598'>Kinematic Analysis and PID Control of a Pivot-Free Four-Limb Ball-on-Plate Platform with Exact Modelling and Experimental Validation</a></td><td>15</td><td>2</td><td>Control</td><td>ball-on-plate 플랫폼 PID 제어 연구임. 학습 무관함</td></tr>
<tr><td>1002</td><td><a href='https://arxiv.org/abs/2612.08137'>One million annotated historical Manchu word images from the Staatsbibliothek zu Berlin</a></td><td>15</td><td>0</td><td>CV</td><td>만주어 단어 이미지 데이터셋으로 로봇과 무관함.</td></tr>
<tr><td>1003</td><td><a href='https://arxiv.org/abs/2612.08156'>Solar Filament Instance Segmentation with Native Maps and Detector Evidence</a></td><td>15</td><td>0</td><td>CV</td><td>태양 필라멘트 분할 대회 솔루션으로 무관함.</td></tr>
<tr><td>1004</td><td><a href='https://arxiv.org/abs/2612.08239'>DNA Methylation-Component Regression for Tumor Lineage Classification from H&amp;E Whole-Slide Images</a></td><td>15</td><td>0</td><td>CV</td><td>병리 영상 DNA 메틸화 회귀로 로봇과 무관함.</td></tr>
<tr><td>1005</td><td><a href='https://arxiv.org/abs/2612.08269'>TME-Context: Biologically Grounded Tumor Microenvironment Conditioning for Few-Shot Whole-Slide Image Classification</a></td><td>15</td><td>0</td><td>CV</td><td>병리 WSI few-shot 분류로 무관함.</td></tr>
<tr><td>1006</td><td><a href='https://arxiv.org/abs/2612.08378'>Benchmarking Deep Learning and Classical Computer Vision for Mosquito Detection: Accuracy, Localization, and Computational Trade-offs</a></td><td>15</td><td>0</td><td>CV</td><td>모기 검출 벤치마크로 무관함.</td></tr>
<tr><td>1007</td><td><a href='https://arxiv.org/abs/2612.08414'>RAGOR-CT: Learning Where and How to Retrieve Organ-Specific Evidence via Reinforcement Learning for 3D CT Radiology Report Generation</a></td><td>15</td><td>0</td><td>Multimodal</td><td>CT 보고서 생성 RL 검색으로 의료 도메인임.</td></tr>
<tr><td>1008</td><td><a href='https://arxiv.org/abs/2612.08446'>Outcome-Guided Contrastive Learning for Survival Prediction from Histopathology Images</a></td><td>15</td><td>0</td><td>CV</td><td>병리 생존 예측 contrastive learning으로 무관함.</td></tr>
<tr><td>1009</td><td><a href='https://arxiv.org/abs/2612.08448'>Accuracy on imbalanced whole-slide image benchmarks overstates the diagnostic ability of pathology vision-language models</a></td><td>15</td><td>0</td><td>Multimodal</td><td>병리 VLM 벤치마크 편향 분석으로 무관함.</td></tr>
<tr><td>1010</td><td><a href='https://arxiv.org/abs/2612.08458'>Stain and shift monitoring in digital pathology AI: can a monitor tell when changes harm diagnostic accuracy? A pre-registered five-hospital study</a></td><td>15</td><td>0</td><td>CV</td><td>병리 AI 모니터링 연구로 무관함.</td></tr>
<tr><td>1011</td><td><a href='https://arxiv.org/abs/2612.08469'>LongShot: Query-Aware Embedding Spaces for Long-Tailed Image Search in Multimodal Retrieval-Augmented Generation</a></td><td>15</td><td>0</td><td>Multimodal</td><td>담배 제품 이미지 검색 RAG로 무관함.</td></tr>
<tr><td>1012</td><td><a href='https://arxiv.org/abs/2612.08487'>PLAID: Patch Gaussian Latent Discriminant Modeling for Few-Shot Biometric Image Verification</a></td><td>15</td><td>0</td><td>CV</td><td>생체 이미지 few-shot 검증으로 무관함.</td></tr>
<tr><td>1013</td><td><a href='https://arxiv.org/abs/2612.08488'>Grounding 3D CT Report Generation with Citable Evidence</a></td><td>15</td><td>0</td><td>Multimodal</td><td>CT 보고서 근거 인용 생성으로 의료 도메인임.</td></tr>
<tr><td>1014</td><td><a href='https://arxiv.org/abs/2612.08496'>BioThread: Tracing Claim-Evidence Reasoning in Biomedical Scientific Figures</a></td><td>15</td><td>0</td><td>Multimodal</td><td>생의학 논문 그림 추론 벤치마크로 무관함.</td></tr>
<tr><td>1015</td><td><a href='https://arxiv.org/abs/2612.08687'>HAPE: Hybrid Alignment of Pretrained Encoders for Face-Voice Association Across Languages and Gender</a></td><td>15</td><td>0</td><td>Multimodal</td><td>얼굴-음성 연관 챌린지 솔루션으로 무관함.</td></tr>
<tr><td>1016</td><td><a href='https://arxiv.org/abs/2612.08696'>D-CMEG: Learning Deformable Cross-Modal Emotion Graphs for Talking Head Emotion Editing</a></td><td>15</td><td>0</td><td>CV</td><td>talking head 감정 편집으로 로봇과 무관함.</td></tr>
<tr><td>1017</td><td><a href='https://arxiv.org/abs/2612.08723'>ADAPT: Adaptive Discrepancy Alignment for Pretraining-Free Test-Time Low-Dose CT Restoration</a></td><td>15</td><td>0</td><td>CV</td><td>저선량 CT 복원으로 무관함.</td></tr>
<tr><td>1018</td><td><a href='https://arxiv.org/abs/2612.08814'>Structural Priors Enhance Gait Recognition with Large Vision Models</a></td><td>15</td><td>0</td><td>CV</td><td>보행 인식 구조 prior로 로봇과 무관함.</td></tr>
<tr><td>1019</td><td><a href='https://arxiv.org/abs/2612.08819'>FinAl: Fine-grained Alignment for Detail-Preserving Medical Vision-Language Pretraining</a></td><td>15</td><td>0</td><td>Multimodal</td><td>의료 VLP로 무관함.</td></tr>
<tr><td>1020</td><td><a href='https://arxiv.org/abs/2612.08905'>SAMTeacher: Student-Conditioned Online Pseudo-Label Regeneration for Weakly Supervised Camouflaged Object Detection</a></td><td>15</td><td>0</td><td>CV</td><td>약지도 위장 객체 검출로 무관함.</td></tr>
<tr><td>1021</td><td><a href='https://arxiv.org/abs/2612.09008'>LRFMixer: Efficient Crack Segmentation via Global Modeling and Frequency-Aware Detail Enhancement</a></td><td>15</td><td>0</td><td>CV</td><td>균열 분할 경량 모델로 incremental함.</td></tr>
<tr><td>1022</td><td><a href='https://arxiv.org/abs/2612.09088'>Fair Image Classifiers Under Unknown Distribution Shifts</a></td><td>15</td><td>0</td><td>CV</td><td>분포 이동 하 공정성 분류기로 무관함.</td></tr>
<tr><td>1023</td><td><a href='https://arxiv.org/abs/2612.09103'>Character Box and Segment Combination: Simple and Effective Synthetic Data for Low-Resource Text Recognition</a></td><td>15</td><td>0</td><td>CV</td><td>저자원 문자 인식 합성 데이터로 무관함.</td></tr>
<tr><td>1024</td><td><a href='https://arxiv.org/abs/2612.09271'>CondScat: Orientation-Conditioned Wavelet Scattering for Ultra-Lightweight Crack Segmentation</a></td><td>15</td><td>0</td><td>CV</td><td>균열 분할 경량 모델로 무관함.</td></tr>
<tr><td>1025</td><td><a href='https://arxiv.org/abs/2612.09459'>Entropy-Guided Transformer for Non-Uniform Image Deblurring</a></td><td>15</td><td>0</td><td>CV</td><td>비균일 deblurring 기법임.</td></tr>
<tr><td>1026</td><td><a href='https://arxiv.org/abs/2612.09492'>Unlocking the High-Noise Regime for Faithful Real-Image Recoloring</a></td><td>15</td><td>0</td><td>Generative</td><td>이미지 recoloring 기법임.</td></tr>
<tr><td>1027</td><td><a href='https://arxiv.org/abs/2612.09512'>SPoC: Training-Free Selective Positional Control for High-Resolution Remote-Sensing Diffusion</a></td><td>15</td><td>0</td><td>Generative</td><td>원격탐사 diffusion 위치 제어임.</td></tr>
<tr><td>1028</td><td><a href='https://arxiv.org/abs/2612.09637'>GeoScaleSeg: Scale-Consistent Instruction-Driven Segmentation for Remote Sensing</a></td><td>15</td><td>0</td><td>CV</td><td>원격탐사 지시 분할로 무관함.</td></tr>
<tr><td>1029</td><td><a href='https://arxiv.org/abs/2612.09671'>SAKI: A Zero-Reference Scene-Adaptive Auto-Tuning Framework for Image Signal Processing and Photo Retouching</a></td><td>15</td><td>0</td><td>CV</td><td>ISP·retouching 자동 조정으로 무관함.</td></tr>
<tr><td>1030</td><td><a href='https://arxiv.org/abs/2612.09680'>DirMamba: Structure-Guided Directional Mamba with Uncertainty Cues for All-in-One Image Restoration</a></td><td>15</td><td>0</td><td>CV</td><td>all-in-one 복원 Mamba 기법임.</td></tr>
<tr><td>1031</td><td><a href='https://arxiv.org/abs/2612.09739'>CryoSHARP: A Unified Gaussian Splatting Framework for Homogeneous and Heterogeneous Cryo-EM Reconstruction</a></td><td>15</td><td>0</td><td>3D Vision</td><td>cryo-EM Gaussian 재구성으로 무관함.</td></tr>
<tr><td>1032</td><td><a href='https://arxiv.org/abs/2612.09786'>ROI-First Progressive Packetization and Transmission for Learned Image Codecs over Erasure Channels</a></td><td>15</td><td>0</td><td>CV</td><td>학습 코덱 전송 패킷화로 무관함.</td></tr>
<tr><td>1033</td><td><a href='https://arxiv.org/abs/2612.09881'>SeeTheFlow: Structure-Guided Flowchart Parsing</a></td><td>15</td><td>0</td><td>Multimodal</td><td>flowchart 파싱으로 무관함.</td></tr>
<tr><td>1034</td><td><a href='https://arxiv.org/abs/2612.09928'>Calibration-Guided Abstention for Aerial-Ground Person Re-Identification</a></td><td>15</td><td>0</td><td>CV</td><td>항공-지상 ReID abstention으로 무관함.</td></tr>
<tr><td>1035</td><td><a href='https://arxiv.org/abs/2612.09990'>SlideIt: Translating Generative Visual Intent into Parametric Structure-Preserving Photo Editing</a></td><td>15</td><td>0</td><td>Generative</td><td>사진 편집 파라미터화로 무관함.</td></tr>
<tr><td>1036</td><td><a href='https://arxiv.org/abs/2612.10162'>Task- and Domain-Knowledge-Guided Regression Geometry and Scale-Guided Assignment for Industrial Defect Detection</a></td><td>15</td><td>0</td><td>CV</td><td>산업 결함 검출 회귀 기하로 incremental함.</td></tr>
<tr><td>1037</td><td><a href='https://arxiv.org/abs/2612.10632'>DNMPL: Dual-Negative Multimodal Prompt Learning for Few-Shot Out-of-Distribution Detection</a></td><td>15</td><td>0</td><td>CV</td><td>CLIP OOD 프롬프트 학습임.</td></tr>
<tr><td>1038</td><td><a href='https://arxiv.org/abs/2612.10712'>AniHarness: Closed-Loop Refinement for Sparse-Sketch Animation Generation</a></td><td>15</td><td>0</td><td>Video</td><td>스케치 애니메이션 폐루프 정제임.</td></tr>
<tr><td>1039</td><td><a href='https://arxiv.org/abs/2612.10761'>GeoPaRa: Closed-Form Optimal Merging of Projection Adapters on the Grassmannian</a></td><td>15</td><td>0</td><td>Generative</td><td>어댑터 병합 폐형해임.</td></tr>
<tr><td>1040</td><td><a href='https://arxiv.org/abs/2612.10820'>SafeSG: Detect Late, Repair Early with Scene Graphs for Safer Next-Scale Autoregressive Image Generation</a></td><td>15</td><td>0</td><td>Generative</td><td>scene graph 기반 안전 이미지 생성임.</td></tr>
<tr><td>1041</td><td><a href='https://arxiv.org/abs/2612.10841'>A2CFlow: Range-Aware Rectified Flow for Efficient Adverse-Weather LiDAR Restoration</a></td><td>15</td><td>0</td><td>3D Vision</td><td>악천후 LiDAR 복원 flow임.</td></tr>
<tr><td>1042</td><td><a href='https://arxiv.org/abs/2612.10878'>Deblurring Is Solved: An Open Framework for Making Motion Deblurring Reproducible and Accessible</a></td><td>15</td><td>0</td><td>CV</td><td>deblurring 재현성 프레임워크임.</td></tr>
<tr><td>1043</td><td><a href='https://arxiv.org/abs/2612.11078'>Artificial Intelligence-Based Carotid Plaque Risk Stratification in Ultrasound: A Large-Scale Multi-Center Retrospective and Prospective Study</a></td><td>15</td><td>0</td><td>CV</td><td>경동맥 플라크 초음파 의료 연구임. 로봇 무관</td></tr>
<tr><td>1044</td><td><a href='https://arxiv.org/abs/2612.11109'>Code Currents: Visualizing Drift in How a Codebase Is Produced</a></td><td>15</td><td>0</td><td>LG</td><td>코드 변화 시각화임. 로봇 무관</td></tr>
<tr><td>1045</td><td><a href='https://arxiv.org/abs/2612.11147'>DUEL: multiclass feature selection for nearest-neighbour classifiers with one error account per class pair</a></td><td>15</td><td>0</td><td>LG</td><td>nearest-neighbour용 feature selection임. 로봇 무관</td></tr>
<tr><td>1046</td><td><a href='https://arxiv.org/abs/2612.11360'>What Sentinel-1 Adds to Dense Sentinel-2 Time Series for Canopy Height Mapping</a></td><td>15</td><td>0</td><td>CV</td><td>Sentinel 캐노피 높이 지도임. 로봇 무관</td></tr>
<tr><td>1047</td><td><a href='https://arxiv.org/abs/2612.11516'>Dual-Branch Adaptation of Geospatial Foundation Models for Satellite Image Time Series</a></td><td>15</td><td>0</td><td>CV</td><td>위성 시계열 foundation model 적응임. 로봇 무관</td></tr>
<tr><td>1048</td><td><a href='https://arxiv.org/abs/2612.07991'>Adaptive Randomized Smoothing with Certified Robustness for Mitigating Tabular Adversarial Attacks</a></td><td>15</td><td>0</td><td>LG</td><td>표 형식 데이터 randomized smoothing임. 로봇 무관</td></tr>
<tr><td>1049</td><td><a href='https://arxiv.org/abs/2612.08250'>Many Decisions, One Interface: Evaluating and Adapting Multimodal Decision Models for Industrial Classification</a></td><td>15</td><td>0</td><td>LG</td><td>산업 분류용 decision model 평가임</td></tr>
<tr><td>1050</td><td><a href='https://arxiv.org/abs/2612.08260'>Unsupervised Discovery of Individual Differences with Neural Networks</a></td><td>15</td><td>0</td><td>LG</td><td>개인차 비지도 발견임. 로봇 무관</td></tr>
<tr><td>1051</td><td><a href='https://arxiv.org/abs/2612.08361'>Cost-Aware Benchmarking of Local, Global, and Foundation Models for Time Series Forecasting</a></td><td>15</td><td>0</td><td>LG</td><td>시계열 모델 비용 인식 벤치마크임</td></tr>
<tr><td>1052</td><td><a href='https://arxiv.org/abs/2612.08432'>Computationally Indistinguishable Learnig</a></td><td>15</td><td>0</td><td>LG</td><td>계산적 구분불가 학습 이론임</td></tr>
<tr><td>1053</td><td><a href='https://arxiv.org/abs/2612.08457'>SPECTOR: Spectral Tree Operator Realization for Time-Series Priors</a></td><td>15</td><td>0</td><td>LG</td><td>시계열 합성 prior 생성기임</td></tr>
<tr><td>1054</td><td><a href='https://arxiv.org/abs/2612.08525'>Quantitative Universal Approximation and Statistical Estimation with Narrow ReLU Networks</a></td><td>15</td><td>0</td><td>LG</td><td>ReLU 네트워크 근사 이론임</td></tr>
<tr><td>1055</td><td><a href='https://arxiv.org/abs/2612.08612'>LIME: LIF Compression and Micro-architecture Design for Efficient SNN-Chiplet Deployment</a></td><td>15</td><td>0</td><td>LG</td><td>SNN chiplet 설계임</td></tr>
<tr><td>1056</td><td><a href='https://arxiv.org/abs/2612.08668'>Causilo 1.5 Technical Report</a></td><td>15</td><td>0</td><td>LG</td><td>표 형식 foundation model 기술 보고서임</td></tr>
<tr><td>1057</td><td><a href='https://arxiv.org/abs/2612.08890'>A Sample Complexity Bound for Deep Neural Networks with Frobenius and Operator Norm Constraints</a></td><td>15</td><td>0</td><td>LG</td><td>표본 복잡도 이론임</td></tr>
<tr><td>1058</td><td><a href='https://arxiv.org/abs/2612.08963'>Effective-Weight AdamW for Shared-Input LatentMoE</a></td><td>15</td><td>0</td><td>LG</td><td>LatentMoE용 AdamW 변형임</td></tr>
<tr><td>1059</td><td><a href='https://arxiv.org/abs/2612.09284'>What&#x27;s in a style: steering a reasoning model&#x27;s response to prompt injections</a></td><td>15</td><td>0</td><td>NLP</td><td>prompt injection steering임</td></tr>
<tr><td>1060</td><td><a href='https://arxiv.org/abs/2612.09572'>Matching the Never-Taught Level Is Not Forgetting: Retain-Only Fine-Tuning Exposes Calibrated Unlearning</a></td><td>15</td><td>0</td><td>NLP</td><td>LLM unlearning임</td></tr>
<tr><td>1061</td><td><a href='https://arxiv.org/abs/2612.09642'>Persona Lives in the Window: Activation Forgets, Text Remembers</a></td><td>15</td><td>0</td><td>NLP</td><td>persona 윈도우 분석임</td></tr>
<tr><td>1062</td><td><a href='https://arxiv.org/abs/2612.09773'>Finite-Round Theory of Discrete Diffusion: Dependency Depth and Space-Time Information Bounds</a></td><td>15</td><td>0</td><td>NLP</td><td>이산 diffusion 이론임</td></tr>
<tr><td>1063</td><td><a href='https://arxiv.org/abs/2612.09817'>CMoE: Coarse-Grained Structured Sparsity in LLMs for Efficient Compute and Data Movement</a></td><td>15</td><td>0</td><td>NLP</td><td>LLM 구조적 희소성임</td></tr>
<tr><td>1064</td><td><a href='https://arxiv.org/abs/2612.09932'>Beyond real hyperbolic space: network representation learning in the Bergman ball</a></td><td>15</td><td>0</td><td>LG</td><td>Bergman ball 표현 학습임</td></tr>
<tr><td>1065</td><td><a href='https://arxiv.org/abs/2612.10384'>No Sigmoid Required: Exact Feasibility for Constrained $q$EHVI</a></td><td>15</td><td>0</td><td>LG</td><td>제약 다목적 BO임</td></tr>
<tr><td>1066</td><td><a href='https://arxiv.org/abs/2612.10548'>From Rest to Rotation: Antisymmetric Attention Creates Rotating Steady States in Mean-Field Transformer Dynamics</a></td><td>15</td><td>0</td><td>LG</td><td>transformer mean-field 동역학임</td></tr>
<tr><td>1067</td><td><a href='https://arxiv.org/abs/2612.10685'>Extracting Parameters from Deep Transformers</a></td><td>15</td><td>0</td><td>LG</td><td>Transformer 파라미터 추출임</td></tr>
<tr><td>1068</td><td><a href='https://arxiv.org/abs/2612.10833'>HRFlowNet: Hierarchical Reaction-Driven GFlowNet for Million-Scale Building-Block Libraries</a></td><td>15</td><td>0</td><td>LG</td><td>분자 설계 GFlowNet 연구로 로봇과 무관함</td></tr>
<tr><td>1069</td><td><a href='https://arxiv.org/abs/2612.10898'>DiscoMol: A Novel Meta-Learning Framework for Discovering Training Rules of Molecular Property Predictors</a></td><td>15</td><td>0</td><td>LG</td><td>분자 속성 예측 meta-learning 연구로 무관함</td></tr>
<tr><td>1070</td><td><a href='https://arxiv.org/abs/2612.11198'>Sheaf-Based Geometric Transport for Structure-Based Drug Design</a></td><td>15</td><td>0</td><td>Drug Design</td><td>약물 설계 생성 모델로 무관함</td></tr>
<tr><td>1071</td><td><a href='https://arxiv.org/abs/2612.11274'>Countable Conflict Hypergraphs Characterize Hidden-Seed Randomized Multiclass Robustness</a></td><td>15</td><td>0</td><td>Theory</td><td>랜덤화 분류기 강건성 이론으로 무관함</td></tr>
<tr><td>1072</td><td><a href='https://arxiv.org/abs/2612.11327'>Pretrained Vision Transformers for Wood Microscopy via Masked Siamese Networks</a></td><td>15</td><td>0</td><td>CV</td><td>목재 현미경 ViT 사전학습으로 무관함</td></tr>
<tr><td>1073</td><td><a href='https://arxiv.org/abs/2612.11406'>ExoMend: Plug-in Residual Correction for Irregular Time Series Forecasting with Exogenous Variables</a></td><td>15</td><td>0</td><td>Time Series</td><td>불규칙 시계열 보정 adapter로 무관함</td></tr>
<tr><td>1074</td><td><a href='https://arxiv.org/abs/2612.11455'>Collaboration without Representation Alignment: Sparse Prediction Topology Learning for Vertical Graph Views</a></td><td>15</td><td>0</td><td>FL</td><td>수직 연합 그래프 학습으로 무관함</td></tr>
<tr><td>1075</td><td><a href='https://arxiv.org/abs/2612.11470'>One Character at a Time: Frustratingly Simple and Cost-Efficient Black-Box Model Equality Testing</a></td><td>15</td><td>0</td><td>LLM</td><td>LLM API 모델 동일성 검정으로 무관함</td></tr>
<tr><td>1076</td><td><a href='https://arxiv.org/abs/2612.11532'>Detection Is Not Protection: What Public Audits Certify After LLM Reranking</a></td><td>15</td><td>0</td><td>LLM</td><td>LLM reranker 감사 인증 연구로 무관함</td></tr>
<tr><td>1077</td><td><a href='https://arxiv.org/abs/2612.11563'>LLMs Hallucinate by Construction: The Neuroscience of Confabulation, Cortical Mitosis and Strange Dreams</a></td><td>15</td><td>0</td><td>LLM</td><td>LLM hallucination 주장 이론으로 무관함</td></tr>
<tr><td>1078</td><td><a href='https://arxiv.org/abs/2612.11681'>BadGNN: Multi-Class, Adaptive, and Learnable Graph Backdoor Attack</a></td><td>15</td><td>0</td><td>GNN</td><td>그래프 backdoor 공격으로 무관함</td></tr>
<tr><td>1079</td><td><a href='https://arxiv.org/abs/2612.11146'>Morpheme Boundary Marker Placement in Korean-English Neural Machine Translation</a></td><td>15</td><td>0</td><td>NLP</td><td>한영 번역 형태소 경계 표지 비교임.</td></tr>
<tr><td>1080</td><td><a href='https://arxiv.org/abs/2612.11601'>The Decodability Assessment Benchmark: Can Language Models Identify the Words a Learner Cannot Yet Read?</a></td><td>15</td><td>0</td><td>NLP</td><td>읽기 교육 decodability benchmark임.</td></tr>
<tr><td>1081</td><td><a href='https://arxiv.org/abs/2612.11651'>SindhiLLM: Continued Pretraining, Supervised Fine-Tuning, and Vocabulary Compatibility in Adapting TinyLlama to Sindhi</a></td><td>15</td><td>0</td><td>NLP</td><td>신디어 LLM 적응으로 범위가 좁음.</td></tr>
<tr><td>1082</td><td><a href='https://arxiv.org/abs/2612.08013'>EdgeTal: On-Device Agentic RAG for Privacy-Preserving Talent Discovery</a></td><td>15</td><td>0</td><td>NLP</td><td>온디바이스 채용 RAG 응용임.</td></tr>
<tr><td>1083</td><td><a href='https://arxiv.org/abs/2612.08323'>Speech-to-Text Translation for Swahili</a></td><td>15</td><td>0</td><td>NLP</td><td>스와힐리어 음성 번역 분석임.</td></tr>
<tr><td>1084</td><td><a href='https://arxiv.org/abs/2612.08405'>An Agentic Artificial Intelligence Workflow for Traceable Engineering Simulation Planning and Preparation</a></td><td>15</td><td>0</td><td>AI</td><td>공학 시뮬레이션 계획 agent 워크플로 응용임.</td></tr>
<tr><td>1085</td><td><a href='https://arxiv.org/abs/2612.08413'>HeteroDDI: Heterogeneous Graph Learning for Iatrogenic Drug-Drug Interaction Severity Prediction</a></td><td>15</td><td>0</td><td>AI</td><td>약물 상호작용 그래프 학습 응용임.</td></tr>
<tr><td>1086</td><td><a href='https://arxiv.org/abs/2612.08439'>The statistics of an abstaining seizure advisory system: chance levels and a Monte Carlo test for false reassurance</a></td><td>15</td><td>0</td><td>AI</td><td>발작 자문 시스템의 통계 검정임.</td></tr>
<tr><td>1087</td><td><a href='https://arxiv.org/abs/2612.08443'>Mechanised Integrity Gates for Machine-Generated Papers: An Anti-Fabrication Validator and What It Caught</a></td><td>15</td><td>0</td><td>AI</td><td>생성 논문 위조 방지 validator임.</td></tr>
<tr><td>1088</td><td><a href='https://arxiv.org/abs/2612.08634'>ChemFlowAgent: Expert-Audited, Skill-Grounded Multi-Agent Generation of Executable IDAES Chemical Process Simulations</a></td><td>15</td><td>0</td><td>AI</td><td>화학 공정 시뮬레이션 생성 agent 응용임.</td></tr>
<tr><td>1089</td><td><a href='https://arxiv.org/abs/2612.08729'>A Machine Learning Approach for GHI Bias Correction: Validation of Random Forest Performance Across Sub-Saharan Africa</a></td><td>15</td><td>0</td><td>LG</td><td>일사량 편향 보정 random forest 응용임.</td></tr>
<tr><td>1090</td><td><a href='https://arxiv.org/abs/2612.08840'>TC-GEM: A Temperature-Concentration Conditioned Generative Model for Electrolyte Formulation Design</a></td><td>15</td><td>0</td><td>LG</td><td>전해질 설계 생성 모델 응용임.</td></tr>
<tr><td>1091</td><td><a href='https://arxiv.org/abs/2612.08844'>TIDE: Trajectory-Informed Distillation with Hierarchical Multi-Scale Alignment for Electrolyte Property Prediction</a></td><td>15</td><td>0</td><td>LG</td><td>전해질 물성 예측 증류 응용임.</td></tr>
<tr><td>1092</td><td><a href='https://arxiv.org/abs/2612.08878'>Event-driven state-adaptive spiking GNNs for sparse temporal graph forecasting</a></td><td>15</td><td>0</td><td>LG</td><td>spiking GNN 금융 예측임.</td></tr>
<tr><td>1093</td><td><a href='https://arxiv.org/abs/2612.09034'>Verbind: A Universal Spatial Client and Consent-Gated Runtime for ECMA-430 NLIP Agents</a></td><td>15</td><td>0</td><td>AI</td><td>agent 통신 규약 클라이언트 시스템임.</td></tr>
<tr><td>1094</td><td><a href='https://arxiv.org/abs/2612.09188'>Who Gets Positioned as an Agentic Writer by AI? Span-Level Learning Analytics of Gender-Conditioned LLM Feedback</a></td><td>15</td><td>0</td><td>NLP</td><td>성별 조건 LLM 피드백 편향 분석임.</td></tr>
<tr><td>1095</td><td><a href='https://arxiv.org/abs/2612.09546'>The Dark Side of AI Creativity: Exploring the values and harms of LLM-generated solutions</a></td><td>15</td><td>0</td><td>NLP</td><td>LLM 창의 해법의 해악 탐색임.</td></tr>
<tr><td>1096</td><td><a href='https://arxiv.org/abs/2612.09621'>TranSMT: Joint Semantic Reasoning for String Transformation Constraints</a></td><td>15</td><td>0</td><td>AI</td><td>SMT 문자열 solver 의미 추론임.</td></tr>
<tr><td>1097</td><td><a href='https://arxiv.org/abs/2612.09697'>Janus-Talker: Dual-Route Affective-Cognitive Empathy Understanding for Conversational Speech Synthesis</a></td><td>15</td><td>0</td><td>NLP</td><td>공감 음성 합성 모델임.</td></tr>
<tr><td>1098</td><td><a href='https://arxiv.org/abs/2612.10226'>OntologyBench: Benchmarking How Agents Construct, Utilize, and Refine Ontologies for Enterprise Data</a></td><td>15</td><td>0</td><td>NLP</td><td>기업 데이터 ontology agent benchmark임.</td></tr>
<tr><td>1099</td><td><a href='https://arxiv.org/abs/2612.10245'>CodeRouteBench: A Quality-Constrained Benchmark for Cost-Optimal Model Routing in Coding Assistants</a></td><td>15</td><td>0</td><td>NLP</td><td>코딩 보조 모델 routing benchmark임.</td></tr>
<tr><td>1100</td><td><a href='https://arxiv.org/abs/2612.10342'>LLM personas reverse where human political disagreement is greatest</a></td><td>15</td><td>0</td><td>NLP</td><td>LLM persona의 정치 견해 재현 분석임.</td></tr>
<tr><td>1101</td><td><a href='https://arxiv.org/abs/2612.10350'>Depicting Proteins in Cells: Sequence-Conditioned Generation of Subcellular Localization Images</a></td><td>15</td><td>0</td><td>Generative</td><td>단백질 위치 이미지 생성 응용임.</td></tr>
<tr><td>1102</td><td><a href='https://arxiv.org/abs/2612.10511'>Finance Last Exam: Can Frontier Agents Survive Senior Review on Practitioner-Built Financial Work?</a></td><td>15</td><td>0</td><td>NLP</td><td>금융 업무 agent benchmark임.</td></tr>
<tr><td>1103</td><td><a href='https://arxiv.org/abs/2612.10515'>BioMedEureka: Turning Real-World Patient Journeys Into A Self-Improving Biomedical Discovery Engine</a></td><td>15</td><td>0</td><td>NLP</td><td>환자 데이터 기반 생의학 발견 agent임.</td></tr>
<tr><td>1104</td><td><a href='https://arxiv.org/abs/2612.10613'>Downstream Transfer of Scaling in Molecular Language Models</a></td><td>15</td><td>0</td><td>LG</td><td>분자 언어 모델 scaling 전이 분석임.</td></tr>
<tr><td>1105</td><td><a href='https://arxiv.org/abs/2612.10684'>Assemble from Motifs: Efficient Training-Free MILP Instance Generation via Agentic Refinement</a></td><td>15</td><td>0</td><td>LG</td><td>MILP 인스턴스 생성임.</td></tr>
<tr><td>1106</td><td><a href='https://arxiv.org/abs/2612.10772'>Production-Scale Explainable AI: An Empirical Study of Cost, Stability, and Explanation Policies</a></td><td>15</td><td>0</td><td>LG</td><td>설명 가능 AI 운영 비용 실증임.</td></tr>
<tr><td>1107</td><td><a href='https://arxiv.org/abs/2612.10870'>BDRL: Budget-Aware Dual-Fidelity Reinforcement Learning for De Novo Drug Design</a></td><td>15</td><td>0</td><td>RL</td><td>약물 설계용 예산 인식 RL임.</td></tr>
<tr><td>1108</td><td><a href='https://arxiv.org/abs/2612.10949'>ADAGE: Automated Discovery of Auto-Bidding via Blueprint Graph Evolution with a Wiki Knowledge Base</a></td><td>15</td><td>0</td><td>AI</td><td>auto-bidding 알고리즘 자동 발견임.</td></tr>
<tr><td>1109</td><td><a href='https://arxiv.org/abs/2612.10971'>EvoSVA: Evolutionary SVA Generation via Skill Learning from Verification Trajectories</a></td><td>15</td><td>0</td><td>NLP</td><td>하드웨어 SVA 생성 skill 학습임.</td></tr>
<tr><td>1110</td><td><a href='https://arxiv.org/abs/2612.11017'>Large language model priors for small-sample mode choice modelling</a></td><td>15</td><td>0</td><td>LG</td><td>LLM prior를 교통수단 선택 모델에 적용함.</td></tr>
<tr><td>1111</td><td><a href='https://arxiv.org/abs/2612.11236'>AHEAD: Association Hypergraph Enhanced Adaptive Dual-pathway Reasoning for Temporal Knowledge Graph Extrapolation</a></td><td>15</td><td>0</td><td>AI</td><td>시간 지식 그래프 외삽임.</td></tr>
<tr><td>1112</td><td><a href='https://arxiv.org/abs/2612.11277'>AgentCR: Self-Improving Agentic Recommendation by Evolving Decision Competence</a></td><td>15</td><td>0</td><td>NLP</td><td>agent 추천 자기개선임.</td></tr>
<tr><td>1113</td><td><a href='https://arxiv.org/abs/2612.11425'>Code2LiveDeck: Agentic Generation of Dynamic Presentations</a></td><td>15</td><td>0</td><td>NLP</td><td>동적 발표 자료 생성 agent임.</td></tr>
<tr><td>1114</td><td><a href='https://arxiv.org/abs/2612.11579'>Reusable self-supervised multimodal foundation model for clinical prediction across hospital decision points</a></td><td>15</td><td>0</td><td>LG</td><td>임상 예측 multimodal foundation model임.</td></tr>
<tr><td>1115</td><td><a href='https://arxiv.org/abs/2612.11592'>LLM agents refine a single-site water model</a></td><td>15</td><td>0</td><td>AI</td><td>LLM agent로 물 모델을 개선함.</td></tr>
<tr><td>1116</td><td><a href='https://arxiv.org/abs/2612.08376'>CreativeTrace: Benchmarking the Provenance of Ideas in Long Multi-Party Deliberation</a></td><td>14</td><td>0</td><td>NLP</td><td>LLM 아이디어 출처 추적 벤치마크로 무관함</td></tr>
<tr><td>1117</td><td><a href='https://arxiv.org/abs/2612.11283'>A Layered Taxonomy for Industrial Mobile Robots: Determine What Robot Suits Your Requirements</a></td><td>12</td><td>2</td><td>Taxonomy</td><td>산업용 이동 로봇 분류 체계임. 학습 무관함</td></tr>
<tr><td>1118</td><td><a href='https://arxiv.org/abs/2612.08510'>Response Variation and Quality-Constrained Recovery in a Deployed Image-Watermark Verification Workflow</a></td><td>12</td><td>0</td><td>CV</td><td>워터마크 검증 사례 분석으로 무관함.</td></tr>
<tr><td>1119</td><td><a href='https://arxiv.org/abs/2612.08596'>Interpretable Candidate Ranking for Label-Efficient Carotid Ultrasound Annotation Assistance</a></td><td>12</td><td>0</td><td>CV</td><td>경동맥 초음파 주석 보조로 무관함.</td></tr>
<tr><td>1120</td><td><a href='https://arxiv.org/abs/2612.08639'>A population-scale multimodal atlas reveals the information boundaries of skin imaging</a></td><td>12</td><td>0</td><td>CV</td><td>피부 영상 정보 경계 atlas로 무관함.</td></tr>
<tr><td>1121</td><td><a href='https://arxiv.org/abs/2612.08829'>A Unified Foundation Model for Quantitative Tumor Profiling and Interpretable Biomarker Discovery</a></td><td>12</td><td>0</td><td>CV</td><td>병리 foundation model로 무관함.</td></tr>
<tr><td>1122</td><td><a href='https://arxiv.org/abs/2612.08974'>Region-aware Hilbert-ordered Vision Mamba for radiology report generation</a></td><td>12</td><td>0</td><td>CV</td><td>방사선 보고서 생성으로 무관함.</td></tr>
<tr><td>1123</td><td><a href='https://arxiv.org/abs/2612.09014'>SARA: Spatially-Aware Relation Alignment with Dynamic Scope Control for Retrieval-Augmented Medical Vision-Language Models</a></td><td>12</td><td>0</td><td>Multimodal</td><td>의료 RAG VLM으로 무관함.</td></tr>
<tr><td>1124</td><td><a href='https://arxiv.org/abs/2612.09038'>Arrow as Anchor: Inductive-Bias Guided Reaction Parsing for Chemical Diagrams</a></td><td>12</td><td>0</td><td>CV</td><td>화학 반응 도식 파싱으로 무관함.</td></tr>
<tr><td>1125</td><td><a href='https://arxiv.org/abs/2612.09105'>Does Glyph Form Date Chinese Bronze Inscriptions? Controlling for Lexicon and Medium</a></td><td>12</td><td>0</td><td>CV</td><td>청동기 명문 연대 추정으로 무관함.</td></tr>
<tr><td>1126</td><td><a href='https://arxiv.org/abs/2612.09329'>LURIA: Cognition-Aware Anatomy-Guided JEPA for Neurodegenerative Representation Learning</a></td><td>12</td><td>0</td><td>Representation</td><td>알츠하이머 JEPA로 의료 도메인임.</td></tr>
<tr><td>1127</td><td><a href='https://arxiv.org/abs/2612.09731'>Interactive Evidence Resolution for Multimodal Sentiment Analysis</a></td><td>12</td><td>0</td><td>Multimodal</td><td>멀티모달 감성 분석으로 무관함.</td></tr>
<tr><td>1128</td><td><a href='https://arxiv.org/abs/2612.09873'>FAIR-SAR-2M: A Measured-Generated Full-Aspect SAR Dataset for Automatic Target Recognition</a></td><td>12</td><td>0</td><td>CV</td><td>SAR 표적 인식 데이터셋임.</td></tr>
<tr><td>1129</td><td><a href='https://arxiv.org/abs/2612.10298'>Vision-Language Model-Driven Methodology for Bridge Drawing Parsing and Construction Safety Risk Assessment</a></td><td>12</td><td>0</td><td>Multimodal</td><td>교량 도면 파싱으로 무관함.</td></tr>
<tr><td>1130</td><td><a href='https://arxiv.org/abs/2612.10308'>TianMu-Video: Advancing the Quality-Cost Pareto Frontier in E-Commerce Video Generation</a></td><td>12</td><td>0</td><td>Video</td><td>전자상거래 영상 생성으로 무관함.</td></tr>
<tr><td>1131</td><td><a href='https://arxiv.org/abs/2612.10337'>ReInsGen: Visual Prior-Guided Layout-to-Image Generation for Remote Sensing</a></td><td>12</td><td>0</td><td>Generative</td><td>원격탐사 layout-to-image임.</td></tr>
<tr><td>1132</td><td><a href='https://arxiv.org/abs/2612.10365'>Omni-H3-AV: Scaling Universal Audio-Video Restoration to Infinite Horizons</a></td><td>12</td><td>0</td><td>Video</td><td>오디오-비디오 복원으로 무관함.</td></tr>
<tr><td>1133</td><td><a href='https://arxiv.org/abs/2612.10368'>Post-Hoc Domain-Specific Subject Refinement for Generated Commercial Imagery</a></td><td>12</td><td>0</td><td>Generative</td><td>상업 이미지 후처리 정제임.</td></tr>
<tr><td>1134</td><td><a href='https://arxiv.org/abs/2612.10496'>EVFGen: Enhancing E-commerce Visual Effects in Video Generation via Reinforcement Learning</a></td><td>12</td><td>0</td><td>Video</td><td>전자상거래 효과 video RL임.</td></tr>
<tr><td>1135</td><td><a href='https://arxiv.org/abs/2612.10527'>PatchLocks: Strand-Based Animal Fur Reconstruction with a Geometry-Conditioned Patch Diffusion Prior</a></td><td>12</td><td>0</td><td>3D Vision</td><td>동물 털 가닥 복원으로 무관함.</td></tr>
<tr><td>1136</td><td><a href='https://arxiv.org/abs/2612.10532'>Infrared Anti-Submarine Detection for Underwater Vehicles: A Realistic Benchmark and Methodology</a></td><td>12</td><td>0</td><td>CV</td><td>적외선 대잠 탐지 벤치마크임.</td></tr>
<tr><td>1137</td><td><a href='https://arxiv.org/abs/2612.10542'>S$^2$TA: Semantic-Structural Topology Alignment for Backdoor Detection in Text-to-Image Diffusion Models</a></td><td>12</td><td>0</td><td>Generative</td><td>T2I 백도어 탐지임.</td></tr>
<tr><td>1138</td><td><a href='https://arxiv.org/abs/2612.10546'>ProgStyle: Image Style Transfer via Progressive Filtering Attention</a></td><td>12</td><td>0</td><td>Generative</td><td>스타일 전이 attention 기법임.</td></tr>
<tr><td>1139</td><td><a href='https://arxiv.org/abs/2612.10571'>Factor Forcing: Distillation Beyond Teacher Matching for Streaming Talking Avatars</a></td><td>12</td><td>0</td><td>Video</td><td>talking avatar 증류임.</td></tr>
<tr><td>1140</td><td><a href='https://arxiv.org/abs/2612.10663'>Asymmetric Temporal Modulation Distillation for Streaming Multi-Frame Infrared Small Target Detection</a></td><td>12</td><td>0</td><td>CV</td><td>적외선 소형 표적 증류임.</td></tr>
<tr><td>1141</td><td><a href='https://arxiv.org/abs/2612.10851'>AnySyn: Making Unimodal Generators Any-to-Any Multimodal from Partially Observed Modalities</a></td><td>12</td><td>0</td><td>Generative</td><td>의료 any-to-any 생성임.</td></tr>
<tr><td>1142</td><td><a href='https://arxiv.org/abs/2612.11371'>TRACE-Mel: a training-free multi-evidence AI framework for explainable and auditable melanoma assessment</a></td><td>12</td><td>0</td><td>CV</td><td>흑색종 평가 프레임워크임. 로봇 무관</td></tr>
<tr><td>1143</td><td><a href='https://arxiv.org/abs/2612.11417'>PhysConSR: Learning Fast Differentiable Physically-Informed Continuous Medical Super-Resolution via 2D Gaussians</a></td><td>12</td><td>0</td><td>CV</td><td>의료 MRI 초해상도임. 로봇 무관</td></tr>
<tr><td>1144</td><td><a href='https://arxiv.org/abs/2612.11489'>CyclePair-EF: Cardiac Cycle-Aware Prototype Reasoning over Ventricular Volume Changes for Left Ventricular Ejection Fraction Estimation</a></td><td>12</td><td>0</td><td>CV</td><td>심장 박출률 추정임. 로봇 무관</td></tr>
<tr><td>1145</td><td><a href='https://arxiv.org/abs/2612.07988'>Robust Interpretable Learning via a Single Optimal Classification Tree Trained Across Bagged Samples</a></td><td>12</td><td>0</td><td>LG</td><td>최적 분류 트리임. 로봇 무관</td></tr>
<tr><td>1146</td><td><a href='https://arxiv.org/abs/2612.08296'>SiNDAE: A Python package for simultaneous training of neural differential-algebraic systems of equations</a></td><td>12</td><td>0</td><td>LG</td><td>neural DAE 패키지임</td></tr>
<tr><td>1147</td><td><a href='https://arxiv.org/abs/2612.08302'>Towards Certified Robustness of Feature-Engineered Malware Detectors via Randomized Smoothing</a></td><td>12</td><td>0</td><td>LG</td><td>악성코드 탐지 인증 강건성임</td></tr>
<tr><td>1148</td><td><a href='https://arxiv.org/abs/2612.08456'>Chatting with the Earth: Seismic Data Processing via Multimodal Time-Series Language Models</a></td><td>12</td><td>0</td><td>LG</td><td>지진 데이터 time-series LM임</td></tr>
<tr><td>1149</td><td><a href='https://arxiv.org/abs/2612.08471'>The Price of Local Stopping in Distributed Mean Estimation</a></td><td>12</td><td>0</td><td>LG</td><td>분산 평균 추정 이론임</td></tr>
<tr><td>1150</td><td><a href='https://arxiv.org/abs/2612.08478'>SimpleFold2: Efficient Biomolecular Co-folding with Transformers</a></td><td>12</td><td>0</td><td>LG</td><td>생체분자 co-folding임. 로봇 무관</td></tr>
<tr><td>1151</td><td><a href='https://arxiv.org/abs/2612.08594'>Tropical Boundary Complexity of Deep ReLU Binary Classifiers</a></td><td>12</td><td>0</td><td>LG</td><td>ReLU 분류기 tropical 복잡도임</td></tr>
<tr><td>1152</td><td><a href='https://arxiv.org/abs/2612.08619'>Disentangling learning-rate shifts from strategy switches in human reward learning</a></td><td>12</td><td>0</td><td>LG</td><td>인간 보상 학습 모델 분석임. 로봇 무관</td></tr>
<tr><td>1153</td><td><a href='https://arxiv.org/abs/2612.08695'>KI$^2$: Simulatability-Based Interpretability Indices for Kolmogorov-Arnold Networks</a></td><td>12</td><td>0</td><td>LG</td><td>KAN 해석가능성 지표임</td></tr>
<tr><td>1154</td><td><a href='https://arxiv.org/abs/2612.08706'>Physics-Informed Neural Networks for Field-Scale Groundwater Flow in Heterogeneous Aquifers: Multi-Scale Fourier Features and a Head-Stream Function Formulation</a></td><td>12</td><td>0</td><td>LG</td><td>지하수 PINN임. 로봇 무관</td></tr>
<tr><td>1155</td><td><a href='https://arxiv.org/abs/2612.08801'>RAIL-GAD: Relation-Aware Inconsistency Learning for Cross-Domain Zero-Shot Node Anomaly Detection on Multiplex Graphs</a></td><td>12</td><td>0</td><td>LG</td><td>그래프 이상 탐지임</td></tr>
<tr><td>1156</td><td><a href='https://arxiv.org/abs/2612.08834'>QuantCrew: Multi-Agent Replication and Claim Verification in Quantitative Finance</a></td><td>12</td><td>0</td><td>NLP</td><td>금융 주장 재현 에이전트임</td></tr>
<tr><td>1157</td><td><a href='https://arxiv.org/abs/2612.09035'>Federated Short-Term Trajectory Forecasting for Data-Sparse Vessels in New York Harbor</a></td><td>12</td><td>0</td><td>LG</td><td>선박 궤적 federated 예측임</td></tr>
<tr><td>1158</td><td><a href='https://arxiv.org/abs/2612.09092'>Emptying Input Columns at a Fixed Weight Count: A Pre-Specified Placebo Test in Pruned Transformer Encoders</a></td><td>12</td><td>0</td><td>NLP</td><td>프루닝 placebo 시험임</td></tr>
<tr><td>1159</td><td><a href='https://arxiv.org/abs/2612.09123'>Accelerating Discrete Langevin Samplers via Continuous Intermediates</a></td><td>12</td><td>0</td><td>LG</td><td>이산 Langevin 샘플러임</td></tr>
<tr><td>1160</td><td><a href='https://arxiv.org/abs/2612.09148'>Verifiability by Typing for Tree Ensembles</a></td><td>12</td><td>0</td><td>LG</td><td>트리 앙상블 검증임</td></tr>
<tr><td>1161</td><td><a href='https://arxiv.org/abs/2612.09311'>RouteMatrix: Do Routers Adapt to Different Model Pools in Agentic Coding?</a></td><td>12</td><td>0</td><td>NLP</td><td>코딩 에이전트 router 벤치마크임</td></tr>
<tr><td>1162</td><td><a href='https://arxiv.org/abs/2612.09318'>Global Identifiability of Shallow Kolmogorov-Arnold Networks</a></td><td>12</td><td>0</td><td>LG</td><td>KAN 식별성 이론임</td></tr>
<tr><td>1163</td><td><a href='https://arxiv.org/abs/2612.09341'>Bootstrap Methods: Algorithmic Stability and Risk Bounds</a></td><td>12</td><td>0</td><td>LG</td><td>bootstrap 안정성 이론임</td></tr>
<tr><td>1164</td><td><a href='https://arxiv.org/abs/2612.09346'>PSyncNet-2D: Parameter-Conditioned FNO Experts with Self-Attention Fusion for Two-Dimensional Reservoir Flow Prediction</a></td><td>12</td><td>0</td><td>LG</td><td>저류층 흐름 surrogate임</td></tr>
<tr><td>1165</td><td><a href='https://arxiv.org/abs/2612.09461'>FedIDEALS: Federated Inferred-Domain Expert Routing with Branch-Specific Adaptive Layer-Wise Scaling</a></td><td>12</td><td>0</td><td>LG</td><td>federated MoE 라우팅임</td></tr>
<tr><td>1166</td><td><a href='https://arxiv.org/abs/2612.09479'>Online Inventory Optimization via Data-driven Offline Simulation</a></td><td>12</td><td>0</td><td>LG</td><td>재고 최적화임</td></tr>
<tr><td>1167</td><td><a href='https://arxiv.org/abs/2612.09491'>Bridging Geometry and Parameters: Asymmetric Prior Distillation for Aerodynamic Operator Learning</a></td><td>12</td><td>0</td><td>LG</td><td>공력 연산자 학습임</td></tr>
<tr><td>1168</td><td><a href='https://arxiv.org/abs/2612.09556'>When Does Task Alignment Survive Distribution Shift? A Controlled Low-Rank Feature Synthesis Benchmark</a></td><td>12</td><td>0</td><td>LG</td><td>feature synthesis 선형 벤치마크임</td></tr>
<tr><td>1169</td><td><a href='https://arxiv.org/abs/2612.09576'>Residence and Escape in Stochastic AdamW</a></td><td>12</td><td>0</td><td>LG</td><td>AdamW 확률 동역학 이론임</td></tr>
<tr><td>1170</td><td><a href='https://arxiv.org/abs/2612.09583'>The Role of Weight Decay in Training Data Reconstruction from Feature-Learning Networks</a></td><td>12</td><td>0</td><td>LG</td><td>학습 데이터 복원 이론임</td></tr>
<tr><td>1171</td><td><a href='https://arxiv.org/abs/2612.09728'>PLASMAFLOW: Data-driven simulation of tokamak plasma diagnostics</a></td><td>12</td><td>0</td><td>LG</td><td>토카막 진단 시뮬레이션임</td></tr>
<tr><td>1172</td><td><a href='https://arxiv.org/abs/2612.09741'>Tag Entropy: A Structure-Agnostic Curriculum Learning Framework for Graph Neural Networks</a></td><td>12</td><td>0</td><td>LG</td><td>GNN curriculum임</td></tr>
<tr><td>1173</td><td><a href='https://arxiv.org/abs/2612.09800'>How Few Labels Suffice for Prompt Alignment? An SNR Analysis with Legal Domain Validation</a></td><td>12</td><td>0</td><td>NLP</td><td>프롬프트 정렬 라벨 수 분석임</td></tr>
<tr><td>1174</td><td><a href='https://arxiv.org/abs/2612.09929'>Beyond One-Sided Likelihoods: Multimodal Conditional Typicality Flows for Causal One-Class Audio-Visual Forensics</a></td><td>12</td><td>0</td><td>Multimodal</td><td>오디오-비주얼 포렌식임</td></tr>
<tr><td>1175</td><td><a href='https://arxiv.org/abs/2612.09948'>Recovering Accuracy from Completed Fine-Tuning Searches</a></td><td>12</td><td>0</td><td>LG</td><td>fine-tuning 탐색 선택 개선임</td></tr>
<tr><td>1176</td><td><a href='https://arxiv.org/abs/2612.10064'>Why centroids starve: the averaging bias behind dead-cluster revival in moving-average k-means</a></td><td>12</td><td>0</td><td>LG</td><td>k-means 중심 기아 분석임</td></tr>
<tr><td>1177</td><td><a href='https://arxiv.org/abs/2612.10158'>Noisy isomorphism: Robust expressivity of graph neural networks</a></td><td>12</td><td>0</td><td>LG</td><td>GNN 표현력 이론임</td></tr>
<tr><td>1178</td><td><a href='https://arxiv.org/abs/2612.10318'>Robust Aggregation in Arbitrary Spaces via Quantile Distance Minimization</a></td><td>12</td><td>0</td><td>LG</td><td>일반화 median 집계임</td></tr>
<tr><td>1179</td><td><a href='https://arxiv.org/abs/2612.10410'>The Missing Certificate: Sparse Sinkhorn for Semi-Relaxed Optimal Transport</a></td><td>12</td><td>0</td><td>LG</td><td>sparse Sinkhorn임</td></tr>
<tr><td>1180</td><td><a href='https://arxiv.org/abs/2612.10526'>Preferential dynamic modeling with forward-backward smoothing</a></td><td>12</td><td>0</td><td>LG</td><td>신경 활동 forward-backward smoothing임</td></tr>
<tr><td>1181</td><td><a href='https://arxiv.org/abs/2612.10635'>FusedSpaceFed: Enhanced Federated Learning Through Dual-Space Data Fusion</a></td><td>12</td><td>0</td><td>CV</td><td>federated 영상 분류임</td></tr>
<tr><td>1182</td><td><a href='https://arxiv.org/abs/2612.10677'>Population-Driven Evaluation for Automated Local Intrinsic Dimension Estimator Design</a></td><td>12</td><td>0</td><td>LG</td><td>intrinsic dimension 추정기 설계임</td></tr>
<tr><td>1183</td><td><a href='https://arxiv.org/abs/2612.10753'>BiWA: Bi-Level Weight Adaptation for Federated Domain Generalization under Partial Class Coverage</a></td><td>12</td><td>0</td><td>CV</td><td>federated domain generalization임</td></tr>
<tr><td>1184</td><td><a href='https://arxiv.org/abs/2612.10893'>Joint Interpretability-Guided Pruning and Near-Optimal Weight Quantisation for Deep Vehicular Channel Estimators</a></td><td>12</td><td>0</td><td>Wireless</td><td>차량 채널 추정기 압축 연구로 무관함</td></tr>
<tr><td>1185</td><td><a href='https://arxiv.org/abs/2612.11072'>LDP-GB-MST: A Granular Ball MST Clustering Algorithm for Large-Scale Datasets</a></td><td>12</td><td>0</td><td>Clustering</td><td>클러스터링 알고리즘으로 무관함</td></tr>
<tr><td>1186</td><td><a href='https://arxiv.org/abs/2612.11233'>Enhancing Neural Network-Based CFD Prediction Through Synthetic Vascular Data Augmentation</a></td><td>12</td><td>0</td><td>Medical</td><td>혈관 CFD 예측 데이터 증강으로 무관함</td></tr>
<tr><td>1187</td><td><a href='https://arxiv.org/abs/2612.11257'>Support Vector Machines as Degenerate Fermi and Bose Systems: Exclusion, Residual Entropy and Condensation in Margin Classifiers</a></td><td>12</td><td>0</td><td>Theory</td><td>SVM 물리 유비 연구로 무관함</td></tr>
<tr><td>1188</td><td><a href='https://arxiv.org/abs/2612.11281'>Where the Weights Are: Embedding-Aware Pruning, Distillation, and Quantization of BiLSTM Sentiment Classifiers for CPU Deployment</a></td><td>12</td><td>0</td><td>NLP</td><td>BiLSTM 압축으로 무관함</td></tr>
<tr><td>1189</td><td><a href='https://arxiv.org/abs/2612.11676'>Learning One Decision Tree Across Survival Prediction Horizons</a></td><td>12</td><td>0</td><td>Survival</td><td>생존 예측 decision tree로 무관함</td></tr>
<tr><td>1190</td><td><a href='https://arxiv.org/abs/2612.08248'>What Do Language Models and Web Agents Reconstruct About Health and Living Conditions? Temporal Provenance and Multimodal Mapping in Africa</a></td><td>12</td><td>0</td><td>Social Science</td><td>아프리카 생활 조건 추정 연구로 무관함</td></tr>
<tr><td>1191</td><td><a href='https://arxiv.org/abs/2612.08335'>Measuring Systems Frailty in LLM-Based Clinical Tools: A Label-Free Framework for Detecting Interpretive Instability, Applied to ARDS Factor Extraction</a></td><td>12</td><td>0</td><td>NLP</td><td>임상 LLM 불안정성 측정으로 무관함</td></tr>
<tr><td>1192</td><td><a href='https://arxiv.org/abs/2612.08550'>FinAuditor: A Proactive Traceable Auditor for Assessing Financial Decision Credibility and Report Quality</a></td><td>12</td><td>0</td><td>Finance</td><td>금융 보고서 평가 agent로 무관함</td></tr>
<tr><td>1193</td><td><a href='https://arxiv.org/abs/2612.08561'>PAGORAG: Provenance-Aware Graph RAG with Test-Time Adaptation for Telecommunications</a></td><td>12</td><td>0</td><td>RAG</td><td>통신 도메인 RAG로 무관함</td></tr>
<tr><td>1194</td><td><a href='https://arxiv.org/abs/2612.08630'>FoundationLoc: Decision-Anchored Output-Space Fusion of Heterogeneous Foundations for AI-Text Localization</a></td><td>12</td><td>0</td><td>NLP</td><td>AI 텍스트 위치 탐지로 무관함</td></tr>
<tr><td>1195</td><td><a href='https://arxiv.org/abs/2612.08965'>Large language models cite what they can find and read</a></td><td>12</td><td>0</td><td>NLP</td><td>LLM 인용 행동 분석으로 무관함</td></tr>
<tr><td>1196</td><td><a href='https://arxiv.org/abs/2612.09011'>Desi Agent: Code-Labelled Distillation Makes a 3B Model a Safer Multilingual Banking Agent than Its 14B Teacher</a></td><td>12</td><td>0</td><td>NLP</td><td>다국어 은행 agent 증류로 무관함</td></tr>
<tr><td>1197</td><td><a href='https://arxiv.org/abs/2612.11364'>Callboard: Agent-Assisted Venue Recommendation, Publication Planning and Deadline Tracking</a></td><td>12</td><td>0</td><td>NLP</td><td>학회 추천 웹 앱 도구임.</td></tr>
<tr><td>1198</td><td><a href='https://arxiv.org/abs/2612.08470'>Who Is Responsible When Personal Agents Buy Insurance? The Case for the Personal-Agent Broker</a></td><td>12</td><td>0</td><td>AI</td><td>보험 구매 agent 책임 논의임.</td></tr>
<tr><td>1199</td><td><a href='https://arxiv.org/abs/2612.08747'>Automated assessment of outcome reporting bias and safety signals across clinical trials using a domain-adapted language model</a></td><td>12</td><td>0</td><td>NLP</td><td>임상시험 보고 편향 평가 응용임.</td></tr>
<tr><td>1200</td><td><a href='https://arxiv.org/abs/2612.08854'>Clinically grounded large language models for personalized diabetes management with continuous glucose monitoring</a></td><td>12</td><td>0</td><td>NLP</td><td>당뇨 관리 LLM 응용임.</td></tr>
<tr><td>1201</td><td><a href='https://arxiv.org/abs/2612.09365'>VerbaOnto: Quote-Pinned Review Decisions for LLM-Built Agent Ontologies</a></td><td>12</td><td>0</td><td>NLP</td><td>agent ontology 리뷰 웹 앱임.</td></tr>
<tr><td>1202</td><td><a href='https://arxiv.org/abs/2612.09951'>Financial Forecasting from Documents Under a Fixed Inference Budget</a></td><td>12</td><td>0</td><td>NLP</td><td>금융 예측 대회 시스템 보고임.</td></tr>
<tr><td>1203</td><td><a href='https://arxiv.org/abs/2612.10071'>Trustworthy Large Language Models in Organisations: A Competence-Based Alignment Framework</a></td><td>12</td><td>0</td><td>NLP</td><td>조직 정렬 프레임워크 논의임.</td></tr>
<tr><td>1204</td><td><a href='https://arxiv.org/abs/2612.10447'>BizTrans-Bench: A Traceable, Layered Benchmark for Evaluating LLM Translation in Real-World Business Scenarios</a></td><td>12</td><td>0</td><td>NLP</td><td>비즈니스 번역 benchmark임.</td></tr>
<tr><td>1205</td><td><a href='https://arxiv.org/abs/2612.10478'>PERA: Polarity-Aware Example Retrieval-Augmented Framework for Peer Review Rebuttal Generation</a></td><td>12</td><td>0</td><td>NLP</td><td>리뷰 rebuttal 생성임.</td></tr>
<tr><td>1206</td><td><a href='https://arxiv.org/abs/2612.10858'>DERM-Clu: A Diffusion-based Explainable Representation Model using Clustering for Skin Lesion Classification</a></td><td>12</td><td>0</td><td>CV</td><td>피부 병변 설명 가능 분류임.</td></tr>
<tr><td>1207</td><td><a href='https://arxiv.org/abs/2612.10909'>Executable Ontology: Assessing Applicability Limits on a Complex Temporal Task</a></td><td>12</td><td>0</td><td>AI</td><td>executable ontology 시간 과제 적용임.</td></tr>
<tr><td>1208</td><td><a href='https://arxiv.org/abs/2612.11016'>Combining Shapes and Rules</a></td><td>12</td><td>0</td><td>AI</td><td>SHACL 규칙 결합 이론임.</td></tr>
<tr><td>1209</td><td><a href='https://arxiv.org/abs/2612.11150'>Agentic Demand Curves: When Large Language Models Become Consumers</a></td><td>12</td><td>0</td><td>NLP</td><td>LLM 소비자 수요 곡선 분석임.</td></tr>
<tr><td>1210</td><td><a href='https://arxiv.org/abs/2612.11612'>Can Ocean Dynamics Unlock Near Real-Time Underwater Acoustic Communications?</a></td><td>12</td><td>0</td><td>AI</td><td>수중 음향 통신 논의임.</td></tr>
<tr><td>1211</td><td><a href='https://arxiv.org/abs/2612.09029'>Multimodal Deep Feature Generation for the Categorization of Alzheimer&#x27;s Disease Using MRI and PET Images</a></td><td>10</td><td>0</td><td>CV</td><td>알츠하이머 MRI/PET 분류로 무관함.</td></tr>
<tr><td>1212</td><td><a href='https://arxiv.org/abs/2612.09427'>Pseudo-depth-assisted medical image segmentation via branch-specific and shared expert adaptation</a></td><td>10</td><td>0</td><td>CV</td><td>의료 분할로 무관함.</td></tr>
<tr><td>1213</td><td><a href='https://arxiv.org/abs/2612.09489'>Domain-Knowledge-Guided Hybrid Framework for Children&#x27;s Gait Visual Analysis</a></td><td>10</td><td>0</td><td>CV</td><td>어린이 보행 챌린지 솔루션으로 무관함.</td></tr>
<tr><td>1214</td><td><a href='https://arxiv.org/abs/2612.09539'>BRIM: Beyond Reference for Identity-Preserving Makeup Synthesis</a></td><td>10</td><td>0</td><td>Generative</td><td>메이크업 합성으로 무관함.</td></tr>
<tr><td>1215</td><td><a href='https://arxiv.org/abs/2612.09542'>Visara: Lesion-Aware Ordinal Learning for Diabetic Retinopathy under Heterogeneous Supervision</a></td><td>10</td><td>0</td><td>CV</td><td>당뇨망막병증 등급화로 무관함.</td></tr>
<tr><td>1216</td><td><a href='https://arxiv.org/abs/2612.09594'>MedSegHarness: A Harness for Direct and Interactive Cardiac Segmentation with Slice and Phase Context</a></td><td>10</td><td>0</td><td>CV</td><td>심장 분할 harness로 무관함.</td></tr>
<tr><td>1217</td><td><a href='https://arxiv.org/abs/2612.09802'>PGR-CEUS: Phase-Grounded Reasoning for Contrast-Enhanced Ultrasound Video Diagnosis</a></td><td>10</td><td>0</td><td>Multimodal</td><td>초음파 영상 진단 VLM으로 무관함.</td></tr>
<tr><td>1218</td><td><a href='https://arxiv.org/abs/2612.09842'>Grounding Foundation Priors: Trustworthy Low-Label Brain Tumour Segmentation via Target-Support Regularization</a></td><td>10</td><td>0</td><td>CV</td><td>뇌종양 분할로 무관함.</td></tr>
<tr><td>1219</td><td><a href='https://arxiv.org/abs/2612.10653'>TRACE: Training-Free Activation-Steered Concept Erasure for Single-Stream Diffusion Transformers</a></td><td>10</td><td>0</td><td>Generative</td><td>개념 삭제 기법임.</td></tr>
<tr><td>1220</td><td><a href='https://arxiv.org/abs/2612.10704'>Don&#x27;t Put New Wine in Old Bottles: Goal-Conditioned Redesign for Creative Ads via Design Knowledge Transfer</a></td><td>10</td><td>0</td><td>Generative</td><td>광고 디자인 전이임.</td></tr>
<tr><td>1221</td><td><a href='https://arxiv.org/abs/2612.11585'>Mobile 3-D Facial Phenotyping for Severe Obstructive Sleep Apnea: Prediction Model Development and Repeatability Assessment</a></td><td>10</td><td>0</td><td>CV</td><td>수면무호흡 얼굴 표현형 의료 연구임</td></tr>
<tr><td>1222</td><td><a href='https://arxiv.org/abs/2612.11642'>Towards Standardizing H&amp;E Biomarkers with AI: A Pan-Cancer Validation of Prognostic Value in TCGA with HETA</a></td><td>10</td><td>0</td><td>CV</td><td>병리 H&amp;E 바이오마커임. 로봇 무관</td></tr>
<tr><td>1223</td><td><a href='https://arxiv.org/abs/2612.11648'>BrainGraphFormer: Anatomy-Aware Image-to-Graph Prediction of Brain Connectivity from T1-weighted MRI</a></td><td>10</td><td>0</td><td>CV</td><td>뇌 connectome 예측임. 로봇 무관</td></tr>
<tr><td>1224</td><td><a href='https://arxiv.org/abs/2612.07986'>Context-Enriched Graph Neural Networks for EV Charging Station Energy Demand Forecasting</a></td><td>10</td><td>0</td><td>LG</td><td>EV 충전소 수요 예측임. 로봇 무관</td></tr>
<tr><td>1225</td><td><a href='https://arxiv.org/abs/2612.07993'>ZIGAT-MAE: A Context-Conditioned Zero-Inflated Graph Attention Network with Masked Autoencoders for Spatio-Temporal Urban Crime-Risk Forecasting</a></td><td>10</td><td>0</td><td>LG</td><td>도시 범죄 예측임. 로봇 무관</td></tr>
<tr><td>1226</td><td><a href='https://arxiv.org/abs/2612.07996'>Taming the Long Tail in Federated Crop Disease Diagnosis: Adaptive-Threshold Semi-Supervised Learning Under Extreme Non-IID Heterogeneity</a></td><td>10</td><td>0</td><td>LG</td><td>작물 질병 연합학습임. 로봇 무관</td></tr>
<tr><td>1227</td><td><a href='https://arxiv.org/abs/2612.08069'>Universal Differential Equations for aquatic sciences: application to forecasting lake thermal stratification</a></td><td>10</td><td>0</td><td>LG</td><td>호수 열 성층 예측임. 로봇 무관</td></tr>
<tr><td>1228</td><td><a href='https://arxiv.org/abs/2612.08281'>GuideDock: Geometry-Guided Diffusion for Rigid Protein-Protein Docking</a></td><td>10</td><td>0</td><td>LG</td><td>단백질 docking임. 로봇 무관</td></tr>
<tr><td>1229</td><td><a href='https://arxiv.org/abs/2612.08382'>Transparent Earth: A Foundation Model that Speaks Darwin&#x27;s Subsurface Dialects</a></td><td>10</td><td>0</td><td>LG</td><td>지하 지질 foundation model임. 로봇 무관</td></tr>
<tr><td>1230</td><td><a href='https://arxiv.org/abs/2612.08752'>Federated Learning vs TabPFN: Does Data Federation Still Add Value for Rare Clinical Outcomes?</a></td><td>10</td><td>0</td><td>LG</td><td>임상 federated learning 비교임</td></tr>
<tr><td>1231</td><td><a href='https://arxiv.org/abs/2612.08821'>Scale, Timing, and Structure Outside the Experts: Auditing Expert Specialisation in a Financial Mixture-of-Experts</a></td><td>10</td><td>0</td><td>LG</td><td>금융 MoE 감사임</td></tr>
<tr><td>1232</td><td><a href='https://arxiv.org/abs/2612.08859'>PAIG-Net: A Physics-Audited Interpretable Graph Neural Network for Spatiotemporal Thermomechanical Field Prediction in LPBF-Related Laser Scanning</a></td><td>10</td><td>0</td><td>LG</td><td>LPBF 열기계 예측임</td></tr>
<tr><td>1233</td><td><a href='https://arxiv.org/abs/2612.09074'>DISTINCTA: Separating Distribution Matching from Discovery in Crystal Generation</a></td><td>10</td><td>0</td><td>LG</td><td>결정 생성 평가임. 로봇 무관</td></tr>
<tr><td>1234</td><td><a href='https://arxiv.org/abs/2612.09521'>SKIP-BO: Structural knowledge-informed priors with a kernel ensemble for constrained Bayesian optimization</a></td><td>10</td><td>0</td><td>LG</td><td>구조 설계 Bayesian optimization임</td></tr>
<tr><td>1235</td><td><a href='https://arxiv.org/abs/2612.09536'>Dual-Space Discrepancy Sampling for Explainable Federated Active Learning</a></td><td>10</td><td>0</td><td>LG</td><td>federated active learning임</td></tr>
<tr><td>1236</td><td><a href='https://arxiv.org/abs/2612.09777'>Learning to Select Nodes in Branch-and-Bound via Tree-Aware Contrastive Learning</a></td><td>10</td><td>0</td><td>LG</td><td>branch-and-bound 노드 선택임</td></tr>
<tr><td>1237</td><td><a href='https://arxiv.org/abs/2612.09803'>Beyond Easy-to-Hard: Investigating Tag-Entropy-Based Training Order in Graph Neural Networks</a></td><td>10</td><td>0</td><td>LG</td><td>GNN curriculum 분석임</td></tr>
<tr><td>1238</td><td><a href='https://arxiv.org/abs/2612.09859'>EPOC: Exact Parallel Online Clustering</a></td><td>10</td><td>0</td><td>LG</td><td>온라인 군집화임</td></tr>
<tr><td>1239</td><td><a href='https://arxiv.org/abs/2612.10087'>Reversing the Roles of Signal and Noise: Modeling Noise in Astronomical Images without Paired Data</a></td><td>10</td><td>0</td><td>CV</td><td>천문 영상 잡음 모델링임</td></tr>
<tr><td>1240</td><td><a href='https://arxiv.org/abs/2612.10220'>Identifying Informative Configurations for Training Machine Learning Potentials</a></td><td>10</td><td>0</td><td>LG</td><td>기계학습 퍼텐셜 구성 선택임</td></tr>
<tr><td>1241</td><td><a href='https://arxiv.org/abs/2612.10327'>Are Hypergraph Benchmarks Truly Higher Order? An Information Theoretic Evaluation</a></td><td>10</td><td>0</td><td>LG</td><td>hypergraph 벤치마크 평가임</td></tr>
<tr><td>1242</td><td><a href='https://arxiv.org/abs/2612.10495'>Fused Geospatial Embeddings for Compact Neural Representations: A Winning Solution to the Embed2Scale Challenge</a></td><td>10</td><td>0</td><td>CV</td><td>지리공간 embedding 압축임</td></tr>
<tr><td>1243</td><td><a href='https://arxiv.org/abs/2612.10670'>ACuRe: Adaptive Curvature-Aware Rewiring for Heterophilic Node Classification</a></td><td>10</td><td>0</td><td>LG</td><td>GNN rewiring임</td></tr>
<tr><td>1244</td><td><a href='https://arxiv.org/abs/2612.10672'>MoE-DeepMONet: A mixture-of-experts deep operator network for multi-operator learning of partial differential equations with conformalized uncertainty quantification</a></td><td>10</td><td>0</td><td>LG</td><td>PDE 연산자 학습임</td></tr>
<tr><td>1245</td><td><a href='https://arxiv.org/abs/2612.11117'>Transfer Learning Framework for Data-Efficient Optimization of Synaptic Transistor Operation</a></td><td>10</td><td>0</td><td>Device</td><td>시냅스 트랜지스터 최적화로 무관함</td></tr>
<tr><td>1246</td><td><a href='https://arxiv.org/abs/2612.11297'>A supervised learning filter for column selection in column generation-and-enumeration algorithm</a></td><td>10</td><td>0</td><td>OR</td><td>column generation 필터로 무관함</td></tr>
<tr><td>1247</td><td><a href='https://arxiv.org/abs/2612.11336'>Settling Pure Differentially Private Covariance Estimation</a></td><td>10</td><td>0</td><td>Theory</td><td>차분 프라이버시 공분산 추정 이론으로 무관함</td></tr>
<tr><td>1248</td><td><a href='https://arxiv.org/abs/2612.11400'>Dual-distance optimization for geographically and temporally neural network weighted regression in surface-ocean pCO2 prediction</a></td><td>10</td><td>0</td><td>Earth Science</td><td>해양 pCO2 예측으로 무관함</td></tr>
<tr><td>1249</td><td><a href='https://arxiv.org/abs/2612.11625'>Disentangling the causal roles of cell state and abundance in spatial omics</a></td><td>10</td><td>0</td><td>Biology</td><td>공간 오믹스 인과 분석으로 무관함</td></tr>
<tr><td>1250</td><td><a href='https://arxiv.org/abs/2612.11630'>Certified Training Removes Low-Weight Failures of Neural Quantum Error Correction Decoders</a></td><td>10</td><td>0</td><td>Quantum</td><td>양자 오류 정정 디코더로 무관함</td></tr>
<tr><td>1251</td><td><a href='https://arxiv.org/abs/2612.11668'>Can Today&#x27;s Communication Technologies Support Tomorrow&#x27;s Connected and Automated Vehicles?</a></td><td>10</td><td>0</td><td>Networking</td><td>커넥티드 차량 통신 연구로 무관함</td></tr>
<tr><td>1252</td><td><a href='https://arxiv.org/abs/2612.08000'>Semantic Relatedness measurement from Wikipedia &amp; WordNet using modified Normalized Google Distance</a></td><td>10</td><td>0</td><td>NLP</td><td>의미 유사도 측정으로 무관함</td></tr>
<tr><td>1253</td><td><a href='https://arxiv.org/abs/2612.08272'>Corpora Generation for Urdu Grammatical Error Correction</a></td><td>10</td><td>0</td><td>NLP</td><td>우르두어 GEC 말뭉치로 무관함</td></tr>
<tr><td>1254</td><td><a href='https://arxiv.org/abs/2612.08502'>What LLM Agreement Can and Cannot Do for Grammatical Error Correction: Corpus Construction and Reference-Based Evaluation</a></td><td>10</td><td>0</td><td>NLP</td><td>문법 오류 교정 코퍼스 연구로 무관함</td></tr>
<tr><td>1255</td><td><a href='https://arxiv.org/abs/2612.08513'>XFLT: Exploring Techniques for Generating Cross Lingual Factually Grounded Long Text</a></td><td>10</td><td>0</td><td>NLP</td><td>교차 언어 긴 텍스트 생성으로 무관함</td></tr>
<tr><td>1256</td><td><a href='https://arxiv.org/abs/2612.08544'>UDGames v1: Verifying the Grammar of User and LLM-Generated Text with Universal Dependencies for Low-Resource Language-Learning Games</a></td><td>10</td><td>0</td><td>NLP</td><td>저자원 언어 문법 검증으로 무관함</td></tr>
<tr><td>1257</td><td><a href='https://arxiv.org/abs/2612.08710'>VeriLing: A Linguistic Measurement Framework with a Formally Verified Core</a></td><td>10</td><td>0</td><td>NLP</td><td>언어 측정 프레임워크로 무관함</td></tr>
<tr><td>1258</td><td><a href='https://arxiv.org/abs/2612.08864'>Rewriting Your Own Draft: When and Why It Helps in Document-Level Translation</a></td><td>10</td><td>0</td><td>NLP</td><td>문서 번역 재작성 분석으로 무관함</td></tr>
<tr><td>1259</td><td><a href='https://arxiv.org/abs/2612.09022'>From PDF drilling reports to a trusted database: stage-by-stage evaluation of local language models against sensor records and engineer labels</a></td><td>10</td><td>0</td><td>NLP</td><td>시추 보고서 추출로 무관함</td></tr>
<tr><td>1260</td><td><a href='https://arxiv.org/abs/2612.09065'>Personas Encode Attitudes, Demographics Encode Attributes: Probing Language Model Representations of Survey Respondents</a></td><td>10</td><td>0</td><td>NLP</td><td>설문 응답자 persona probing으로 무관함</td></tr>
<tr><td>1261</td><td><a href='https://arxiv.org/abs/2612.10377'>Agreement of chest CT report metrics with radiologist-adjudicated errors</a></td><td>10</td><td>0</td><td>NLP</td><td>흉부 CT 보고서 metric 평가임.</td></tr>
<tr><td>1262</td><td><a href='https://arxiv.org/abs/2612.10545'>CADS-Eval: A Quality Evaluation Framework for Chinese Ambient Digital Scribing</a></td><td>10</td><td>0</td><td>NLP</td><td>중국어 임상 scribing 평가 틀임.</td></tr>
<tr><td>1263</td><td><a href='https://arxiv.org/abs/2612.10964'>Structured Intervention Modeling and Reinforcement Alignment for Cognitive Behavioral Therapy Counseling</a></td><td>10</td><td>0</td><td>NLP</td><td>CBT 상담 정렬임.</td></tr>
<tr><td>1264</td><td><a href='https://arxiv.org/abs/2612.11059'>SciNA-Bloom: Science-guided AI model for cyanobacterial bloom prediction and quantitative analysis for bloom development and toxicity</a></td><td>10</td><td>0</td><td>LG</td><td>남조류 예측 응용임.</td></tr>
<tr><td>1265</td><td><a href='https://arxiv.org/abs/2612.11428'>Graph-Based Deep Learning for Compressive Behavior of 3D-Printed Concrete Columns across Layers</a></td><td>10</td><td>0</td><td>LG</td><td>3D 프린팅 콘크리트 응용임.</td></tr>
<tr><td>1266</td><td><a href='https://arxiv.org/abs/2612.11576'>Emergent-Signal Detection and Novel-Candidate Generation for Pharmacovigilance</a></td><td>10</td><td>0</td><td>LG</td><td>약물감시 신호 탐지임.</td></tr>
<tr><td>1267</td><td><a href='https://arxiv.org/abs/2612.11667'>SWELL: Distilling LLM Judgment of Corporate Disclosure into Persistent Equity Characteristics</a></td><td>10</td><td>0</td><td>NLP</td><td>기업 공시 판단 증류 금융 응용임.</td></tr>
<tr><td>1268</td><td><a href='https://arxiv.org/abs/2612.09783'>Longitudinal Structural MRI in Alzheimer&#x27;s Disease: Bridging Measurement, Progression Modeling, and Prediction</a></td><td>8</td><td>0</td><td>CV</td><td>알츠하이머 MRI 리뷰임.</td></tr>
<tr><td>1269</td><td><a href='https://arxiv.org/abs/2612.10040'>MAGFIND-CXR: A Multi-Task VLM for Multi-View Grounding of Findings and Anatomy in Chest X-rays</a></td><td>8</td><td>0</td><td>Multimodal</td><td>흉부 X선 grounding으로 무관함.</td></tr>
<tr><td>1270</td><td><a href='https://arxiv.org/abs/2612.10053'>An extended phase graph framework for bulk motion simulation with demonstration using TSE sequences on digital phantoms</a></td><td>8</td><td>0</td><td>CV</td><td>MRI 모션 시뮬레이션으로 무관함.</td></tr>
<tr><td>1271</td><td><a href='https://arxiv.org/abs/2612.10113'>SynOphsis: Unified Ophthalmic Image and Volume Generation Across Modalities and Dimensions</a></td><td>8</td><td>0</td><td>Generative</td><td>안과 영상 생성으로 무관함.</td></tr>
<tr><td>1272</td><td><a href='https://arxiv.org/abs/2612.10175'>A-CORE: An Artifact Coupling Operator for Accelerated Brain MRI Reconstruction</a></td><td>8</td><td>0</td><td>CV</td><td>MRI 복원으로 무관함.</td></tr>
<tr><td>1273</td><td><a href='https://arxiv.org/abs/2612.10541'>Do Pathology Foundation Models Survive the Smartphone? A Paired Evaluation of Nine Encoders on Microscope-Eyepiece Photographs</a></td><td>8</td><td>0</td><td>CV</td><td>병리 foundation model 평가로 무관함.</td></tr>
<tr><td>1274</td><td><a href='https://arxiv.org/abs/2612.10572'>SAM2Seq: Object-Aware Multi-Path Reasoning for Few-Shot Medical Image Segmentation</a></td><td>8</td><td>0</td><td>CV</td><td>의료 few-shot 분할임.</td></tr>
<tr><td>1275</td><td><a href='https://arxiv.org/abs/2612.10675'>DTA: Decoupled Two-Stage Vision-Language Alignment Method for Long-Tailed Dermoscopic Skin Lesion Classification</a></td><td>8</td><td>0</td><td>CV</td><td>피부 병변 분류임.</td></tr>
<tr><td>1276</td><td><a href='https://arxiv.org/abs/2612.10692'>PRESS: Pooled Regional Gene Expression for Nuclear Instance Segmentation and Subtyping in H&amp;E Images</a></td><td>8</td><td>0</td><td>CV</td><td>병리 핵 분할임.</td></tr>
<tr><td>1277</td><td><a href='https://arxiv.org/abs/2612.10694'>ProstCam: Interpretable Prostate Cancer Detection in Micro-Ultrasound under Weak Concept Supervision</a></td><td>8</td><td>0</td><td>CV</td><td>전립선 초음파로 무관함.</td></tr>
<tr><td>1278</td><td><a href='https://arxiv.org/abs/2612.10852'>SeamPainter: Learning to Paint around Cutting Seam for Image Stitching</a></td><td>8</td><td>0</td><td>CV</td><td>이미지 stitching seam임.</td></tr>
<tr><td>1279</td><td><a href='https://arxiv.org/abs/2612.10873'>Learning Editorial Decisions as Executable Caption Programs for Unscripted Entertainment</a></td><td>8</td><td>0</td><td>Video</td><td>예능 자막 편집으로 무관함.</td></tr>
<tr><td>1280</td><td><a href='https://arxiv.org/abs/2612.08008'>A Temporal Concept Bottleneck Model for Interpretable Early Warning of Sepsis</a></td><td>8</td><td>0</td><td>LG</td><td>패혈증 조기 경보 모델임. 로봇 무관</td></tr>
<tr><td>1281</td><td><a href='https://arxiv.org/abs/2612.08029'>Fast, Data-driven Congestion Management using Phase-shifting Transformers</a></td><td>8</td><td>0</td><td>LG</td><td>전력망 혼잡 관리임. 로봇 무관</td></tr>
<tr><td>1282</td><td><a href='https://arxiv.org/abs/2612.08270'>Krum, the Library: Automated Byzantine Machine Learning Experiments in Python with Orchestration</a></td><td>8</td><td>0</td><td>LG</td><td>Byzantine ML 라이브러리임</td></tr>
<tr><td>1283</td><td><a href='https://arxiv.org/abs/2612.08313'>Ensemble-IF: Ensemble-IF: Towards Protein Design for Target Conformational Populations</a></td><td>8</td><td>0</td><td>LG</td><td>단백질 설계임. 로봇 무관</td></tr>
<tr><td>1284</td><td><a href='https://arxiv.org/abs/2612.08356'>Multilateral Resistance-Guided Graph Message Passing for Trade Flow Prediction</a></td><td>8</td><td>0</td><td>LG</td><td>무역 흐름 예측임. 로봇 무관</td></tr>
<tr><td>1285</td><td><a href='https://arxiv.org/abs/2612.08412'>Generative AI for Glucose Level Prediction Using Wearable Devices</a></td><td>8</td><td>0</td><td>LG</td><td>혈당 예측임. 로봇 무관</td></tr>
<tr><td>1286</td><td><a href='https://arxiv.org/abs/2612.08434'>Deploying an Unsupervised Household-Energy Anomaly Detector on a Raspberry Pi~5: Measured Costs and an Audit of Claims Against Code</a></td><td>8</td><td>0</td><td>LG</td><td>라즈베리파이 에너지 이상 탐지임</td></tr>
<tr><td>1287</td><td><a href='https://arxiv.org/abs/2612.08917'>MaskTag: A Self-Referenced Passive Interface for Respiratory Humidity Tracking on Face-Mask Valves under Dynamic Wear</a></td><td>8</td><td>0</td><td>LG</td><td>호흡 습도 패시브 태그임</td></tr>
<tr><td>1288</td><td><a href='https://arxiv.org/abs/2612.08984'>Mathematically Guaranteed Multi-Property Inverse Molecular Design via Shared Representation and Mixed-Integer Linear Programming</a></td><td>8</td><td>0</td><td>LG</td><td>분자 역설계임</td></tr>
<tr><td>1289</td><td><a href='https://arxiv.org/abs/2612.09095'>Generative sampling with physics scoring reconstructs non-canonical glue interfaces and predicts degrader resistance</a></td><td>8</td><td>0</td><td>LG</td><td>분자 접착제 상호작용임</td></tr>
<tr><td>1290</td><td><a href='https://arxiv.org/abs/2612.09113'>An Uncertainty-Aware Decision Framework for Academic Risk Prediction Using Conformal Prediction</a></td><td>8</td><td>0</td><td>LG</td><td>학업 위험 예측임</td></tr>
<tr><td>1291</td><td><a href='https://arxiv.org/abs/2612.09125'>Graph-regularized deep tensor decomposition for multi-view clustering of heterogeneous healthcare data</a></td><td>8</td><td>0</td><td>LG</td><td>헬스케어 다시점 군집화임</td></tr>
<tr><td>1292</td><td><a href='https://arxiv.org/abs/2612.09130'>From four electrodes to minutes-ahead forecasts: streaming, transferable and personal EEG models</a></td><td>8</td><td>0</td><td>LG</td><td>EEG 수면 예측임</td></tr>
<tr><td>1293</td><td><a href='https://arxiv.org/abs/2612.09222'>An EHR foundation model for clinical decision-making in intensive care</a></td><td>8</td><td>0</td><td>LG</td><td>ICU EHR foundation model임</td></tr>
<tr><td>1294</td><td><a href='https://arxiv.org/abs/2612.09335'>TriBet: Relative E-values for Online Machine-generated Text Detection</a></td><td>8</td><td>0</td><td>NLP</td><td>기계 생성 텍스트 e-value 탐지임</td></tr>
<tr><td>1295</td><td><a href='https://arxiv.org/abs/2612.09419'>MUSS: Multi-Attribute Unlearning for Safe and Scalable Drug Recommendation</a></td><td>8</td><td>0</td><td>LG</td><td>약물 추천 unlearning임</td></tr>
<tr><td>1296</td><td><a href='https://arxiv.org/abs/2612.09436'>NanoFold: Designing Reproducible Protein Structure Benchmarks through Principled Sampling</a></td><td>8</td><td>0</td><td>LG</td><td>단백질 구조 벤치마크임</td></tr>
<tr><td>1297</td><td><a href='https://arxiv.org/abs/2612.09629'>A Simulation-Driven Attention U-Net Framework for Spatiotemporal Breast Tumor Growth Prediction Using CBIS-DDSM Dataset</a></td><td>8</td><td>0</td><td>CV</td><td>유방 종양 성장 예측임</td></tr>
<tr><td>1298</td><td><a href='https://arxiv.org/abs/2612.09799'>Reliability-aware model-dependent uncertainty placement under data asymmetry for probabilistic load forecasting</a></td><td>8</td><td>0</td><td>LG</td><td>부하 예측 불확실성임</td></tr>
<tr><td>1299</td><td><a href='https://arxiv.org/abs/2612.09837'>Near-Optimal Cosine Similarity Matrix Calibration</a></td><td>8</td><td>0</td><td>LG</td><td>cosine 유사도 행렬 보정 이론임</td></tr>
<tr><td>1300</td><td><a href='https://arxiv.org/abs/2612.09931'>Multimodal Semantic Fusion Architecture for Bangla Handwritten Character and Digit Recognition: Dataset Benchmarking and Additional OCR Evaluations</a></td><td>8</td><td>0</td><td>CV</td><td>벵골어 필기 인식임</td></tr>
<tr><td>1301</td><td><a href='https://arxiv.org/abs/2612.09977'>Transfer Learning for Robust Functional Linear Regression</a></td><td>8</td><td>0</td><td>LG</td><td>함수형 회귀 transfer 이론임</td></tr>
<tr><td>1302</td><td><a href='https://arxiv.org/abs/2612.10015'>Structured and Causally Constrained Neural Dynamics for Target-Mediated Drug Disposition</a></td><td>8</td><td>0</td><td>LG</td><td>약물 동태 신경 동역학임</td></tr>
<tr><td>1303</td><td><a href='https://arxiv.org/abs/2612.10046'>Conformal Crystal Graph Transformer with Robust Encoding of Periodic Invariance</a></td><td>8</td><td>0</td><td>LG</td><td>결정 그래프 transformer임</td></tr>
<tr><td>1304</td><td><a href='https://arxiv.org/abs/2612.10057'>IAR: Impact-Aware Recovery Scheduling for Resource-Constrained ML Feature Pipelines</a></td><td>8</td><td>0</td><td>LG</td><td>feature pipeline 복구 스케줄링임</td></tr>
<tr><td>1305</td><td><a href='https://arxiv.org/abs/2612.10062'>Center-Based Predictive Information for Pruning and Explainability of Mamba-Based EEG Classifiers: A Case Study on Depression Detection</a></td><td>8</td><td>0</td><td>LG</td><td>EEG 우울 분류 pruning임</td></tr>
<tr><td>1306</td><td><a href='https://arxiv.org/abs/2612.10103'>Towards GNN-Based Reverse Engineering of Large Gate-Level Netlists</a></td><td>8</td><td>0</td><td>LG</td><td>게이트 netlist GNN임</td></tr>
<tr><td>1307</td><td><a href='https://arxiv.org/abs/2612.10174'>Two-Stage Classification of Bank Transaction with Decision Trees and MLP-Mixer</a></td><td>8</td><td>0</td><td>LG</td><td>은행 거래 분류임</td></tr>
<tr><td>1308</td><td><a href='https://arxiv.org/abs/2612.10190'>Antenna Mesh Graph Surrogate for Knowledge Transfer Across Substrates and Structures</a></td><td>8</td><td>0</td><td>LG</td><td>안테나 surrogate임</td></tr>
<tr><td>1309</td><td><a href='https://arxiv.org/abs/2612.10352'>Generator Disagreement Acquisition for Sample-Efficient Molecular Discovery</a></td><td>8</td><td>0</td><td>LG</td><td>분자 탐색 획득임</td></tr>
<tr><td>1310</td><td><a href='https://arxiv.org/abs/2612.10393'>Compact Second-Scale Vital-Sign Forecasting via Persistence-Anchored Residual Learning</a></td><td>8</td><td>0</td><td>LG</td><td>활력 징후 예측임</td></tr>
<tr><td>1311</td><td><a href='https://arxiv.org/abs/2612.10394'>PhyTS: A Benchmark for Weak-Signal Recovery in Physics Time Series</a></td><td>8</td><td>0</td><td>LG</td><td>물리 시계열 벤치마크임</td></tr>
<tr><td>1312</td><td><a href='https://arxiv.org/abs/2612.10411'>Tolerance-Aware Reservoir Property Prediction from Wireline Logs: Representation Complementarity, Decision Sensitivity, and Offline Transfer</a></td><td>8</td><td>0</td><td>LG</td><td>저류층 물성 예측임</td></tr>
<tr><td>1313</td><td><a href='https://arxiv.org/abs/2612.10475'>Redundancy as insurance: pattern-wise evidence fusion for doubly incomplete multi-view multi-label feature selection</a></td><td>8</td><td>0</td><td>LG</td><td>다시점 feature selection임</td></tr>
<tr><td>1314</td><td><a href='https://arxiv.org/abs/2612.10485'>MolREA: Reaction-Effect Augmented Molecular Representation Learning for Property Prediction</a></td><td>8</td><td>0</td><td>LG</td><td>분자 표현 학습임</td></tr>
<tr><td>1315</td><td><a href='https://arxiv.org/abs/2612.10520'>HiMat: Hierarchical Informativeness for Materials Discovery under Distribution Shift</a></td><td>8</td><td>0</td><td>LG</td><td>재료 발견임</td></tr>
<tr><td>1316</td><td><a href='https://arxiv.org/abs/2612.10683'>B-TreeWM: A Watermark for LLM-Based Structured Decision Models</a></td><td>8</td><td>0</td><td>NLP</td><td>LLM 결정 모델 워터마크임</td></tr>
<tr><td>1317</td><td><a href='https://arxiv.org/abs/2612.10689'>LibEnc: A Liberty-Native Inductive Encoder for AI-EDA Pipelines</a></td><td>8</td><td>0</td><td>LG</td><td>EDA 셀 encoder임</td></tr>
<tr><td>1318</td><td><a href='https://arxiv.org/abs/2612.10714'>IMALCast: Intensity-Aware Multimodal Alignment Learning for Heavy-Rainfall Nowcasting</a></td><td>8</td><td>0</td><td>CV</td><td>강수 nowcasting임</td></tr>
<tr><td>1319</td><td><a href='https://arxiv.org/abs/2612.10715'>Create, Duplicate, or Be Eaten: Random-Walk Learning vs. the Pac-Man Attack</a></td><td>8</td><td>0</td><td>LG</td><td>random-walk 학습 공격 방어임</td></tr>
<tr><td>1320</td><td><a href='https://arxiv.org/abs/2612.10718'>HyProt: A Long-Context Hybrid Attention-SSM Protein Language Model and a Matched Comparison with Transformers</a></td><td>8</td><td>0</td><td>LG</td><td>단백질 언어 모델임</td></tr>
<tr><td>1321</td><td><a href='https://arxiv.org/abs/2612.09054'>Saidzoda-CA-E5-Large: Two Ways to Add Kazakh, Uzbek and Kyrgyz to a Tajik Embedder</a></td><td>8</td><td>0</td><td>NLP</td><td>타지크어 임베더 확장으로 무관함</td></tr>
<tr><td>1322</td><td><a href='https://arxiv.org/abs/2612.09082'>Too Perfect to Be Human: Detecting LLM Contamination in Survey Open-Ends Depends on Respondent Satisficing</a></td><td>8</td><td>0</td><td>Social Science</td><td>설문 LLM 오염 탐지로 무관함</td></tr>
<tr><td>1323</td><td><a href='https://arxiv.org/abs/2612.10752'>Machine-Checked Single-Seed Procedural XOR and Complete Two-Input Boolean Expressivity in Lean 4</a></td><td>5</td><td>0</td><td>LG</td><td>XOR Lean 증명임</td></tr>
<tr><td>1324</td><td><a href='https://arxiv.org/abs/2612.08613'>Parallel Ledgers and Damaged Signs in a Digital Khipu Corpus: Detecting Inter-Museum Paired Khipus and Dark-Dye Breakage Bias Across 711 Records</a></td><td>5</td><td>0</td><td>Humanities</td><td>키푸 코퍼스 분석으로 무관함</td></tr>
</tbody></table>

</details>
