# 오늘의 arXiv Top 15: 2026-12-09 (수)

> 대상: cs.CV, cs.LG, cs.RO, cs.CL, cs.AI 의 **New submissions 전수 평가**

**신규 논문 수: 전체 640편 → 중복 제거 후 640편 (이번 평가 대상 640편)**

| 카테고리 | New submissions |
|---|---|
| cs.CV | 191 |
| cs.LG | 146 |
| cs.RO | 97 |
| cs.CL | 80 |
| cs.AI | 126 |

---

## Top 15

### 1. StateWAM: Persistent World State for World Action Models (76점)

[arXiv](https://arxiv.org/abs/2612.11841) · [PDF](https://arxiv.org/pdf/2612.11841) · [alphaXiv](https://www.alphaxiv.org/abs/2612.11841) · [코드](https://github.com/guiyuzhao/StateWAM)

- **저자**: Guiyu Zhao, Longteng Guo, Jun Fu, Bin Cao, Yanghong Mei, Junyou Zhu, Rui Zhao, Jing Liu
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 70점
- **읽은 원문**: PDF 전문

> world action model에 3D voxel로 누적하는 공간 상태와 과거 상태 요약 snapshot을 붙여, 현재 관측이 가려지거나 끊겨도 이전 장면 정보를 쓰게 함. 실로봇 장기 과제 4개의 평균 성공률이 대표적 4D WAM인 X-WAM의 26.0%에서 68.5%로 오름.

**무슨 문제인가**

world action model(WAM)은 미래 영상 예측과 action 생성을 한 모델에서 같이 하지만, 매 결정 시점의 관측만 보고 행동함. 물체가 시야 밖으로 나가거나 가려지거나 카메라 입력이 잠시 끊기면 판단에 쓸 정보가 사라짐. 장기 과제에서는 지금 장면만으로는 어떤 하위 과제를 이미 끝냈는지 알 수 없음. 그래서 새 관측으로 장면 정보를 고쳐 가는 공간 상태와 지나간 진행 상황을 담는 기록이 함께 필요함.

**어떻게 푸나**

StateWAM은 Wan2.2-5B 기반 video-action diffusion transformer에 두 종류의 상태 token을 앞에 붙여 넣음. Geometry-Grounded State Updating은 여러 카메라의 VAE feature를 depth와 extrinsic으로 공유 3D voxel 격자에 올리고, voxel마다 EMA로 섞어 누적함. 깊이 측정상 비어 있다고 확인된 voxel만 지워서 옮겨진 물체의 옛 위치는 없애고, 단순히 가려진 영역은 남김. 누적된 voxel은 learnable query가 cross-attention으로 읽어 고정 개수의 spatial state token으로 만듦. Local-Global State Recalling은 이 token의 요약 snapshot을 최근 버퍼와, 서로 가장 다른 것을 고르는 farthest-point sampling 과거 버퍼에 담아 temporal state token으로 넣음. 학습 때만 쓰는 State-to-World Prediction decoder가 spatial state의 hidden state로 현재와 가까운 미래의 multi-view VAE latent를 맞히게 하여 상태 경로를 직접 감독하고, 추론 때는 떼어 냄.

**결과**

- 실로봇 장기 과제 4개(두 번 집기, 큐브 옮기기, 책상 치우기, 큐브 3개 쌓기)에서 과제당 시연 30개로 학습하고 과제당 50회 평가함. 평균 성공률이 π0.5 27.5%, X-WAM 26.0%에 비해 68.5%임.
- RMBench(과거 기억이 필요한 시뮬레이션 조작 과제 9개)의 전체 평균 성공률이 74.1%로, history를 쓰는 WAM인 DiM-WAM 69.8%와 Mem4Act 61.0%보다 높음.
- RoboTwin 2.0(양팔 조작 과제 50개)의 과제 8개에서 학습 때 없던 카메라 차단을 평가 때만 넣음(zero-shot). 모든 카메라가 4 step 동안 꺼지면 성공률이 X-WAM 47.6%, 상태 token을 뺀 변형 43.3%, StateWAM 59.9%임. 결정 step의 절반 동안 모든 카메라가 꺼지는 조건에서는 성공률이 X-WAM 20.3%, StateWAM 44.6%임.
- 상태 token을 같은 개수의 learnable placeholder로 바꾸면 RoboTwin 2.0 Clean 평균이 93.6%에서 88.7%로 내림. token 수가 아니라 관측에서 온 상태 내용이 효과를 냄을 보임. 카메라 차단이 없는 일반 조건에서는 가장 강한 baseline FlowWAM보다 Clean 0.7, Random 1.0퍼센트포인트 높은 데 그침.

**한계**

metric depth 추정(fine-tuned Depth Anything 3)과 보정된 camera extrinsic이 있어야 하고, voxel 격자가 작업 공간 범위에 묶여 있어 이동 조작에는 바로 쓰기 어렵다고 저자가 밝힘. 상태 갱신에 결정당 약 428 ms가 듦. DiT 계산은 X-WAM보다 빨라서 결정당 전체 지연은 X-WAM 1169.1 ms 대비 1305.4 ms임. 카메라 차단 실험은 시뮬레이션에서만 했고, 실로봇은 과제 4개이며 사용한 로봇 기종은 확인 가능한 본문에서 찾지 못함.

**누리랩 연구와의 연결**

- robot memory 연구에서 기하 기반 공간 기억과 episodic snapshot을 나눠 설계한 사례임. 각 부분을 뺐을 때의 ablation이 정리돼 있어 우리 memory 모듈 설계의 비교 기준으로 쓸 수 있음.
- 카메라 차단 zero-shot 평가 방식은 관측 손실 상황의 failure 분석이나 active perception 실험 설계에 그대로 가져다 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 문제 설정과 방법 구조를 그린 개념도임. 왼쪽은 시야 밖 물체와 가림을 voxel 기반 persistent world state로 갱신하는 State Evolution을, 오른쪽은 카메라 끊김과 장기 과제 진행을 최근·핵심 snapshot으로 기억하는 State Retention을 보여 줌.*

---

### 2. PIVOT: Policy Improvement via Trust-Region Optimization from Deployment Experience (74점)

[arXiv](https://arxiv.org/abs/2612.13002) · [PDF](https://arxiv.org/pdf/2612.13002) · [alphaXiv](https://www.alphaxiv.org/abs/2612.13002) · [프로젝트 페이지](https://linshey.com/pivot/)

- **저자**: Shenghan Lin, Qicheng Xu, Zhecheng Yuan, Xiangchen Tian, Chenhao Lu, Zilin Kang, Muhan Wang, Xiuyu Xie 외 1명
- **분야**: VLA · robotics relevance 10/10 · 1차 스크리닝 74점
- **학회**: CoRL 양식 (추정) · 근거: 1단 구성, 초록 아래 'Keywords:' 줄
- **읽은 원문**: PDF 전문

> 실로봇 배치 중 모은 demonstration, 사람 교정, 자율 rollout을 flow matching loss에 부호 있는 advantage를 곱하는 하나의 목적 함수로 학습해 π0.5를 반복 post-training함. 양팔 조작 과제 4개에서 반복마다 성능이 올랐고, zip-tie 끼우기 성공률은 49%에서 86%로 오름.

**무슨 문제인가**

flow matching 기반 VLA를 실제 배치 수준으로 끌어올리려면 배치 중 쌓인 경험으로 다시 학습해야 함. 이 경험에는 따라 할 행동을 담은 demonstration과 사람 교정, 그리고 성공과 실패가 섞인 자율 rollout이 함께 있음. 순수 imitation learning은 실패 rollout에 담긴 부정적 정보를 쓰지 못함. policy gradient나 critic gradient로 생성형 action model을 직접 갱신하는 방법은 비용이 크거나 불안정하다고 저자는 지적함.

**어떻게 푸나**

PIVOT은 배치, 데이터 수집, value 학습, policy 갱신을 반복하는 실로봇 post-training 절차임. 매 반복에서 현재 policy를 배치해 자율 rollout과 HG-DAgger 방식의 사람 교정(사람이 개입해 행동을 고쳐 줌)을 모으고, episode마다 성공 또는 실패만 표시함. value expert는 VLA의 VLM backbone을 공유하는 head로, 512개 bin 위의 분포로 상태 가치를 예측하는 distributional TD learning으로 학습됨. 이 value를 평활한 뒤 chunk 단위 TD 차이로 [-1, 1] 범위의 advantage를 매기고, demonstration은 1로 고정함. TRFO(Trust-Region Flow Matching Optimization)는 flow matching loss에 이 advantage로 정한 가중치를 곱함. advantage가 양수면 그 행동 쪽으로 끌어당기고, 음수면 밀어내되 현재 loss가 고정된 이전 checkpoint loss의 η배(1.1)를 넘으면 밀어내기를 멈춤.

**결과**

- 빨래 개기 처리량은 3회 반복에 시간당 56.2벌에서 70.9벌, zip-tie 끼우기 성공률은 49%에서 86%로 오름. 종이 상자 조립은 60%에서 82%, 향주머니 꿰기는 32%에서 76%로 2회 반복 뒤 오름.
- 같은 데이터로 policy를 뽑는 방식만 바꾼 비교에서 TRFO가 가장 높음. zip-tie 성공률은 TRFO 86%, HG-DAgger 51%, advantage 조건부 생성을 쓰는 RECAP 55%임. 빨래 처리량은 시간당 71벌 대 59벌, 65벌임.
- 음수 advantage 샘플을 버리면 zip-tie 성공률이 60%, 빨래 처리량이 시간당 62벌로 내려감. 이전 checkpoint loss의 1.1배에서 밀어내기를 멈추는 trust region 제한을 없애면 학습 초반 수천 step 안에 발산함.
- 과제 3개를 한 policy로 학습한 모델은 과제별 단일 모델과 비슷함(zip-tie 87% 대 86%, 향주머니 78% 대 76%, 빨래 시간당 67.2벌 대 70.9벌). 실험은 모두 실로봇이며 플랫폼 2종, 평가 회차당 약 40~70 episode임.

**한계**

baseline 비교와 ablation은 빨래와 zip-tie 두 과제에서만 했고, 같은 실험을 여러 번 다시 돌린 결과나 통계 검정은 본문에서 확인 불가함. 반복 실행이 단조 향상되는 이유는 실험으로만 보였고, TRFO가 policy gradient와 닮았다는 설명은 저자 스스로 heuristic 해석이라고 밝힘. 환경은 고정된 책상 작업 공간이며, 본문에서 코드 공개는 확인 불가함.

**누리랩 연구와의 연결**

- 실패 rollout을 버리지 않고 음수 advantage로 밀어내는 학습 신호로 쓰는 방식이라, failure 데이터를 VLA 개선에 쓰는 연구에서 직접 비교 대상이 됨.
- 성공 여부만으로 학습한 value가 실수 시 내려가고 회복 시 오르는 모습을 보임. 이 value를 failure detection이나 recovery 시점 판단에 쓸 수 있는지 시험해 볼 수 있음.

*대표 그림: 측정 결과가 아니라 PIVOT의 구조를 그린 개념도임. rollout, 교정, demonstration이 배치-학습-평가 순환으로 들어가 TRFO로 actor를, distributional TD로 value를 학습하는 흐름과 4개 과제 사진, 다중 과제 확장을 보여 줌.*

---

### 3. Knowing Where It Matters: Branching Off Demonstrations for On-Policy and Corrective Preferences in VLA Post-Training (74점)

[arXiv](https://arxiv.org/abs/2612.13296) · [PDF](https://arxiv.org/pdf/2612.13296) · [alphaXiv](https://www.alphaxiv.org/abs/2612.13296)

- **저자**: Sibo Tian, Chang Liu, Minghui Zheng, Xiao Liang
- **분야**: VLA · robotics relevance 10/10 · 1차 스크리닝 70점
- **읽은 원문**: PDF 전문

> VLA post-training에서 실패한 rollout 전체를 나쁜 예로 쓰지 않고, 같은 상태에서 뽑은 action chunk들을 반복 rollout 성공률로 비교해 action 단위 preference를 자동으로 만듦. 적은 demonstration으로 학습한 π0의 LIBERO 평균 성공률을 78.4%에서 87.8%로 올림.

**무슨 문제인가**

imitation learning으로 학습한 VLA는 작은 action 오차가 쌓여 demonstration이 다루지 않은 상태로 벗어나며 실패함. DAgger류 방법은 사람의 교정이 필요하고, reward 기반 RL은 접촉이 많은 조작에서 dense reward와 value 추정을 얻기 어려움. 기존 preference 기반 post-training은 대부분 trajectory 단위로 라벨을 붙임. 그래서 실패한 rollout 안의 올바른 action도 실패 원인이 된 action과 함께 벌을 받음.

**어떻게 푸나**

ADAPT(Action-level Demonstration-Anchored Preference Tree)는 replay로 성공이 확인된 demonstration을 trunk(줄기)로 삼아 tree를 만듦. 시뮬레이터에서 trunk 위 상태와 trunk를 벗어난 상태를 불러와, policy의 chunk(sibling branch)와 이를 demonstration chunk 쪽으로 보간한 chunk(corrective branch)를 후보로 만듦. 후보마다 첫 h개 action을 실행한 뒤 base policy가 이어서 과제를 수행하게 하고, 반복 rollout의 성공률을 그 후보의 값으로 씀. 먼저 후보마다 몇 번씩 시험 rollout을 돌려 결과가 갈리는 상태만 고르고, 새 rollout으로 다시 평가해 성공률 차이가 큰 쌍만 preference pair로 남김. 모든 후보가 실패하면 motion planner 경로를 policy로 denoise한 bridge를 만들고, 이어서 성공한 것 중 policy sample 대비 loss 비율 ρ가 가장 작은 것을 남김. 학습은 첫 h개 action에만 적용한 flow matching DPO와 그 뒤 bridge에 대한 SFT의 두 단계로 LoRA만 갱신하며, 추론 절차는 원래 policy와 같음.

**결과**

- LIBERO(시뮬레이션 조작 과제 suite 4개, 각 10과제)에서 demonstration 500개로 학습한 π0의 평균 성공률이 78.4%에서 87.8%로, 150개로 학습한 π0.5는 80.9%에서 90.6%로 오름. 10개 seed 평균임.
- 같은 DPO 목적함수를 쓰되 tree 없이 일반 rollout에서 쌍을 만든 Flat DPO는 π0에서 3.1퍼센트포인트, π0.5에서 0.2퍼센트포인트만 오름. 다른 preference·RL 기반 post-training 방법(TPO, FlowPRO, RedFlow, GRPO, RFT)도 최대 3.1퍼센트포인트에 그침.
- 학습에 쓰지 않은 7종 perturbation(카메라, 초기 자세, 조명 등)을 넣은 LIBERO-Plus 10,030개 instance에서 π0 전체 성공률이 36.6%에서 47.4%로, π0.5는 59.1%에서 65.8%로 오름.
- 실제 UR5e 전자폐기물 분해에서 CPU 팬과 RAM의 제거 위치까지 접근하는 과제 2개를 과제당 tree 3~4개로 학습함. 과제당 50회 평가에서 성공률이 base π0.5보다 36, 38퍼센트포인트 오름. 확인 가능한 본문에는 차이만 있고 절대 성공률은 없음.

**한계**

후보마다 rollout을 여러 번 돌리고 임의 상태를 복원해야 하므로 시뮬레이터 의존도가 높고 데이터 수집 비용이 큼. 실로봇 실험은 정밀 접근만 policy가 하고 제거 동작은 고정 skill이 맡는 과제 2개이며, 상태 복원이 쉬운 설정에 한정됨. 코드 공개 여부는 본문에서 확인 불가함.

**누리랩 연구와의 연결**

- 같은 상태에서 비슷한 chunk가 정반대 결과를 낸다는 분석은 VLA의 failure 원인 action을 찾는 failure diagnosis와 counterfactual 평가 연구의 실험 틀로 쓸 수 있음.
- demonstration 쪽으로 되돌리는 corrective branch와 검증된 bridge는 사람 개입 없는 failure recovery 데이터 생성 방법으로, manipulation VLA post-training 비교 대상이 됨.

*대표 그림: 측정 결과가 아니라 ADAPT의 tree 구성 절차를 그린 방법 구조 그림임. probe 결과가 갈리는 상태 선택, trunk 상태와 off-trunk 상태에서의 sibling·corrective branch 비교, 모두 실패한 상태에서 planner 기반 bridge로 줄기에 복귀하는 과정을 네 칸으로 보임.*

---

### 4. MoBridge: Learning Transferable Latent Actions for Cross-Embodiment World Modeling (74점)

[arXiv](https://arxiv.org/abs/2612.13011) · [PDF](https://arxiv.org/pdf/2612.13011) · [alphaXiv](https://www.alphaxiv.org/abs/2612.13011) · [프로젝트 페이지](https://sagileo.github.io/MoBridge) · [코드](https://github.com/sagileo/MoBridge)

- **저자**: Henglei Lv, Bailin Deng, Xiaoqiang Liu, Yan Zhou, Pengfei Wan, Lin Gao
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 78점
- **읽은 원문**: PDF 전문

> 사람 손과 로봇 팔의 egocentric 영상에서 몸 동작과 카메라 움직임을 따로 담는 latent action을 배워, 한 영상의 동작을 다른 장면·다른 몸의 영상으로 옮겨 생성함. 자체 benchmark의 로봇 대상 전이에서 gripper 궤적 오차를 가장 좋은 baseline FlexAM의 2.14 pixel에서 1.52 pixel로 줄임.

**무슨 문제인가**

latent action은 영상에서 뽑은 동작 표현으로, 사람과 로봇이 함께 쓰는 world model 입력이 될 수 있음. 그러나 기존 방법은 대개 영상 재구성 regression으로 encoder를 먼저 배우고 고정함. 이렇게 배운 표현에는 몸 동작과 함께 원본 영상의 외관과 카메라 움직임이 섞여 들어감. 그래서 같은 동작을 다른 장면, 다른 embodiment, 다른 초기 자세에 옮기면 동작의 의미가 유지되지 않음.

**어떻게 푸나**

MoBridge는 원본 영상과 대상의 첫 frame·초기 상태·embodiment를 입력받아 대상 영상, 몸 동작 궤적, 카메라 궤적을 함께 생성함. 고정된 시각 모델(V-JEPA 2.1, DINO-Video, Wan2.2 VAE) 특징에 두 가지 mask를 씌움. 몸 부분만 남긴 특징에서 body-motion latent를, 몸을 지운 특징에서 camera latent를 Q-Former로 뽑음. 이 latent는 video·action·latent 세 expert의 Mixture-of-Transformers에 들어가고, Restricted Information Flow(토큰끼리 볼 수 있는 범위를 제한하는 attention 규칙)로 두 경로를 나눔. 영상, 손·gripper 동작, 카메라 궤적을 모두 flow matching으로 학습하며, 사전학습된 Wan2.1-I2V-14B를 LoRA로 붙여 decoder로 씀. 사람 손은 엄지와 검지·중지 끝으로 가상 gripper를 정의해 로봇과 같은 80차원 TCP(tool-center-point) 동작 공간에 둠. 여기에 다른 episode의 초기 조건으로 retarget한 동작을 감독하는 cross-pair 학습을 더함.

**결과**

- MotionPairBench(저자가 만든 540쌍 benchmark: 다른 장면·몸의 13 frame 클립을 동작이 맞게 짝지음)에서 영상 기반 몸 동작 전이를 잼. 로봇 대상 PSNR이 가장 강한 baseline DisMo의 24.555 dB에서 26.184 dB로 오름. 로봇 대상 gripper 궤적 오차(ADE)는 가장 좋은 baseline FlexAM의 2.14 pixel에서 1.52 pixel로 줄어듦. 사람 대상 TCP 이동 오차는 21.60 mm로 FlexAM의 21.83 mm와 차이가 작고, 부록에서 두 방법의 오차 차이를 paired bootstrap으로 구한 신뢰구간도 0을 포함함.
- 학습에 없던 로봇 RoboTwin ALOHA AgileX(시뮬레이션 90개 사례)로 zero-shot 전이함. PSNR이 가장 강한 baseline OSCAR의 21.147 dB에서 23.428 dB로 오름.
- 같은 1.3B backbone ablation에서 동작·카메라를 regression으로 배우면 자기 재구성 PSNR은 29.071 dB로 가장 높음. 그러나 다른 대상으로 옮기는 전이 PSNR은 같은 1.3B 크기의 전체 MoBridge 구성(26.393 dB)보다 낮은 25.978 dB임. body와 camera latent를 하나로 합치면 전이 PSNR이 약 1 dB 내려감.
- 평가는 모두 생성 영상 품질과 생성 영상에서 다시 뽑은 궤적 오차임. 로봇 policy 학습이나 실로봇 실행 실험은 없음. 코드와 프로젝트 페이지 주소는 본문에 있음.

**한계**

주 benchmark인 MotionPairBench는 저자가 직접 만든 것이고, policy 학습 효과는 저자도 향후 과제로 남김. 사람 손 동작 label은 HaWoR 같은 추정기에 기대며, 클립 길이는 주로 13 frame, 길어도 61 frame임.

**누리랩 연구와의 연결**

- 사람 영상과 로봇 영상을 같은 TCP 동작 공간과 latent action으로 묶는 world model임. 사람 시연을 로봇 시연으로 바꿔 VLA 학습 데이터를 늘리는 연구에서 생성기 후보로 쓸 수 있음.
- 동작을 넣어 영상을 만드는 MoBridge-13-AC가 있어, world model 기반 test-time planning이나 rollout 평가에 붙여 볼 수 있음. 다만 policy와 연결한 실험이 없어 직접 검증이 필요함.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 왼쪽은 두 mask로 body-motion latent와 camera latent를 뽑는 encoder, 가운데는 action·latent·video 세 expert 구조이고, 오른쪽에 attention 제한 규칙과 cross-pair 동작 감독 경로가 있음.*

---

### 5. GraphGit: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling (74점)

[arXiv](https://arxiv.org/abs/2612.13192) · [PDF](https://arxiv.org/pdf/2612.13192) · [alphaXiv](https://www.alphaxiv.org/abs/2612.13192)

- **저자**: Xin Long, Yue Cao, Ziyue Zhang, Guanqiu Guo, Chuan Yan, Haojia Gao, Zhuo Zou, Xueqian Wang 외 1명
- **분야**: Manipulation · robotics relevance 9/10 · 1차 스크리닝 70점
- **학회**: ICRA·IROS·RA-L 계열 양식 (추정) · 근거: IEEE 2단 양식, 6쪽
- **읽은 원문**: PDF 전문

> 장면 변화를 로봇이 만든 변화인지 환경이 만든 변화인지 표시한 scene graph commit으로 쌓고, 다음에 필요한 변화를 같은 형식으로 예측해 VLA subgoal로 넘긴 뒤 이후 관측과 대조해 완료를 확인함. RoboMME 기억 과제 7개 평균 성공률을 memory 없는 π0.5의 23.0%에서 66.5%로 올림.

**무슨 문제인가**

π0.5 같은 VLA는 짧은 관측 구간만 보고 행동하므로, 불투명한 상자에 이미 넣은 블록 수처럼 지금 화면에 없는 정보가 필요한 과제에서 실패함. 흔한 보완책은 상위 모듈이 기록을 읽고 하위 policy에 subgoal을 주는 계층형 구조임. 그러나 자유 언어 subgoal은 비슷한 물체나 바뀐 용기가 있으면 모호해지고, keyframe 기억은 물체 identity와 관계 상태를 명시적으로 담지 않음. 이미지·영상 subgoal은 예측한 픽셀이 이후 관측과 같은 형식이 아니어서, subgoal 달성 여부를 확인하려면 별도 학습 모델이 필요함.

**어떻게 푸나**

GraphGit은 장면을 4D scene graph(물체마다 고유 ID, 3D 위치, 추적 상태를 두고 on·in·near·held_by 관계를 유효 시간 구간과 함께 저장하는 그래프)로 기록함. 상태를 덮어쓰지 않고 변화를 git처럼 append-only commit(typed diff)으로 쌓으며, 각 사실에 로봇이 만든 변화인지 사람을 포함한 환경이 만든 변화인지 표시함. world model은 LLaDA 8B(양방향 masked-diffusion 언어 모델)에 LoRA를 붙인 것으로, 과제와 그래프·최근 commit을 텍스트로 받아 다음에 필요한 diff(부호 붙은 사실 집합)와 남은 결정 횟수를 출력함. 정해진 규칙 사전과 카메라 투영이 이 diff를 물체의 픽셀 위치가 들어간 text subgoal로 바꾸고, π0.5 executor가 16 control step마다 이를 받아 action chunk를 실행함. 이후 graph commit에 예측한 로봇 사실이 나타나면 집합 비교로 DONE 목록에 기록하므로 별도 학습된 verifier가 없음.

**결과**

- RoboMME(generalist policy의 기억 능력을 재는 시뮬레이션 조작 benchmark)의 영상 입력 없는 7개 과제에서 과제당 150회 평균 성공률을 잼. GraphGit 66.5%, memory 없는 π0.5 23.0%, keyframe 기억을 쓰는 MemER 51.3%이고, 같은 executor에 정답 subgoal을 준 기준값은 80.5%임. 이 결과는 simulator 상태에서 읽은 privileged graph update를 씀.
- 같은 backbone·executor·데이터에서 변화 기록 전체를 넣은 prompt는 64.7%, 현재 그래프만 넣은 snapshot prompt는 33.0%임. history prompt를 관측 가능한 정보로만 제한해도 58.2%임.
- 같은 diff 예측이 10회 연속 반복되는데 DONE이 늘지 않는 경우를 stall로 정의함. stall은 closed-loop 실패의 29.2%이고, 각 경우마다 끝내 이루지 못한 전이가 무엇인지 기록에 남음.
- 실제 Piper X 팔에서 과제 3개를 fine-tuned π0.5와 paired trial로 비교함. BinFill(개수를 세야 하는 과제)은 8/20에서 17/20, ButtonUnmask(가려진 물체를 기억해야 하는 과제)는 6/18에서 17/18, UndoMine(사람이 상자를 바꿔 놓은 뒤 로봇이 자기 블록만 되돌리는 과제)은 5/12에서 11/12로 오름.

**한계**

시뮬레이션 주 결과는 privileged graph update에 기댐. 별도 validation split에서 카메라만 쓰는 RGB-D 인식은 정답 mask로 51.7%이고, 학습된 segmenter로 바꾸면 46.9%로 내림(주로 물체 identity 뒤바뀜 때문임). 영상으로 과제를 주는 RoboMME 과제 9개는 평가하지 않았고, 관계 종류와 subgoal 규칙 사전은 손으로 정해져 있음. 실로봇은 과제 3개, 과제당 12~20회이며 코드 공개 여부는 본문에서 확인 불가임.

**누리랩 연구와의 연결**

- 기억을 이미지나 언어가 아니라 작성자 표시가 붙은 scene graph diff로 두고, 예측 subgoal도 같은 형식으로 써서 완료를 집합 비교로 확인함. scene graph 기반 robot memory와 학습 없는 progress check를 한 표현으로 묶은 사례라 비교 대상으로 쓸 수 있음.
- 반복 예측과 DONE 정체로 실패한 전이를 이름으로 짚는 방식은 failure detection·recovery 연구에서 recovery를 시작할 조건으로 가져다 쓸 수 있음.

*대표 그림: Piper X의 BinFill 과제에서 단계별 graph diff가 쌓이고, world model 예측이 grounding·check를 거쳐 π0.5 executor로 가는 방법 구조를 그린 개요도임. 오른쪽 칸에는 RoboMME 7개 과제 평균 성공률(23% 대 66.5%)과 BinFill 20회 결과(8/20 대 17/20)가 요약돼 있음.*

---

### 6. Awomo-0.5 Technical Report (72점)

[arXiv](https://arxiv.org/abs/2612.11741) · [PDF](https://arxiv.org/pdf/2612.11741) · [alphaXiv](https://www.alphaxiv.org/abs/2612.11741) · [코드](https://github.com/Awomo-WestlakeDI/Awomo-0.5)

- **저자**: Awomo-WAM Team
- **분야**: World Model · robotics relevance 10/10 · 1차 스크리닝 72점
- **학회**: ByteDance 자체 양식 · 근거: 글꼴 ByteSans, 학회 양식 아님
- **읽은 원문**: PDF 전문

> 이미지 생성 모델 FLUX.2의 patch 입출력층에 로봇 action을 이미지 patch처럼 넣어, 미래 이미지와 action chunk를 함께 생성하는 world action model을 만듦. 실제 Piper 로봇에서 단일 skill 시연만으로 학습해 처음 보는 skill 조합 6개 중 5개를 성공함(83.3%).

**무슨 문제인가**

world action model(WAM)은 사전학습된 이미지·비디오 생성 모델 위에서 action과 그 시각적 결과를 함께 학습하는 policy임. 생성 모델을 제어에 쓰려면 backbone 안에서 action을 표현하고 예측할 접점이 필요함. 저자들은 이때 생성용 구성 요소를 action 생성에 얼마나 그대로 쓸 수 있는지를 핵심 설계 문제로 둠. 또 로봇마다 action 차원, 좌표 규약, label 유무가 달라 여러 embodiment와 사람 영상을 한 모델에 묶어 학습하기 어려움.

**어떻게 푸나**

Awomo-0.5I는 FLUX.2-klein-base-4B 이미지 transformer에서 시작함. 입력은 언어 지시, 현재 카메라 영상(여러 시점을 한 장으로 이어 붙임), 로봇 state이고 출력은 action chunk 끝 시점의 미래 이미지와 action chunk임. 각 시점의 80차원 action 벡터를 0으로 채워 이미지 latent patch 하나로 취급하므로, 별도 action expert 없이 출력의 앞 80채널을 action velocity로 읽고 미래 이미지와 함께 flow matching으로 denoising함. 80차원 통합 action 공간은 팔 두 개와 base·torso·head 블록으로 구성되고, 로봇에 없는 차원과 label 없는 사람 영상의 action은 loss에서 빠짐. 비교용 변형 Awomo-0.5V는 Wan2.2-TI2V-5B 비디오 모델에 학습된 action encoder·decoder를 붙여 미래 비디오와 action을 함께 생성함. 두 모델 모두 실로봇, 시뮬레이션, UMI(손에 드는 gripper형 수집 장치) 시연, egocentric 영상을 합친 36.8K시간으로 사전학습함.

**결과**

- Real-World Atomic Skill Benchmark(저자가 만든 Piper 로봇 평가: 5개 atomic 과제 유형 시연 3,921개로 학습, 평가 항목 69개)에서 Awomo-0.5I의 전체 성공률은 79.7%임. 항목은 학습 조건 44개, 처음 보는 조건 19개, skill 조합 6개로 나뉨.
- 조합 지시(예: 파란 블록을 접시에 넣고 그 위에 빨간 블록 쌓기)는 학습에 넣지 않음. 조합 항목 6개 중 Awomo-0.5I는 5개를 성공했고, 같은 3,921개 궤적으로 학습한 π0.5와 DreamZero는 0개임.
- 시뮬레이션에서는 LIBERO-Plus(카메라·조명·배경·배치 등 7가지 교란을 준 LIBERO 변형) 범주 평균 95.9%, RoboCasa365(주방 과제 50개 multi-task 평가) 전체 64.4%를 보고함. 같은 benchmark의 baseline 수치는 본문에서 확인 불가함.
- 자체 시뮬레이션 데이터 생성기 SimDataEngine의 Isaac Sim 시연을 함께 학습하면, MuJoCo 기반 LIBERO-Plus에서 한 WAM의 전체 성공률이 77.2%에서 89.4%로 오름. 어떤 모델로 잰 값인지는 본문에서 확인 불가함.

**한계**

시뮬레이션에서 baseline 대비 우위와 action-as-patch 설계의 기여는 본문에서 확인 불가함. 실로봇 평가는 Piper 한 플랫폼의 자체 benchmark뿐이고, 조합 항목은 6개이며 항목당 시행 횟수는 확인 불가함. GitHub와 Hugging Face 주소는 공개됐지만 사전학습 데이터의 상당 부분(in-house 실로봇·시뮬레이션·UMI·egocentric)은 비공개라 사전학습 재현은 어려움.

**누리랩 연구와의 연결**

- 이미지 생성 backbone이 미래 이미지와 action을 같은 token 흐름에서 함께 내므로, 예측 이미지를 failure detection이나 test-time 검증 신호로 쓰는 world model 기반 VLA 연구의 base model 후보가 됨.
- 데이터를 atomic skill 단위로 나누고 조합 지시만 평가에 남기는 benchmark 설계는 skill chaining·long-horizon manipulation 연구의 평가 방식으로 참고할 수 있음.

*대표 그림: (a)와 (b)는 측정 결과가 아니라 방법 구조를 그린 개요도임: 네 가지 데이터 출처, 80차원 통합 action 공간, FLUX.2 기반 Awomo-0.5I와 Wan2.2 기반 Awomo-0.5V의 미래 영상·action 공동 denoising을 보여 줌. (c)는 6개 평가의 성공률을 π0.5 및 benchmark별 최고 WAM·VLA와 겹친 radar chart(예: LIBERO-Plus 95.9%)와 실로봇 블록 두 단계 조합 과제 장면임.*

---

### 7. WorldTruth: Benchmarking Failure Fidelity in Robotic World Models (72점)

[arXiv](https://arxiv.org/abs/2612.11851) · [PDF](https://arxiv.org/pdf/2612.11851) · [alphaXiv](https://www.alphaxiv.org/abs/2612.11851) · [프로젝트 페이지](https://worldtruth-benchmark.github.io/) · [코드](https://github.com/worldtruth-benchmark/WorldTruth)

- **저자**: WorldMind Team
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 74점
- **읽은 원문**: PDF 전문

> 로봇 world model이 실패한 행동을 성공으로 바꿔 그리는지 재는 benchmark WorldTruth를 만듦. 실패 14종 506개 템플릿에서 가장 좋은 action-conditioned 모델도 실패 사건을 66.53%만 재현함.

**무슨 문제인가**

로봇 world model은 policy 평가와 planning에 쓰이므로, 실패한 행동의 결과도 성공한 행동만큼 정확히 그려야 함. 그런데 world model은 주로 성공 demonstration으로 학습하므로 grasp를 놓친 뒤에도 물체가 들려 올라가는 영상을 만들 수 있음. 저자는 이를 success hallucination이라 부르며, 이 경우 policy 성공률이 실제보다 높게 평가됨. 기존 benchmark(WorldArena, MiraBench 등)는 영상 품질이나 행동 교란에 따른 낙관성을 재지만, 실제로 실패한 실행 영상을 정답으로 두고 실패 유형별로 비교하지는 않음.

**어떻게 푸나**

WorldTruth는 실패를 조작 단계와 원인에 따라 4개 군 14종으로 나눔: 접근·위치 실패(overshoot 등), 접촉·grasp 실패, 동작·양팔 협응 실패, 놓기 실패임. 이 분류를 RoboTwin 시뮬레이터(양팔 조작 과제 모음)의 탁상 과제 50개에 적용해, 실패를 일으키는 실행 코드인 템플릿 506개를 만듦. 템플릿은 end-effector 자세, 접촉점, gripper 열림, 타이밍 등을 바꿔 목표 실패를 일으키고, 실패 뒤 남은 과제 단계는 재시도 없이 그대로 이어짐. Codex 기반 구성 agent가 템플릿 코드를 쓰면 별도 review agent가 시뮬레이션 영상과 궤적을 검토하고, 마지막에 사람이 영상을 직접 확인함. 평가는 첫 프레임과 행동 시퀀스(Track A) 또는 실패 서술 텍스트(Track T)로 영상을 생성하게 하고, 영상 품질·시간 안정성·행동 일치·물리 일치·실패 사건 일치의 5개 차원으로 잼. 핵심 지표 FEP(failure-event preservation)는 생성 영상이 정답 영상의 실패를 재현한 비율이며 GPT-5.6-Luna가 판정함.

**결과**

- Track A(성공 RoboTwin demonstration으로만 fine-tuning한 action-conditioned 모델 4종, Ctrl-World는 text 유무 두 설정)에서 FEP 최고값은 Ctrl-World(+ text)의 66.53%임. Cosmos-Predict2.5는 시간 안정성이 가장 높지만 FEP는 42.69%임.
- 같은 Track A 모델을 성공 장면 모음 RoboTwin-Clean50과 비교하면 실패 장면에서 영상 일치도가 내려감. ABot-PhysWorld의 PSNR은 19.86 dB에서 13.04 dB로 내려가지만, 영상 품질 지표인 motion smoothness는 오히려 96.79에서 98.15로 오름.
- 실패 유형별로 차이가 큼. Track A 5개 설정의 평균 FEP는 undershoot(gripper가 물체 앞에서 멈춤)에서 29.6%, pose offset(잡는 자세가 어긋남)에서 67.5%임.
- 영상 품질 지표와 실패 재현은 거의 상관이 없음. Spearman 계수가 가장 큰 쌍인 JEPA 특징 기반 영상 유사도와 FEP 사이도 0.28임. Track T의 LTX-Video는 motion smoothness 99.70으로 가장 높지만 FEP는 12.10%로 가장 낮음.

**한계**

모든 데이터와 평가가 RoboTwin 시뮬레이션 안에서만 이뤄졌고 실로봇 실패 영상은 없음. FEP 등 5개 지표를 GPT-5.6-Luna가 판정하는데, 사람 판정과의 일치도는 본문에서 확인 불가함. 템플릿당 평가 영상이 1개라 양팔 비동기(C2)나 관절 물체 조작 미완료(C3)처럼 템플릿이 3~8개뿐인 실패 유형의 FEP는 표본이 적음.

**누리랩 연구와의 연결**

- world model을 policy 평가기나 failure detection 도구로 쓸 때 실패를 제대로 그리는지 점검하는 기준으로 쓸 수 있음. 14종 분류는 실패 진단 연구의 라벨 체계로도 참고할 만함.
- 템플릿이 실패를 일으키고 뒤 동작을 이어 가는 실행 코드라서, 실패·복구 데이터를 시뮬레이션에서 늘리는 데 바로 쓸 수 있음. 코드와 데이터 저장소 주소가 본문에 있음.

*대표 그림: 14개 실패 유형마다 시뮬레이션 영상의 두 프레임을 보여 주고 실패 지점을 빨간 원으로 표시한 그림임. 오른쪽 아래에는 템플릿 506개, 프레임 117,128장과 4개 군별 프레임 비율(접근·위치 38.5%, 접촉·grasp 35.5% 등)이 정리되어 있음.*

---

### 8. Watching the Demo, or Ignoring It? Demonstration-Faithful In-Context Imitation for World Action Models (72점)

[arXiv](https://arxiv.org/abs/2612.11911) · [PDF](https://arxiv.org/pdf/2612.11911) · [alphaXiv](https://www.alphaxiv.org/abs/2612.11911) · [프로젝트 페이지](https://gulucaptain.github.io/RoboKata/)

- **저자**: Haoyu Zhao, Shanrui Xie, Xingyao Lin, Pin Tang, Xudong Wang, Guibin Zhang, Yeying Jin, Ziyi Ye 외 1명
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 68점
- **읽은 원문**: PDF 전문

> demonstration 영상 하나로 새 과제를 따라 하는 world action model에서, action이 demonstration을 직접 읽고 지금 따라 할 구간을 스스로 찾게 만듦(RoboKata). 저자의 RoboKata-Bench에서 경로까지 맞아야 성공으로 치는 strict 성공률이 가장 강한 baseline Zero-WAM의 51.2%에서 63.2%로 오름.

**무슨 문제인가**

world action model(WAM: 미래 영상과 action을 함께 예측하는 policy)은 demonstration 영상 하나를 context로 받아 fine-tuning 없이 새 과제를 수행함. 그런데 이런 policy는 과제 성공률로만 평가되어, demonstration을 실제로 따라 했는지는 드러나지 않음. 기존 in-context WAM인 Zero-WAM은 demonstration을 영상 예측 branch에만 넣고, action은 방금 상상한 영상에서만 decode함. 그래서 demonstration의 물체는 고르지만 demonstration이 보여 준 경로나 잡는 위치는 자주 놓침.

**어떻게 푸나**

RoboKata는 demonstration 영상, 로봇 관측 이력, 언어 prompt를 받아 다음 영상 chunk와 action chunk를 내는 Zero-WAM(Wan-2.2 영상 모델 기반 causal WAM)에 두 구성 요소를 더함. Demo Cross-Attention은 demonstration을 8개 frame으로 나누고 frozen DINOv2 feature를 2×2 grid로 pooling한 32개 token을 만듦. action branch는 이 token을 gated cross-attention으로 직접 읽고, gate는 0에서 시작해 base model과 같은 상태에서 학습을 시작함. Foresight Indexing은 방금 상상한 영상 chunk의 DINOv2 feature를 keying head로 예측하고, 이를 demonstration 각 frame과 cosine 유사도로 비교해 soft index를 만듦. 이 index는 cross-attention logit에 bias로 더해져 action이 지금 따라 할 demonstration 구간을 보게 하며, 정렬 label 없이 action loss로만 학습됨. 학습 데이터로는 query 장면은 고정하고 demonstration의 물체·경로·잡는 위치·카메라 시점·배경 중 하나만 바꾼 counterfactual pair를 씀.

**결과**

- RoboKata-Bench(저자가 만든 Franka 시뮬레이션 benchmark: demonstration을 5개 축 중 하나만 바꿈, 축마다 과제 5개)를 씀. 경로 waypoint 통과까지 요구하는 strict 성공률 평균이 Zero-WAM 51.2%에서 63.2%로 오름. waypoint를 빼면 과제 성공률은 Zero-WAM 81.6%, RoboKata 80.4%로 비슷해서, 차이는 경로 준수에서 남.
- 같은 benchmark에서 올바르게 잡은 trial 중 waypoint를 통과한 비율이 60.1%에서 77.0%로 오름. counterfactual pair 대신 일치하는 demonstration만 뽑아 학습하면 strict 성공률 평균이 63.2%에서 35.6%로 내림.
- RoboTwin 2.0(양팔 조작 시뮬레이션 benchmark)의 처음 보는 과제 6개에서 생성된 human video를 prompt로 줄 때, zero-shot 평균 성공률이 Zero-WAM 45.0%에서 54.3%로 오름. baseline 수치는 Zero-WAM 논문의 보고값을 가져옴.
- 실제 YAM 로봇 팔에서 과제 3개를 25회씩 평가함. 경로 모양이 과제를 정하는 체크 표시 그리기는 16.0%에서 32.0%로 오르고, Push-T(24.0% 대 28.0%)와 pick-and-place(72.0% 대 68.0%)는 비슷함.

**한계**

핵심 근거인 RoboKata-Bench는 저자가 만든 시뮬레이션 benchmark이고, counterfactual pair도 이 benchmark 학습에만 씀. 시점 축 개선은 2.0퍼센트포인트뿐이고, IG-10K(사람 영상 imitation benchmark)에서는 7.5%로 text 조건 baseline의 12.0%보다 낮음. seed 간 분산은 보고하지 않았고, 프로젝트 페이지는 있으나 코드 공개 여부는 본문에서 확인 불가함.

**누리랩 연구와의 연결**

- world model이 상상한 미래를 action 생성뿐 아니라 demonstration 검색 key로 쓰는 구조임. world model 기반 VLA에서 demonstration이나 memory를 단계별로 참조하는 방법의 비교 대상으로 쓸 수 있음.
- 성공률은 같아도 demonstration을 따르지 않는 경우를 단계별 지표(선택·잡기·waypoint·배치)로 가른 평가 방식은, manipulation policy의 failure diagnosis 지표를 설계할 때 참고가 됨.

*대표 그림: 측정 결과가 아니라 RoboKata의 방법 구조를 그린 그림임. action block에 들어간 gated Demo Cross-Attention이 DINOv2 demonstration token을 읽는 경로가 보임. Foresight Indexing이 상상한 frame과 demonstration 8개 frame의 유사도로 attention을 특정 frame(그림에서는 5번)에 치우치게 하는 과정을 보여 줌.*

---

### 9. RAEM: Retrieval-Aware Episodic Memory with Hindsight Credit Assignment for Long-Horizon Robotic Manipulation (70점)

[arXiv](https://arxiv.org/abs/2612.12668) · [PDF](https://arxiv.org/pdf/2612.12668) · [alphaXiv](https://www.alphaxiv.org/abs/2612.12668)

- **저자**: Deshu Chen, Yuchen Liu, Xigui Li, Chao Qu, Yuan Qi
- **분야**: Embodied AI · robotics relevance 9/10 · 1차 스크리닝 72점
- **학회**: AAAI 채택 · 근거: comments에 "Accepted at AAAI-27. Extended version with technical appendices. 16 pages, 3 figures, 11 tables"
- **읽은 원문**: PDF 전문

> 계층형 VLA의 상위 VLM이 어떤 keyframe을 기억에 쓰고 지울지를 RL로 학습하고, 나중에 성공한 구간에서 꺼내 쓰인 frame의 쓰기 결정에 reward를 소급해 줌. RoboMemArena 과제 성공률이 기존 최고 baseline PrediMem의 38.5%에서 50.0%로 오름.

**무슨 문제인가**

물을 몇 번 부었는지, 물체가 어디 있었는지처럼 지금 관측에 보이지 않는 정보가 필요한 조작 과제가 있음. 대부분의 VLA는 현재 frame이나 짧은 최근 구간만 보므로 이런 정보를 쓰지 못함. 상위 VLM이 과거 keyframe을 모아 두는 기존 계층형 방법(MemER, PrediMem)은 시간상 가까운 frame끼리 묶은 단순 buffer를 씀. 무엇을 저장할지도 subtask 경계 같은 고정 규칙으로 정하므로, 나중에 쓸모 있을 frame인지를 따지지 못하고 지울 기준도 없음.

**어떻게 푸나**

RAEM(Retrieval-Aware Episodic Memory)은 상위 VLM(Qwen3-VL)이 언어 subtask를 내고 고정된 하위 VLA(π0.5 또는 OpenVLA)가 실행하는 계층 구조 위에 기억 장치를 얹음. 상위 VLM은 최근 관측과 꺼낸 keyframe을 입력받아 다음 subtask, keyframe 쓰기 여부와 짧은 label, 지울 frame 목록을 함께 출력함. 저장된 frame은 label의 text embedding이 비슷한 것끼리 묶이고, 같은 묶음 안에서 시간 간격과 이미지 유사도로 중복이 걸러지며, 50장을 넘으면 자동으로 지워짐. 꺼낼 때는 과제 지시문과 직전 subtask로 관련 묶음을 고른 뒤, text 유사도와 현재 관측과의 이미지 유사도를 섞은 점수로 상위 10장만 VLM 입력에 넣음. 학습은 SFT로 출력 형식을 맞춘 뒤 subtask 구간 단위 PPO로 함. reward는 구간 성공 여부, 저장 frame 수에 비례하는 비용, recall credit으로 이루어짐: recall credit은 성공 구간에서 꺼낸 frame들의 원래 쓰기 결정에 똑같이 나눠 돌려주므로 총량이 늘지 않음.

**결과**

- RoboMemArena(기억이 필요한 시뮬레이션 조작 과제 26개, 옮기기·가림·세기·순서 4개 범주)에서 전체 과제 성공률(TSR)이 50.0%이고 중간 검증 통과율(CSR)이 63.1%임. 가장 강한 baseline PrediMem은 38.5%와 55.2%, 기억 없는 같은 계층 구조는 23.5%와 43.6%임. seed 4개, seed당 과제별 10회 평가임.
- recall credit만 끄고 같은 저장 비용으로 학습하면 TSR이 37.0%로 내려감. 구간 성공 reward만 쓴 PPO는 42.7%이고, 저장 비용과 recall credit을 더하면 50.0%가 됨.
- RoboMME(시간·공간·물체·동작 기억을 요구하는 시뮬레이션 과제 16개)에서 하위 VLA에 bounding box까지 주는 GroundedSG 설정 평균 성공률이 60.00%임. 같은 기억-문맥 방식 baseline 중 MemER은 42.38%, TokenDrop+Context는 34.50%임.
- 다른 과제 분포와 하위 VLA(OpenVLA)를 쓰는 RoboCerebra(장기 계획 조작 benchmark)에서 평균 성공률이 25.43%로, 발표된 계층형 baseline 16.55%보다 높음. 모든 실험은 시뮬레이션이며 실로봇 실험은 없고 코드 공개 주소도 본문에서 확인 불가함.

**한계**

실로봇 실험이 없고, 하위 VLA를 고정한 채 언어 subtask로만 기억을 전달함. 그래서 RoboMME 동작 따라 하기(Imitation) 범주에서는 기억을 하위 VLA의 feature modulation으로 넣는 baseline FrameSamp+Modul의 51.39%보다 낮은 39.00%에 그침. 소급 credit의 성질(총량 제한, 안 쓰인 frame 배제 등)은 retrieval이 결정적이고 저장 한도가 걸리지 않는 정적 가정에서만 증명됐고 PPO 수렴은 다루지 않음. label 20%를 흐트러뜨리면 SFT 모델 TSR이 8.83퍼센트포인트 내려가 label 품질에 기댐.

**누리랩 연구와의 연결**

- robot memory 연구에서 무엇을 저장할지를 고정 규칙이 아니라 나중의 과제 성공으로 학습하는 구체적 reward 설계를 줌. keyframe 대신 scene graph 노드나 object-centric 표현을 기억 단위로 바꿔 같은 recall credit을 적용해 볼 수 있음.
- 고정된 VLA 위에서 상위 VLM만 RL로 고치는 구성은 실패 감지 후 계획을 다시 세우는 failure recovery 계층과 같은 위치에 있음. 실패 구간에 꺼낸 기억을 진단에 쓰는 방향과 이어짐.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 왼쪽은 팝콘을 크림치즈와 같은 곳에 놓는 순간의 예시로, RAEM의 2단계 retrieval은 크림치즈 위치가 담긴 6번 keyframe을 찾아 성공함. 시간상 가까운 frame끼리 묶고 가운데 frame만 고르는 기존 방식은 이 frame을 빠뜨려 실패함. 오른쪽은 상위 VLM, 하위 VLA, 환경 사이의 입출력 흐름임.*

---

### 10. ActRefiner: Spatially Grounded Action Conditioning for Precise Action Following in World Models (70점)

[arXiv](https://arxiv.org/abs/2612.13170) · [PDF](https://arxiv.org/pdf/2612.13170) · [alphaXiv](https://www.alphaxiv.org/abs/2612.13170) · [프로젝트 페이지](https://actrefiner.github.io/)

- **저자**: Changhao Ju, Donghai Hong, Yangbo Bian, Yaodong Yang, Juntao Dai, Jiaming Ji, Boyuan Chen
- **분야**: World Model · robotics relevance 8/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> action-conditioned world model의 action 조건 신호를 로봇 팔과 상호작용 영역에 공간적으로 몰아주는 plug-and-play module ActRefiner를 제안함. world model을 VLA 평가기로 쓸 때 실패 rollout을 성공으로 잘못 예측하는 비율이 4개 조합 평균으로 상대 28.7% 줄어듦.

**무슨 문제인가**

로봇 action은 주로 manipulator와 잡는 물체 주변에만 국소적인 시각 변화를 만듦. 그런데 기존 world model은 action을 전역 조건으로 넣음: AdaLN(action으로 정규화 층의 scale·shift를 바꿈)은 모든 visual token에 같은 변화를 주고, attention 방식은 공간 분포를 따로 다루지 않음. 그 결과 영상은 그럴듯해도 주어진 action을 따르지 않고, 실패할 action에도 성공 장면을 그리는 optimistic bias가 생김. world model을 데이터 생성, planning, policy 평가에 쓰려면 이 action following 정확도가 필요하지만, 기존 평가는 화질 지표나 VLM judge에 기대어 미세한 action 차이에 대한 반응을 재지 못함.

**어떻게 푸나**

ActRefiner는 backbone을 고정한 채 기존 action 조건 신호의 공간 가중치만 바꾸는 최대 200M parameter Transformer임. 입력은 denoising 중의 noisy latent와 noise 수준이고, 출력은 token별 arm-support map(로봇 팔이 차지하는 정도를 0~1로 나타낸 지도)임. 학습 target은 SAM 3로 뽑은 robot arm mask를 token 단위로 평균한 값이고, noise가 클수록 target을 고정 prior 쪽으로 섞어 줌. 학습 데이터는 AgiBot World, BridgeData, DROID, GR1 로봇 영상과 배경 전용 Kinetics-700, Something-Something V2에서 각 1,000개씩 뽑은 6,000개 clip임. 추론 때는 support map으로 가중치 W = 1 + (b-1)P를 만들고, AdaLN의 action branch에 곱하거나 action classifier-free guidance(CFG) 방향에 token별로 곱함. b = 1이면 원래 모델과 같아지고, b는 backbone마다 held-out validation set으로 고름. 함께 제안한 ActBench는 WidowX·AgiBot·GR1에서 만든 10,164개 action 쌍으로 world model과 simulator를 돌리고, CoTracker 점 궤적의 방향 cosine 점수와 크기 상대 오차를 비교하는 benchmark임.

**결과**

- ActBench에서 9개 baseline world model은 섭동에 대한 반응이 약했음. DreamDojo 14B는 궤적 끝점의 방향 일치도(EF-D)는 0.920이지만, 섭동 방향 점수(PS-D: action을 한 축으로 조금 바꿨을 때 궤적 변화 방향의 일치도)는 0.247임.
- 같은 ActRefiner 하나를 9개 world model에 붙였을 때 저자가 집계한 action-following 점수가 평균 상대 21.0% 오름. 다만 backbone별 개선 폭 편차가 큼: OSCAR는 PS-D가 82.0% 오르지만 Cosmos 3·DreamDojo 14B는 여러 지표에서 변화가 0임.
- AdaLN 주입 ablation에서 섭동 크기 오차(PS-RE)가 모든 token에 같은 가중치를 주면 0.554, 실제 arm mask를 쓰면 0.303, ActRefiner는 0.174임. support map을 공간적으로 밀거나(Shift) 무작위 token에 걸면 6개 지표 모두에서 ActRefiner보다 낮음.
- SimplerEnv(WidowX 시뮬레이션 조작 환경) 4개 과제에서 OpenVLA·SpatialVLA rollout 400개씩을 Cosmos 2.5·Cosmos 3-Nano로 다시 생성하고 Gemini-3-Pro judge로 성공을 판정함. 4개 조합 평균 F1이 상대 9.8% 오르고, 실패를 성공으로 잘못 예측하는 비율은 상대 28.7% 내림. OpenVLA와 Cosmos 3-Nano 조합의 false-positive rate는 7.7%에서 2.1%로 내림.

**한계**

평가는 simulator 기준 ActBench, SimplerEnv, 실제 실행 영상 32개 episode의 open-loop 예측(WorldOracle)뿐이고, closed-loop 실로봇 planning이나 policy 학습은 하지 않음. 개선 수치 대부분이 상대 변화율이고 backbone과 VLA 조합마다 b를 비롯한 parameter를 따로 골라 일반성 주장이 그만큼 약해짐. support가 robot arm 중심이라 물체·접촉 영역으로의 확장은 저자도 후속 과제로 남김.

**누리랩 연구와의 연결**

- world model을 VLA policy 평가기로 쓸 때의 optimistic bias를 줄이는 방법임. world model 기반 failure detection이나 test-time planning에서 실패 결과를 제대로 상상하는지 점검할 때 비교 대상이 됨.
- ActBench의 섭동 민감도 지표는 counterfactual action에 대한 world model 반응을 정량화하는 도구로, 우리 world model 연구의 평가 프로토콜에 가져다 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 방법 구조와 정성 예시를 모은 개요 그림임. 위쪽은 world model 안에 ActRefiner를 넣는 구조이고, 가운데는 ActRefiner를 거친 token별 가중치(그림 표기 Attention Weight Map)가 로봇 팔 주변에 몰리는 모습임. 아래쪽은 GT·baseline·ActRefiner 궤적 비교와, simulator 실패를 baseline이 성공으로 그린 예시를 보임.*

---

### 11. Seen2Map: Generative 3D Scene Priors for Active Mapping (68점)

[arXiv](https://arxiv.org/abs/2612.12324) · [PDF](https://arxiv.org/pdf/2612.12324) · [alphaXiv](https://www.alphaxiv.org/abs/2612.12324) · [프로젝트 페이지](https://seen2map.github.io)

- **저자**: Jiahui Zhang, Feng Qiao, M. Usman Rafique, Yu Zhang
- **분야**: Active Perception · robotics relevance 8/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> 지금까지의 depth를 합친 부분 3D 지도(TSDF)에서 후보 시점마다 보일 첫 표면을 rectified-flow 모델로 여러 개 생성하고, 연속 두 시점이 새로 덮는 표면의 합집합으로 다음 시점을 고름. 실외 Macarons++에서 처음 20 step의 coverage AUC가 가장 강한 baseline MACARONS의 0.331에서 0.432로 오름.

**무슨 문제인가**

Active 3D mapping은 정해진 이동 횟수 안에서 새 표면을 가장 많이 보는 시점을 차례로 골라 미지의 장면을 복원하는 문제임. 다음 시점을 고르려면 아직 안 본 영역의 형상을 예측해야 하고, 관측이 적은 초반의 선택이 주요 구조를 얼마나 빨리 찾는지를 좌우함. SCONE, MACARONS, MAGICIAN 같은 기존 방법은 occupancy를 결정론적으로 회귀해 여러 구조를 평균 낸 흐린 예측을 내고, MAGICIAN은 후보 시점 수백 개를 beam search로 평가해 이를 보완함. 3D 생성 모델로 장면 전체를 완성하면 후보 카메라에 안 보이는 부분까지 만들어 계산이 낭비되고, 이미 측정된 free space와 표면을 지킨다는 보장도 없음.

**어떻게 푸나**

Seen2Map은 지금까지의 depth를 합친 부분 TSDF(truncated signed distance field) 지도를 3D VAE encoder로 공유 latent volume으로 바꾸고, 이 latent를 10 step마다 갱신함. 후보 시점마다 카메라 ray를 따라 latent를 읽어 모은 feature map과, 같은 ray에서 TSDF로 얻은 visibility cue(알려진 표면 depth, 확인된 free space와 미관측 구간)를 condition으로 만듦. 2D U-Net 기반 rectified-flow 모델은 이 condition을 받아 ray마다 미관측 구간 안에 새 표면이 있는지와 그 위치를 생성하고, 관측된 구간은 지도 값을 그대로 씀. 노이즈 4개에서 Euler 10 step으로 첫 표면 depth map 4개를 얻음. 각 depth map을 3D로 되돌려 아직 안 본 표면 cell만 남기고, 연속 두 시점이 덮는 cell의 가중 합집합을 sample별로 계산한 뒤 평균해 점수로 씀. 점수가 가장 높은 시점 쌍의 첫 시점만 실행하고, 실제 depth로 지도를 갱신한 뒤 다시 계획함.

**결과**

- Macarons++(실외 랜드마크 주변을 돌며 표면을 덮는 benchmark)의 학습에 안 쓴 6개 장면, 100 step 조건임. AUC@20(처음 20 step coverage 곡선의 정규화 면적)이 MAGICIAN 0.300, MACARONS 0.331에서 0.432로 오름. 최종 coverage는 MAGICIAN 0.901 대 0.930으로 차이가 작음.
- MP3D(Matterport3D 실내 건물) 검증 층 12개, 150 step 조건에서 최종 coverage가 가장 강한 baseline인 SCONE의 0.410에서 0.568로 오름. 같은 조건의 AUC@20은 SCONE 0.131, Seen2Map 0.137로 차이가 작음.
- Macarons++에서 MAGICIAN과 같은 GPU로 비교하면 step당 평가하는 후보 시점이 599개에서 38개로 줄고, step당 planning 시간이 5.64초에서 3.37초로 줄어듦. 80% coverage에 닿는 시간은 283초에서 119초로 줄어듦.
- Macarons++ ablation에서 결정론적 U-Net 예측으로 바꾸면 최종 coverage가 0.930에서 0.915로 내려감. sample 4개는 그대로 두고 한 시점만 보는 greedy planning으로 바꾸면 AUC@20이 0.432에서 0.401로 내려감.

**한계**

모든 실험이 시뮬레이션이며, 카메라 pose를 알고 정적 장면에서 이산 후보 시점 중에 고른다고 가정함. 실로봇이나 센서 noise 실험은 없고, 본문에 코드 저장소 주소는 없음. 시작 위치가 불리하면 먼 쪽 면을 놓침(Colosseum 최종 coverage 0.623 대 MAGICIAN 0.876). lookahead를 5 step까지 늘려도 나아지지 않음.

**누리랩 연구와의 연결**

- active perception/NBV에서 결정론적 occupancy 대신 생성 모델의 여러 sample로 시점의 기대 coverage를 계산한 사례임. 측정된 구간은 고정하고 미관측 구간만 생성하는 구조는 조작 장면에서 가려진 물체 형상을 예측해 다음 시점을 고르는 연구에 옮겨 볼 수 있음.
- sample마다 합집합 점수를 따로 계산한 뒤 평균하는 방식은 world model rollout 여러 개로 행동을 평가하는 test-time planning에서 비교 기준으로 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. (a) 부분 TSDF 지도를 3D VAE로 encode하고 후보 시점 ray를 따라 3D prior와 visibility cue를 뽑는 단계, (b) rectified-flow U-Net이 Gaussian noise K개에서 표면 예측 K개를 만드는 단계를 보여 줌. (c)는 두 step joint coverage로 시점을 골라 실행하고 실제 depth로 지도를 갱신하는 순환을 그림.*

---

### 12. FGA-WAM: Flexible Grounded Acceleration Across Autoregressive and Non-Autoregressive World Action Models through Joint Video-Action Signals (62점)

[arXiv](https://arxiv.org/abs/2612.12151) · [PDF](https://arxiv.org/pdf/2612.12151) · [alphaXiv](https://www.alphaxiv.org/abs/2612.12151)

- **저자**: Jinhee Kim, Seokho Han, Dongwei Wang, Yuxi Zheng, Zijia Tang, Yudong Liu, Zishan Shao, Yuzhe Fu 외 4명
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 68점
- **읽은 원문**: PDF 전문

> world action model의 action expert에서 직전 호출과 출력이 거의 같을 것으로 보이는 block을 골라 건너뜀. 4개 WAM에서 action expert block 계산의 51.6~60.2%를 건너뛰면서 LIBERO 평균 성공률 하락을 1.6퍼센트포인트 이내로 유지함.

**무슨 문제인가**

world action model(WAM)은 미래 영상 예측과 action 생성을 함께 하는 policy이며, 추론 비용이 높아 고주기 closed-loop 제어에 쓰기 어려움. 별도 action expert를 둔 WAM에서는 기존 가속 연구가 시각 단계만 줄여 와서, 반복 denoising을 하는 action 단계가 호출당 지연의 54~77%를 차지함. action expert는 denoising step마다 action token 수십 개만 처리하므로 지연이 kernel launch 수로 정해짐. 그래서 token pruning 같은 token 축 압축은 효과가 거의 없음. step distillation은 재학습 비용이 크고 step 수가 고정되며, 기존 cache 방식 C3ache는 재사용 구간과 갱신 주기를 미리 정해 두어 장면 변화에 맞추지 못함.

**어떻게 푸나**

FGA(Flexible Grounded Acceleration)는 추론 호출마다 (denoising step, action block) 칸 하나하나에 대해 block을 실제로 돌릴지 건너뛸지 정함. 판단 신호인 fingerprint는 block 입력에, action token이 시각 맥락 token 32개를 읽는 가벼운 attention의 출력을 더해 만듦. 그래서 action 입력 변화와 시각 맥락 변화를 함께 반영함. gate는 현재 fingerprint와 그 칸의 직전 계산 fingerprint 사이 cosine 유사도가 임계값을 넘으면 건너뜀. 건너뛴 칸의 출력은 최근 두 번 계산한 block residual을 잇는 직선으로 외삽(secant 외삽)해 채우고, controller가 호출마다 임계값을 옮겨 실제 skip 비율을 목표치에 맞춤. 건너뛰기에 견디도록 gate를 넣은 채 self-attention 층만 1,000 step fine-tuning하며, dense 원래 모델을 teacher로 distillation하고 chunk별 skip 비율의 분산에 penalty를 줌.

**결과**

- LIBERO(시뮬레이션 조작 과제 4개 suite, suite당 10과제)에서 seed 3개 평균 성공률을 잼. 영상을 autoregressive로 예측하는 LingBot-VA에서 FGA는 dense 97.20% 대비 95.65%이고 skip 비율은 51.55%임. 같은 모델에서 C3ache 두 설정은 87.55%, 87.87%임.
- Fast-WAM, PFD, RIFT 같은 non-autoregressive WAM 3개에서는 C3ache도 dense와 0.4퍼센트포인트 이내라 FGA와 성공률이 비슷함. FGA의 이점은 autoregressive 모델 쪽에서 주로 나타남.
- LingBot-VA, LIBERO-Object 30 episode에서 episode당 추론 시간 중앙값이 dense 64.9초에서 58.6초로 내림. 건너뛰기로 action 품질이 낮아지면 과제를 끝내는 데 chunk가 더 필요함. episode당 chunk 수 증가는 평균 0.17개로 C3ache의 1.77개보다 적음. Fast-WAM의 chunk 단위 속도 향상은 1.45배로 보고됨.
- 구성요소 ablation(seed 1개)에서 fingerprint의 시각 맥락 항과 secant 외삽을 둘 다 빼면 Fast-WAM 평균 성공률이 96.35%에서 61.85%로 내림. 실로봇은 WAM이 아닌 π0.5를 AgileX Piper에서 돌린 펜 넣기 과제 1개뿐이며, 10회 모두 성공하고 skip 비율은 25.1%임.

**한계**

주 실험은 LIBERO, LIBERO-Plus, LIBERO-Pro, RoboTwin 2.0 시뮬레이션이고, 실로봇은 WAM이 아닌 π0.5로 과제 1개, 10회만 보임. gate 결정을 host에서 하느라 FLOPs 절감(1.66~1.90배)보다 action 단계의 실제 지연 절감(1.35~1.43배)이 작고, 모델마다 fine-tuning이 필요함. 본문에 코드 공개 주소는 없음.

**누리랩 연구와의 연결**

- world model 기반 policy를 실로봇에서 고주기로 돌릴 때 action expert 쪽 지연을 재학습 부담 적게 줄이는 선택지임. visual 단계 가속이나 step 축소와 함께 쓸 수 있다고 보고됨.
- 직전 호출 대비 시각 맥락 변화량으로 계산량을 정하는 구조는, 장면 변화 감지를 failure detection이나 재계획 시점 결정 신호로 쓰는 연구와 이어 볼 수 있음.

*대표 그림: LIBERO-Long episode 하나에서 Fast-WAM과 LingBot-VA의 (denoising step, action block) 칸별로 FGA가 건너뛴 빈도를 색으로 나타낸 그림임. 얕은 block은 대부분 건너뛰고 깊은 block은 계산하며, 아래 그래프는 step별 건너뛴 block 수 중앙값이 두 모델에서 다르게 변하는 것을 보여 줌.*

---

### 13. What Memory Do World Models Need? (58점)

[arXiv](https://arxiv.org/abs/2612.13504) · [PDF](https://arxiv.org/pdf/2612.13504) · [alphaXiv](https://www.alphaxiv.org/abs/2612.13504)

- **저자**: Mingxuan Cui, Shihua Zhang, Haiquan Lu, Xinchao Wang
- **분야**: World Model · robotics relevance 7/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> autoregressive video world model의 KV cache에서 attention head마다 원본 KV 일부, 학습된 요약, 또는 둘 다를 골라 읽게 해 과거 기억에 드는 메모리를 줄임. 14B LingBot-World v2를 고정한 채 WBench 내비게이션 158개 case의 Overall을 full-history KV와 비슷하게 유지함(78.30 대 78.13). 381 frame 생성 한 번에서는 peak GPU 메모리를 42.6% 줄임.

**무슨 문제인가**

interactive video world model은 카메라가 이전 장소로 돌아왔을 때 물체와 공간 배치를 다시 그려야 하므로 과거 관측을 기억해야 함. 과거 KV를 모두 보관하면 생성이 길어질수록 저장량과 attention 계산이 계속 늘어남. 과거를 작은 상태로 압축하는 학습 기반 방법은 세부 정보와 공간 일관성을 잃을 수 있음. 학습 없이 KV 일부만 고르는 방법은 지금 쓸모없어 보여 버린 정보가 나중 재방문 때 필요할 수 있음. 두 방식을 모든 head에 함께 넣으면 비용이 늘고 같은 history를 담은 두 표현이 attention을 나눠 갖게 됨.

**어떻게 푸나**

AptMem(Adaptive Memory)은 backbone 가중치를 고정하고 각 attention head가 읽는 과거 표현만 바꿈. Exemplar Selector는 비슷한 KV 항목을 묶어 묶음마다 원본 KV 하나를 남기며, 학습 parameter가 없음. Summary Codec은 recent window를 벗어난 KV를 cross-attention으로 256개 slot에 누적해 요약 KV를 만들고, full-history 출력과의 오차를 head 단위와 모델 최종 예측 단위로 줄이도록 학습됨. 각 head는 exemplar만(E), 요약만(S), 둘 다(ES) 중 하나를 읽고, 최근 3개 latent frame과 현재 chunk는 압축 없이 함께 읽음. Response-based Head Allocation은 장면 2개의 episode 3개에서 뽑은 calibration용 관측 15개로 모드별 head 출력 오차와 KV 저장량을 재서 head 배치 후보를 만듦. 이어서 전체 모델 예측 오차와 영상 품질로 최종 배치(1,600개 head 중 E 782개, S 800개, ES 18개)를 고르고 생성 중에는 고정함.

**결과**

- WBench Navigation158(카메라 이동 명령을 따라 장면을 생성하는 내비게이션 case 158개, Qwen3.8-27B judge 포함 5개 차원 평균)에서 Overall이 78.30으로 full-history KV의 78.13과 비슷함. 메모리를 줄이는 기존 baseline 중 가장 높은 Deep Sink는 77.28, 최근 KV만 남기는 FIFO는 73.68임. 주 비교는 seed 하나이고, 추가 seed 3개 평균은 AptMem 77.80, full-history KV 77.77임.
- 같은 E/S/ES 개수를 유지하고 배치만 바꾼 random 2개와 uniform 배치는 Overall 77.84, 77.18, 77.59로 calibration 배치(78.30)보다 낮음. 모든 head에 같은 모드를 준 All E, All S, All ES는 77.38, 77.22, 77.34임.
- B200 1장에서 381 frame 생성 시 latency는 210.81초에서 149.48초로, peak GPU 메모리는 155.60GiB에서 89.32GiB로 내려감. 남는 KV는 full history의 24.76%임. FIFO(136.22초, 76.16GiB)와 WorldKV(118.10초)는 이 방법보다 빠름.

**한계**

평가는 생성 영상 품질 지표뿐이고, 로봇 과제나 행동 결정에 쓴 실험은 없음. full history 대비 Overall 차이는 0.2점 미만이라 품질 유지 이상을 보였다고 보기 어렵고, 효율 측정은 case 하나에서만 함. head 배치는 backbone 하나에 맞춰 calibration한 결과이며, 코드 공개 여부는 본문에서 확인 불가임.

**누리랩 연구와의 연결**

- world model을 robot memory로 쓸 때 head마다 원본 관측과 압축 요약을 나눠 주는 설계는, 긴 조작 과제에서 재방문 장면을 일관되게 예측해야 하는 world model 기반 planning에 참고할 수 있음.
- 다만 실험이 카메라 내비게이션 영상 생성에 한정되어 action-conditioned 조작 world model로 옮겨지는지는 직접 검증해야 함.

*대표 그림: 측정 결과가 아니라 문제 설정과 방법 구조를 그린 개념도임. 늘어나는 KV cache, 학습 압축과 학습 없는 선택의 약점, 그리고 DiT layer 안의 head마다 E, S, ES cache 중 하나를 읽는 구조를 보여 줌.*

---

### 14. MOCNav: Direction-Aware Evidence Competition over Multi-view Object-Centric Memory for Object-Goal Navigation (57점)

[arXiv](https://arxiv.org/abs/2612.12386) · [PDF](https://arxiv.org/pdf/2612.12386) · [alphaXiv](https://www.alphaxiv.org/abs/2612.12386)

- **저자**: Jianfei Yang, Ke Li, Di Wang, Guo Yu, Nan Luo, Kaibing Zhang, Quan Wang
- **분야**: Navigation · robotics relevance 9/10 · 1차 스크리닝 68점
- **읽은 원문**: PDF 전문

> 물체를 바라본 방향별로 탐지 근거를 따로 모아 두고, 방향끼리 목표 물체와 헷갈리는 물체의 근거를 겨루게 해서 비슷한 물체 앞에서 잘못 멈추는 오류를 줄임. HM3Dv2에서 학습 없는 ObjectNav 성공률을 기준 시스템 ApexNav의 74.8%에서 83.5%로 올림.

**무슨 문제인가**

ObjectNav(처음 보는 실내에서 지정된 종류의 물체를 찾아 그 근처에서 멈추는 과제)에서 기존 방법은 여러 frame의 탐지 점수를 쌓아 물체별 confidence를 만듦. 그런데 거울을 TV로 잘못 보는 식의 오탐지가 비슷한 시점에서 반복되면, 점수를 쌓을수록 틀린 후보의 confidence가 올라가 일찍 멈추게 됨. 저자들은 거울 4개에서 얻은 탐지 205개를 분석해, 탐지가 소수의 비슷한 방향에 몰리고 카테고리 confidence가 보는 방향에 따라 크게 바뀜을 보임. 저자들은 이 현상을 directional evidence imbalance(방향별 근거 불균형)라고 부름. 관측 수에 비례해 근거를 합치는 기존 object memory에서는 다른 방향의 드문 반대 근거가 결과를 바꾸지 못함.

**어떻게 푸나**

MOCNav는 ApexNav의 지도 작성, frontier 선택, planner를 그대로 쓰고 후보 물체 검증 부분만 바꾼 학습 없는 방법임. 매 frame마다 SAM 3.1에 목표 카테고리와 LLM이 고른 헷갈리는 카테고리 최대 4개를 함께 넣어 mask와 점수를 받고, depth와 pose로 3D에 올려 물체 단위로 묶음. Object-Centric Multi-view Memory는 물체 중심에서 카메라까지의 수평 방위각으로 관측을 30도 sector 12개에 나누고, 평균 방위가 30도 안쪽인 이웃 sector를 하나의 group으로 합침. 각 group에서는 0.1m voxel의 합집합으로 본 표면 넓이를 세고, 같은 표면을 오래 봐도 커지지 않도록 포화 함수로 상한을 둔 가중치로 바꿔 confidence와 곱함. MCV(Multi-view Consensus Verification)는 벽에 막혀 볼 수 없는 sector를 빼고 group별 근거를 평균해 목표 지지도와 가장 강한 비목표 지지도를 구함. 비목표 쪽이 정해진 차이 이상 앞서면 해당 후보를 거부하고 다음 후보나 탐색으로 넘어가며, 거부는 매 step 다시 평가되어 근거가 바뀌면 풀림.

**결과**

- HM3Dv2(Habitat 실내 장면 1,000 episode의 ObjectNav 평가)에서 성공률 83.5%, SPL(경로 길이를 반영한 성공률) 42.2%임. 가장 강한 비교 대상인 학습 기반 TrajRAG는 78.1%와 40.2%, 기준 시스템 ApexNav는 74.8%와 36.4%임.
- 개선의 큰 부분은 perception 교체에서 옴. MCV를 끈 상태에서 front-end만 SAM 3.1로 바꾸면 성공률이 74.8%에서 80.1%로 오름. 같은 SAM 3.1 위에서 MCV를 켜면 83.5%로 3.4퍼센트포인트 더 오름. 대신 step당 perception 시간은 132ms에서 384ms로 늘어남.
- MCV만 다른 학습 없는 ObjectNav 시스템에 붙이면 HM3Dv2 성공률이 ApexNav 74.8%에서 76.2%로, MSGNav 73.5%에서 76.4%로 오름.
- 다른 실내 장면 모음인 MP3D와 HM3Dv1에서는 SPL이 비교 방법 중 가장 높음. 성공률은 앞서지 못하며, HM3Dv1 성공률은 61.6%로 비교 방법 GLMap의 62.7%보다 낮음.

**한계**

모든 실험은 Habitat 시뮬레이션이며 실로봇 실험은 없고, 본문에 코드 공개 주소도 없음. 방법은 이동 중 우연히 얻은 시점에만 기대므로, 좁은 복도처럼 옆 방향을 볼 수 없는 경우에는 후보가 판정되지 않은 채 남는다고 저자들이 밝힘. 결과는 episode 집합당 한 번의 수치이며 seed 분산이나 통계 검정은 보고하지 않음.

**누리랩 연구와의 연결**

- robot memory와 object-centric 표현 관점에서, 물체별 근거를 관측 방향으로 나눠 저장하고 상한 있는 가중치로 합치는 설계는 3D scene graph나 semantic map의 노드 갱신 규칙에 바로 옮겨 볼 수 있음.
- 잘못된 정지를 방향별 반대 근거로 거부하고 다시 탐색하는 구조는 failure detection과 recovery의 한 형태임. 부족한 방향을 직접 보러 가는 active perception(NBV)과 결합하는 것은 저자들도 남긴 과제임.

*대표 그림: 거울 4개에서 얻은 탐지 205개를 상대 시점 방향별로 집계한 측정 그림임. (a)는 30도 구간별 카테고리 탐지 수로, 0도 근처에 Mirror 탐지가 80개 넘게 몰려 있고 다른 방향은 드묾. (b)는 카테고리와 방향에 따른 confidence 분포로, 방향에 따라 카테고리별 점수가 달라짐을 보임.*

---

### 15. Never Stop Learning: Test-Time Reinforcement Learning for Vision-Language-Action Models (55점)

[arXiv](https://arxiv.org/abs/2612.12304) · [PDF](https://arxiv.org/pdf/2612.12304) · [alphaXiv](https://www.alphaxiv.org/abs/2612.12304) · [프로젝트 페이지](https://swilder7.github.io/explore-vla)

- **저자**: Xinying Yi, Jingjing Jiang, Chao Ma
- **분야**: VLA · robotics relevance 10/10 · 1차 스크리닝 78점
- **학회**: NeurIPS 2026 채택 · 근거: comments에 "Accepted at NeurIPS 2026"
- **읽은 원문**: PDF 전문

> VLA를 실행하는 도중 매 단계 시뮬레이터에서 후보 action chunk 8개를 미리 굴려 보고, 물리 상태로 계산한 reward로 가장 좋은 chunk를 실행하면서 policy도 GRPO로 갱신함. SimplerEnv-WidowX에서 UniVLA의 평균 성공률이 69.8%에서 81.3%로 오름.

**무슨 문제인가**

VLA는 배포 뒤에도 실행 feedback으로 스스로 나아질 수 있어야 하지만, online RL을 test time에 붙이면 두 가지가 막힘. 사전학습된 policy는 demonstration이 만든 좁은 영역에서만 행동을 뽑으므로 후보 chunk가 거의 같고, 그러면 group 기반 advantage가 정보를 주지 못함. 과제 성공 여부는 episode 끝에 0/1로만 나오므로 chunk 단위 credit assignment가 어려움. 학습된 progress critic으로 dense reward를 주는 기존 방법(EVOLVE-VLA, TT-VLA)은 분포 밖 rollout에서 물리적 진행과 어긋날 수 있음.

**어떻게 푸나**

EXPLORE(Exploitation과 Exploration을 함께 쓰는 test-time RL 틀)는 매 decision step마다 같은 절차를 반복함. 먼저 현재 관측과 instruction으로 후보 action chunk 8개를 만들며, 일부는 높은 likelihood 쪽(beam search 또는 guidance scale λ>1)에서, 나머지는 넓힌 분포(ancestral sampling 또는 λ=1)에서 뽑음. 각 후보는 저장해 둔 같은 시뮬레이터 상태에서 정해진 step 수만큼 굴려 점수를 매기고, 끝나면 상태를 되돌림. 점수는 object pose, 접촉, grasp 여부, 상대 거리 같은 물리량에 지수 감쇠·sigmoid·축 방향 진행 함수를 씌운 step reward를 과제별 가중치로 더한 값임. reward가 가장 높은 chunk만 실제로 실행하고, group 내 최고 reward가 평균보다 정해진 차이 이상 높을 때만(Reward-Margin Gating) policy를 한 step 갱신함. 갱신에 쓰는 A2-GRPO는 autoregressive head에는 action token log-likelihood를, likelihood가 없는 diffusion head에는 velocity-matching loss로 만든 비율을 쓰는 GRPO 변형임.

**결과**

- 같은 physics reward로 고르기만 하고 policy는 갱신하지 않는 Best-of-N과 비교함. DexMG(3개 embodiment의 양손·dexterous 조작 과제 9개)에서 diffusion VLA인 ACG의 성공률은 Best-of-N 42.44%, EXPLORE 46.19%임. SimplerEnv-WidowX(WidowX 팔 조작 과제 4개)에서 autoregressive VLA인 UniVLA는 72.92% 대 81.25%임. 예측 entropy를 줄이도록 test time에 모델을 갱신하는 Tent 방식 적응은 SimplerEnv-WidowX에서 baseline보다 2.08퍼센트포인트 낮아짐.
- reward만 바꾼 ablation에서 text-image 정렬, 동작 매끄러움, group 내 합의 reward는 baseline 대비 1.04~3.39퍼센트포인트 오름에 그침. physics reward는 같은 조건에서 UniVLA를 11.46퍼센트포인트, ACG를 9.92퍼센트포인트 올림.
- ACG에서 DexMG 평균 성공률이 재평가 baseline 36.27%에서 46.19%로 오름(seed 3개). ACG 논문이 보고한 값 44.00%와 비교하면 차이는 2.19퍼센트포인트임. RoboCasa(일상 조작 과제 24개)에서는 41.2%에서 43.8%로 오름.
- 모든 실험은 시뮬레이션뿐이고 실로봇 실험은 없음. 실행 시간은 DexMG 기준 baseline 2.01시간 대비 16.84시간임. 본문에 코드 저장소 주소는 없음.

**한계**

방법이 test time에 시뮬레이터 상태 저장·복원과 object pose·접촉 같은 privileged 상태를 쓰므로, 같은 절차를 실제 로봇에 그대로 옮길 수 없음. 그래서 논문의 성능 비교 표에 함께 실린 다른 VLA들과는 쓰는 정보가 달라 직접 비교가 어려움. 과제별 reward 항과 가중치를 사람이 정해야 하고, 갱신된 policy가 시뮬레이터 lookahead 없이 다른 episode에서도 나아지는지는 보이지 않음.

**누리랩 연구와의 연결**

- test-time optimization 관점에서 '후보 선택'과 '선택 후 policy 갱신'의 몫을 Best-of-N 대비 수치로 나눠 보인 사례임. 실로봇에서는 시뮬레이터 대신 world model로 후보를 굴리는 방향의 비교 기준으로 쓸 수 있음.
- 접촉·grasp 같은 물리 primitive로 만든 chunk 단위 process reward는 failure detection에서 chunk별 진행 신호를 정의할 때 참고가 됨.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림이며, 입력(관측과 실·바늘 꿰기 instruction)에서 탐색·활용 후보 group 생성으로 이어짐. 이어서 저장된 시뮬레이터 상태에서 pose·거리·접촉·grasp primitive로 reward를 계산하고, 가장 높은 chunk를 실행한 뒤 gating을 거쳐 A2-GRPO로 policy를 갱신하는 흐름을 보여 줌.*

---

## 오늘의 흐름

- **world action model에 기억을 붙이는 연구**: 미래 영상과 action을 함께 생성하는 world action model(WAM)이 지금 관측만 보고 행동하는 문제를 다룬 논문이 여럿 나옴. 3D voxel 상태, attention head별 key-value cache 요약, demonstration 구간 검색처럼 기억의 형태는 논문마다 다름. [StateWAM](https://arxiv.org/abs/2612.11841), [What Memory Do World Models Need?](https://arxiv.org/abs/2612.13504), [Watching the Demo, or Ignoring It?](https://arxiv.org/abs/2612.11911)
- **VLA 기억의 단위를 무엇으로 둘지**: 기억 단위를 keyframe으로 두고 저장 결정을 RL로 배우는 방법과, scene graph 변화 기록으로 두고 완료를 집합 비교로 확인하는 방법이 함께 나옴. 둘 다 기억 없는 VLA보다 기억 과제 성공률을 올림(GraphGit은 23.0%에서 66.5%). navigation에서 물체별 근거를 관측 방향으로 나눠 기억하는 MOCNav도 같은 문제를 다룸. [RAEM](https://arxiv.org/abs/2612.12668), [GraphGit](https://arxiv.org/abs/2612.13192), [MOCNav](https://arxiv.org/abs/2612.12386)
- **world model이 실패를 제대로 생성하는지 재기**: world model을 policy 평가기로 쓰면 실패한 행동도 성공처럼 생성하는 경향이 있음. 이를 재는 benchmark와, action 신호를 로봇 팔 영역에 모아 이 오류를 줄이는 module이 같은 날 나옴. [WorldTruth](https://arxiv.org/abs/2612.11851), [ActRefiner](https://arxiv.org/abs/2612.13170)
- **실패 rollout을 VLA 학습 신호로 쓰기**: 실패 데이터를 버리지 않고 음수 advantage나 action 단위 preference로 바꿔 post-training에 씀. PIVOT은 실로봇에서 반복 학습하고, Knowing Where It Matters와 Never Stop Learning은 시뮬레이터 상태를 되돌려 같은 상황에서 action끼리 비교함. [PIVOT](https://arxiv.org/abs/2612.13002), [Knowing Where It Matters](https://arxiv.org/abs/2612.13296), [Never Stop Learning](https://arxiv.org/abs/2612.12304)
- **사람 영상과 생성 모델에서 action 끌어오기**: 사람 손 영상을 로봇 동작으로 옮기는 latent action, 이미지 생성 모델에 action을 patch로 넣는 WAM처럼 로봇 데이터 밖의 자원을 쓰는 연구가 이어짐. [MoBridge](https://arxiv.org/abs/2612.13011), [Awomo-0.5](https://arxiv.org/abs/2612.11741)

## 해볼 만한 연구

### world model의 실패 생성 정확도와 failure detection 성능의 관계

- 질문: world model이 실패를 얼마나 정확히 생성하는지가, 그 world model로 만든 failure detector의 성능을 얼마나 정하는지 밝힘.
- 첫 실험: WorldTruth가 실패를 일으키도록 만든 실행 코드(실패 템플릿)로 여러 world model의 실패 생성 정확도를 잼. 같은 모델들로 VLA rollout의 실패를 미리 예측하게 하고 두 값의 상관을 잼. ActRefiner를 붙이기 전후도 같이 비교함.
- 가장 가까운 연구: [WorldTruth](https://arxiv.org/abs/2612.11851)는 생성 정확도만 재고 detector로 쓰지 않음. [ActRefiner](https://arxiv.org/abs/2612.13170)는 평가기 오류율을 보지만 실패 종류별로 나누지 않음.

### scene graph 변화 기록 중 무엇을 저장할지 RL로 배우는 정책

- 질문: 저장할 기억을 고르는 RL 학습이 keyframe 대신 scene graph 변화 기록에서도 효과가 있는지 밝힘.
- 첫 실험: GraphGit이 scene graph가 바뀔 때마다 남기는 변화 기록(commit)을 기억 단위로 두고, RAEM의 recall credit(나중에 성공한 구간에서 꺼내 쓰인 기억에 reward를 소급)으로 저장 정책을 학습함. RoboMME(기억이 필요한 로봇 조작 과제 모음) 기억 과제에서 전체 기록 저장, 규칙 기반 저장과 비교함.
- 가장 가까운 연구: [RAEM](https://arxiv.org/abs/2612.12668)은 이미지 keyframe을 저장하고, [GraphGit](https://arxiv.org/abs/2612.13192)은 모든 변화를 저장하되 무엇을 지울지는 배우지 않음.

### 실로봇에서 시뮬레이터 대신 world model로 후보 action 고르기

- 질문: test-time에 후보 action chunk를 미리 굴려 보는 방식이 시뮬레이터 상태 없이 world model rollout만으로도 성능을 올리는지 밝힘.
- 첫 실험: 시뮬레이터 lookahead와 직접 비교할 수 있게 시뮬레이션에서 먼저 실험함. 같은 VLA의 후보 8개를 StateWAM류 WAM으로 굴려 예측 결과로 고르고, 시뮬레이터 lookahead, value 점수 기준 Best-of-N(후보 N개 중 value가 가장 높은 것 선택), 고르지 않는 경우와 성공률을 비교함. 차이가 확인되면 실로봇으로 옮김.
- 가장 가까운 연구: [Never Stop Learning](https://arxiv.org/abs/2612.12304)은 시뮬레이터 상태와 물체 pose를 그대로 읽어서 실로봇에 옮길 수 없음.

## 꼭 읽을 논문

- [StateWAM](https://arxiv.org/abs/2612.11841): 3D voxel 상태 기억으로 실로봇 장기 과제 4개 평균 성공률을 X-WAM의 26.0%에서 68.5%로 올린 WAM 기억 설계임.
- [GraphGit](https://arxiv.org/abs/2612.13192): scene graph 기억, subgoal 예측, 완료 확인을 한 표현으로 묶어 RoboMME 기억 과제 7개 평균 성공률을 기억 없는 π0.5의 23.0%에서 66.5%로 올림.
- [WorldTruth](https://arxiv.org/abs/2612.11851): world model을 failure detection에 쓰기 전에 실패를 제대로 생성하는지 점검할 기준을 줌.
- [PIVOT](https://arxiv.org/abs/2612.13002): 실패 rollout과 사람 교정을 하나의 목적 함수로 묶어 실로봇에서 π0.5를 반복 개선한 사례임.
- [RAEM](https://arxiv.org/abs/2612.12668): 무엇을 기억할지를 나중의 과제 성공으로 학습하는 구체적 reward 설계를 보여 줌.

---

<details>
<summary><strong>전체 1차 스크리닝 결과 (640편, 점수순)</strong></summary>

<table><thead><tr><th>#</th><th>제목</th><th>점수</th><th>Robotics</th><th>분야</th><th>한 줄 근거</th></tr></thead><tbody>
<tr><td>1</td><td><a href='https://arxiv.org/abs/2612.12304'>Never Stop Learning: Test-Time Reinforcement Learning for Vision-Language-Action Models</a></td><td>78</td><td>10</td><td>VLA</td><td>VLA에 test-time RL을 적용해 배포 중 개선함. test-time 최적화 주제에 직결됨</td></tr>
<tr><td>2</td><td><a href='https://arxiv.org/abs/2612.13011'>MoBridge: Learning Transferable Latent Actions for Cross-Embodiment World Modeling</a></td><td>78</td><td>9</td><td>World Model</td><td>latent action으로 인간 손에서 로봇 팔로 cross-embodiment world modeling함. manipulation 직접 연결됨</td></tr>
<tr><td>3</td><td><a href='https://arxiv.org/abs/2612.13002'>PIVOT: Policy Improvement via Trust-Region Optimization from Deployment Experience</a></td><td>74</td><td>10</td><td>VLA</td><td>배포 경험에서 trust-region으로 robot foundation model을 post-training함. 이질적 데이터 통합이 실용적임</td></tr>
<tr><td>4</td><td><a href='https://arxiv.org/abs/2612.11851'>WorldTruth: Benchmarking Failure Fidelity in Robotic World Models</a></td><td>74</td><td>9</td><td>World Model</td><td>robotic world model의 failure 충실도 benchmark와 taxonomy임. success hallucination 문제는 failure 주제에 직접 맞음</td></tr>
<tr><td>5</td><td><a href='https://arxiv.org/abs/2612.11741'>Awomo-0.5 Technical Report</a></td><td>72</td><td>10</td><td>VLA</td><td>pretrained video generator를 world action model로 바꿔 로봇 제어에 씀. VLA와 world model에 직접 해당함</td></tr>
<tr><td>6</td><td><a href='https://arxiv.org/abs/2612.12668'>RAEM: Retrieval-Aware Episodic Memory with Hindsight Credit Assignment for Long-Horizon Robotic Manipulation</a></td><td>72</td><td>9</td><td>Robot Memory</td><td>계층 VLA용 episodic memory와 hindsight credit assignment임. robot memory 주제에 직결됨</td></tr>
<tr><td>7</td><td><a href='https://arxiv.org/abs/2612.12324'>Seen2Map: Generative 3D Scene Priors for Active Mapping</a></td><td>72</td><td>8</td><td>3D Vision</td><td>active mapping에 생성형 3D scene prior를 사용해 미관측 영역을 추정함. NBV/active perception과 직접 연결됨</td></tr>
<tr><td>8</td><td><a href='https://arxiv.org/abs/2612.13170'>ActRefiner: Spatially Grounded Action Conditioning for Precise Action Following in World Models</a></td><td>72</td><td>8</td><td>World Model</td><td>action 공간 grounding으로 world model의 정밀 action following 개선함. 로봇 데이터 생성과 policy 평가에 연결됨</td></tr>
<tr><td>9</td><td><a href='https://arxiv.org/abs/2612.13504'>What Memory Do World Models Need?</a></td><td>72</td><td>7</td><td>World Model</td><td>interactive video world model이 revisit 시 필요한 memory 종류를 분석함. robot memory와 world model에 직접 관련됨</td></tr>
<tr><td>10</td><td><a href='https://arxiv.org/abs/2612.13296'>Knowing Where It Matters: Branching Off Demonstrations for On-Policy and Corrective Preferences in VLA Post-Training</a></td><td>70</td><td>10</td><td>VLA</td><td>시연에서 분기해 on-policy와 교정 선호로 VLA를 post-training함. 실패 지점 인식이 핵심임</td></tr>
<tr><td>11</td><td><a href='https://arxiv.org/abs/2612.11841'>StateWAM: Persistent World State for World Action Models</a></td><td>70</td><td>9</td><td>VLA</td><td>3D voxel 기반 persistent world state를 WAM에 도입해 갱신과 회상을 분리함. robot memory와 partial observability에 직접 관련됨</td></tr>
<tr><td>12</td><td><a href='https://arxiv.org/abs/2612.13192'>GraphGit: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling</a></td><td>70</td><td>9</td><td>Robot Memory</td><td>scene graph memory와 확인 가능한 world modeling 기반 조작 시스템임. memory와 scene graph 주제에 맞음</td></tr>
<tr><td>13</td><td><a href='https://arxiv.org/abs/2612.12151'>FGA-WAM: Flexible Grounded Acceleration Across Autoregressive and Non-Autoregressive World Action Models through Joint Video-Action Signals</a></td><td>68</td><td>9</td><td>VLA</td><td>world action model의 추론 가속으로 고주파 폐루프 제어를 겨냥함. 로봇 직접성 높으나 가속 중심임</td></tr>
<tr><td>14</td><td><a href='https://arxiv.org/abs/2612.12386'>MOCNav: Direction-Aware Evidence Competition over Multi-view Object-Centric Memory for Object-Goal Navigation</a></td><td>68</td><td>9</td><td>Navigation</td><td>object-centric 멀티뷰 memory 위 방향 인지 evidence 경쟁으로 ObjectNav 수행함. 로봇 memory와 직접 연결됨</td></tr>
<tr><td>15</td><td><a href='https://arxiv.org/abs/2612.11911'>Watching the Demo, or Ignoring It? Demonstration-Faithful In-Context Imitation for World Action Models</a></td><td>68</td><td>9</td><td>VLA</td><td>in-context WAM이 demo를 실제로 따르도록 cross-attention을 설계함. demo faithfulness 문제 제기가 의미 있음</td></tr>
<tr><td>16</td><td><a href='https://arxiv.org/abs/2612.13239'>PhysGuide: Steering Robotic Actions through Active Physical Perception</a></td><td>68</td><td>9</td><td>VLA</td><td>능동적 물리 지각으로 VLA와 WAM 행동을 조향함. active perception과 연결됨</td></tr>
<tr><td>17</td><td><a href='https://arxiv.org/abs/2612.13532'>Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation</a></td><td>66</td><td>10</td><td>Tactile</td><td>대규모 시각-촉각-언어-행동 데이터셋과 계층 촉각 WAM임. 촉각과 world model을 결합함</td></tr>
<tr><td>18</td><td><a href='https://arxiv.org/abs/2612.13264'>Height-Aware World Modeling for Continuous Vision-and-Language Navigation</a></td><td>66</td><td>9</td><td>Navigation</td><td>높이 인지 world modeling으로 VLN-CE 개선함. 항법 직접 연결이나 module 수준 기여일 수 있음</td></tr>
<tr><td>19</td><td><a href='https://arxiv.org/abs/2612.11791'>RoT-WAM: Refinement of Transitions for World-Action Models</a></td><td>66</td><td>9</td><td>VLA</td><td>world-action model에서 transition 예측을 action attention과 결합함. FastWAM 개선이나 구조적 아이디어는 있음</td></tr>
<tr><td>20</td><td><a href='https://arxiv.org/abs/2612.12116'>WrenchVLA: Learning Direct Wrench Control from Motion Demonstrations</a></td><td>66</td><td>9</td><td>VLA</td><td>VLA가 pose가 아닌 wrench를 직접 출력하도록 학습함. 접촉력 제어 문제 설정이 의미 있음</td></tr>
<tr><td>21</td><td><a href='https://arxiv.org/abs/2612.12528'>Exploring Visual Representations for World-Action Models</a></td><td>66</td><td>9</td><td>World Model</td><td>world-action model의 상태로 쓸 visual representation을 통제 실험으로 비교함. 설계 근거가 됨</td></tr>
<tr><td>22</td><td><a href='https://arxiv.org/abs/2612.12774'>Forget-Me-Not: Long-horizon Visual Memory for Humanoid Control with Large-Scale Reinforcement Learning</a></td><td>66</td><td>9</td><td>RL</td><td>humanoid 깊이 영상 RL에 장기 시각 memory를 부여함. memory와 RL 결합임</td></tr>
<tr><td>23</td><td><a href='https://arxiv.org/abs/2612.12911'>Embodied Veto for Vision-Language-Action Policies: Training-Free Runtime Subtask Selection via Low-Level Trajectory Previews</a></td><td>66</td><td>9</td><td>Failure Recovery</td><td>저수준 궤적 미리보기로 VLA subtask를 training-free로 거부·선택함. 런타임 복구 아이디어임</td></tr>
<tr><td>24</td><td><a href='https://arxiv.org/abs/2612.12818'>RoboAct-WorldVLA: Reinforcing Action Generation with a Latent Action-Understanding World Model</a></td><td>66</td><td>9</td><td>VLA</td><td>VLA 후보 action을 latent action-understanding world model로 미리 예측하고 언어 정렬 evaluator로 걸러 냄. 실패·counterfactual 후보로 offline 학습하고 RLBench·ManiSkill3·실로봇에서 성공률이 3.6~9.0퍼센트포인트 오름. test-time 평가 구조가 VLA·world model 주제와 직접 맞으나 개선 폭이 중간임</td></tr>
<tr><td>25</td><td><a href='https://arxiv.org/abs/2612.13205'>JanusWorld: Your World Generator is Also a World Memorizer</a></td><td>65</td><td>6</td><td>World Model</td><td>world generator가 memory 역할도 하는 통합 구조임. 재방문 일관성 다룸</td></tr>
<tr><td>26</td><td><a href='https://arxiv.org/abs/2612.12812'>Integrating Symbolic and World Model Planning via Learned Abstraction and Concretization</a></td><td>64</td><td>9</td><td>TAMP</td><td>symbolic 계획과 latent world model 계획을 학습된 추상화로 통합함. 주제와 잘 맞음</td></tr>
<tr><td>27</td><td><a href='https://arxiv.org/abs/2612.12927'>Structured Experience Distillation for VLA Self-Improvement</a></td><td>64</td><td>9</td><td>VLA</td><td>VLA 자기개선을 위해 경험을 구조적으로 증류함. 자기개선 설정이 적절함</td></tr>
<tr><td>28</td><td><a href='https://arxiv.org/abs/2612.13298'>What Do Continual World Action Models Actually Forget?</a></td><td>64</td><td>9</td><td>World Model</td><td>continual world action model이 무엇을 잊는지 분석함. 진단 기여가 있음</td></tr>
<tr><td>29</td><td><a href='https://arxiv.org/abs/2612.13474'>CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation</a></td><td>64</td><td>9</td><td>VLA</td><td>agentic DAgger로 VLA의 OOD 복구를 자기개선함. 사람 개입 비용을 줄임</td></tr>
<tr><td>30</td><td><a href='https://arxiv.org/abs/2612.13083'>EnRoute3D: Active 3D Exploration in Occluded Spaces with Mobile Manipulators</a></td><td>62</td><td>9</td><td>Active Perception</td><td>mobile manipulator의 가려진 공간 능동 3D 탐색임. active perception 주제와 일치함</td></tr>
<tr><td>31</td><td><a href='https://arxiv.org/abs/2612.13253'>Learning to Act from Unified Visual Experience</a></td><td>62</td><td>9</td><td>VLA</td><td>통합 시각 경험에서 행동을 학습함. 언어 비의존 표현 방향이 흥미로움</td></tr>
<tr><td>32</td><td><a href='https://arxiv.org/abs/2612.12897'>What Does It Cost to Go Online? Depth-Scale Consistency in Causal 3D Point Tracking</a></td><td>62</td><td>8</td><td>3D Vision</td><td>로봇용 causal online 3D point tracking의 depth scale 일관성 분석임</td></tr>
<tr><td>33</td><td><a href='https://arxiv.org/abs/2612.12040'>Kinodynamic Motion Diffusion via Temporal-Difference Learning</a></td><td>62</td><td>8</td><td>World Model</td><td>TD learning으로 motion diffusion을 실행 가능성에 맞춰 조합하는 발상은 신선하나 휴머노이드 모션 범위로 한정됨</td></tr>
<tr><td>34</td><td><a href='https://arxiv.org/abs/2612.13006'>HS-CVR: Test-Time Scaling with World Models for Spatial Reasoning</a></td><td>62</td><td>7</td><td>World Model</td><td>world model 기반 test-time scaling으로 공간 추론 수행함. 관측 선택 문제 다룸</td></tr>
<tr><td>35</td><td><a href='https://arxiv.org/abs/2612.13168'>WorldRehearsal: A Training-Free Agent System for Control and Memory in Video World Models</a></td><td>62</td><td>7</td><td>World Model</td><td>world model의 control과 memory를 training-free agent로 구성함. 일관성 문제 다룸</td></tr>
<tr><td>36</td><td><a href='https://arxiv.org/abs/2612.13258'>WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis</a></td><td>62</td><td>7</td><td>World Model</td><td>WAM, VLA, 비디오 모델을 아우르는 world model 평가 프레임워크임</td></tr>
<tr><td>37</td><td><a href='https://arxiv.org/abs/2612.13621'>SimNet++: From Real Captures to Physically Interactive Worlds</a></td><td>62</td><td>6</td><td>3D Vision</td><td>실제 촬영 장면을 물리 상호작용 가능한 world로 복원함. 시뮬레이션용 asset 생성으로 로봇 학습에 쓸모 있음</td></tr>
<tr><td>38</td><td><a href='https://arxiv.org/abs/2612.12638'>PhaseTex: Phase-Guided Multi-View Texture Attacks on Vision-Language-Action Models</a></td><td>60</td><td>9</td><td>VLA</td><td>VLA 모델에 대한 multi-view texture 적대 공격임. 안전성 관점이며 새 문제 설정임</td></tr>
<tr><td>39</td><td><a href='https://arxiv.org/abs/2612.11964'>PhysQuant: A Study of Quantitative Physical Understanding, Control, and Planning in Vision-Language-Action Models</a></td><td>60</td><td>9</td><td>VLA</td><td>VLA의 정량적 물리 이해 benchmark와 50K trajectory 데이터셋임. 평가 공백을 채우나 benchmark 위주임</td></tr>
<tr><td>40</td><td><a href='https://arxiv.org/abs/2612.12760'>ViTacDex: Visuo-Tactile Policy Learning for Dexterous In-hand Object Reorientation</a></td><td>60</td><td>9</td><td>Tactile</td><td>시각-촉각 policy로 in-hand 재배향을 학습함. 주제는 맞으나 새로움은 보통임</td></tr>
<tr><td>41</td><td><a href='https://arxiv.org/abs/2612.13359'>WholeDex: Hand Pose as an Interface for Whole-Body Dexterous Interaction Generation from Human Videos</a></td><td>60</td><td>9</td><td>Dexterous</td><td>인간 영상에서 손 pose 인터페이스로 전신 dexterous 상호작용을 생성함. 구체적 문제임</td></tr>
<tr><td>42</td><td><a href='https://arxiv.org/abs/2612.13510'>Contact-Informed Visuomotor Interface: Learning Force-Vision Fusion in Image Space for Contact-Rich Manipulation</a></td><td>60</td><td>9</td><td>Manipulation</td><td>힘·토크를 이미지 공간에서 시각과 융합함. 접촉 풍부 조작 표현임</td></tr>
<tr><td>43</td><td><a href='https://arxiv.org/abs/2612.12086'>HSGC-Explore: Incremental Hierarchical Scene Graph Completion for Embodied Exploration</a></td><td>60</td><td>8</td><td>Navigation</td><td>계층 scene graph를 완성해 탐색에 쓰는 방식임. scene graph 주제와 맞으나 점진적 확장 성격임</td></tr>
<tr><td>44</td><td><a href='https://arxiv.org/abs/2612.12429'>Contact as a Unified World-Model Interface for Humanoid Whole-Body Interaction</a></td><td>60</td><td>8</td><td>World Model</td><td>접촉을 humanoid world model의 통합 인터페이스로 사용함. world model 주제와 맞음</td></tr>
<tr><td>45</td><td><a href='https://arxiv.org/abs/2612.12694'>Goal2View: Planning Reachable Views for Object-Goal Navigation</a></td><td>60</td><td>8</td><td>Navigation</td><td>object-goal navigation에서 도달 가능한 시점을 계획함. active view 관점이 좋음</td></tr>
<tr><td>46</td><td><a href='https://arxiv.org/abs/2612.12981'>AeroWAM: Progress-Aware World Action Model for Long-Horizon Aerial Vision-Language Navigation</a></td><td>60</td><td>8</td><td>Navigation</td><td>진행도 인식 world action model로 장기 항공 VLN을 수행함. 문제 설정이 좋음</td></tr>
<tr><td>47</td><td><a href='https://arxiv.org/abs/2612.11970'>One Touch, Two Futures: Counterfactual Evaluation and Calibration for Contact World Models</a></td><td>60</td><td>7</td><td>World Model</td><td>접촉 world model이 touch 한 번을 미시도 action 예측에 과하게 반영하는 문제를 SWAP counterfactual 평가로 분리함. ManiSkill에서 update 크기를 줄이는 보정을 보였으나 paired loss는 개선이 불분명하고 shift 회복은 나쁨. 접촉·촉각 world model의 평가 틀로 신선함</td></tr>
<tr><td>48</td><td><a href='https://arxiv.org/abs/2612.12963'>WildTrack3D: Metric 3D Tracking in the Wild</a></td><td>60</td><td>6</td><td>3D Vision</td><td>야외 metric 3D tracking 데이터와 방법임</td></tr>
<tr><td>49</td><td><a href='https://arxiv.org/abs/2612.13043'>RayMem: Ray-Indexed Memory for Consistent Video World Models</a></td><td>60</td><td>5</td><td>World Model</td><td>depth 없이 카메라 ray에 patch를 주소로 두는 RayMem으로 video world model의 장면 일관성을 유지함. 재방문 PSNR이 2D 메모리보다 1.1dB, 3D 메모리보다 2.6dB 높음. 기억과 world model을 잇는 새 표현이나 Wan2.1-1.3B 생성 일관성 평가에 한정되고 로봇 과제는 없음</td></tr>
<tr><td>50</td><td><a href='https://arxiv.org/abs/2612.12606'>Bridging the Near-Field Blind Spot: Phase-Selective Geometric Guidance for Dexterous VLAs</a></td><td>58</td><td>9</td><td>VLA</td><td>dexterous VLA의 근접 시야 사각을 단계별 geometric guidance로 보완함. 가설이 구체적임</td></tr>
<tr><td>51</td><td><a href='https://arxiv.org/abs/2612.12636'>DuoWAM: Dual-Level Predictive Representation Learning for Robot Manipulation</a></td><td>58</td><td>9</td><td>World Model</td><td>이중 수준 미래 예측 표현을 학습해 조작을 개선함. world-action 계열 표현 학습임</td></tr>
<tr><td>52</td><td><a href='https://arxiv.org/abs/2612.12919'>PreFlight: Agent Review and Inference-Time Guidance for Frozen Vision-Language-Action Policies</a></td><td>58</td><td>9</td><td>VLA</td><td>frozen VLA에 에이전트 검토와 inference-time 가이드를 줌. test-time 주제이나 증분적임</td></tr>
<tr><td>53</td><td><a href='https://arxiv.org/abs/2612.13645'>Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models</a></td><td>58</td><td>9</td><td>VLA</td><td>OpenVLA-LIBERO-10에서 SAE로 weight 공간을 조향해 추가 데이터 없이 inference 시점에 행동 개념을 조절함. &#x27;fast&#x27; 개념으로 실행 시간을 0.5~1.42초 줄임. VLA 해석성·제어라는 직접 주제이나 단일 개념과 특정 steering 강도에서만 이득이고 실로봇 검증이 없음</td></tr>
<tr><td>54</td><td><a href='https://arxiv.org/abs/2612.12064'>RoboCommons: Open, Evolving Evaluation for Generalist Robot Policies</a></td><td>58</td><td>8</td><td>Manipulation</td><td>언어로 과제를 지정하는 generalist policy 개방형 평가 harness임. 평가 인프라 기여임</td></tr>
<tr><td>55</td><td><a href='https://arxiv.org/abs/2612.12622'>MimicPhys: Execution-Aware Video Motion Capture for Humanoids with a Differentiable World Model</a></td><td>58</td><td>8</td><td>Humanoid</td><td>미분 가능 world model로 실행 가능성을 고려한 영상 모션 캡처를 함. 문제 설정이 좋음</td></tr>
<tr><td>56</td><td><a href='https://arxiv.org/abs/2612.12968'>Motion Atlas: Zero-Shot Humanoid Control via Execution-Aware Graph Search</a></td><td>58</td><td>8</td><td>Humanoid</td><td>execution-aware 그래프 탐색으로 zero-shot humanoid 제어함. 실행 오차를 반영함</td></tr>
<tr><td>57</td><td><a href='https://arxiv.org/abs/2612.12715'>State-Aware Adaptive Task Synthesis for Goal-Oriented Multimodal Planning</a></td><td>58</td><td>7</td><td>Embodied AI</td><td>상태 인지 task 합성으로 목표 지향 멀티모달 planning함. 장기 planning 관련됨</td></tr>
<tr><td>58</td><td><a href='https://arxiv.org/abs/2612.12156'>Efficient Online Anomaly Recovery from Memory for Robotic Systems</a></td><td>58</td><td>7</td><td>Failure Recovery</td><td>MPC 이상 상황을 memory로 복구함. failure recovery 주제와 맞으나 제어 범위임</td></tr>
<tr><td>59</td><td><a href='https://arxiv.org/abs/2612.12494'>Looped Foundation Transformer for Video Geometry</a></td><td>58</td><td>6</td><td>3D Vision</td><td>looped transformer로 video geometry 복원함. 효율적 기하 backbone임</td></tr>
<tr><td>60</td><td><a href='https://arxiv.org/abs/2612.13049'>ExoRoute: Activity-Aware Exocentric Conditioning for Exocentric-to-Egocentric Video Generation</a></td><td>58</td><td>6</td><td>Video</td><td>exo-to-ego 영상 생성으로 로봇 1인칭 인지 겨냥함</td></tr>
<tr><td>61</td><td><a href='https://arxiv.org/abs/2612.13697'>GeoCompass: A Camera-Aware Geometric VLM for Spatial Perception and Reasoning</a></td><td>58</td><td>5</td><td>Multimodal</td><td>camera 인지 geometric VLM으로 공간 reasoning을 개선함. embodied spatial reasoning에 부분 관련됨</td></tr>
<tr><td>62</td><td><a href='https://arxiv.org/abs/2612.13357'>Scale2Act: Exploring Efficient Embodied Pretraining Recipe with Egocentric and Robot Experience</a></td><td>56</td><td>9</td><td>VLA</td><td>egocentric 인간 데이터와 로봇 데이터의 pretraining 레시피를 탐구함. 경험 연구 위주임</td></tr>
<tr><td>63</td><td><a href='https://arxiv.org/abs/2612.13380'>Beyond the Executed Prefix: Risk-Aware Full-Chunk Optimization for Robotic Manipulation</a></td><td>56</td><td>8</td><td>Manipulation</td><td>action chunk 전체를 위험 인식으로 최적화함. 안전 필터 확장임</td></tr>
<tr><td>64</td><td><a href='https://arxiv.org/abs/2612.12095'>Rehearse, Then Act: Safe, Constrained Long-Horizon Manipulation with a Digital Twin</a></td><td>55</td><td>8</td><td>Manipulation</td><td>digital twin 리허설로 제약 있는 long-horizon 조작을 계획함. 방향은 좋으나 새로움은 보통임</td></tr>
<tr><td>65</td><td><a href='https://arxiv.org/abs/2612.12633'>Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation</a></td><td>55</td><td>8</td><td>Manipulation</td><td>geometry와 local VLA를 agentic harness로 연결해 long-horizon을 수행함. 전환 시점 판단이 핵심임</td></tr>
<tr><td>66</td><td><a href='https://arxiv.org/abs/2612.11736'>Continual World Models with Historical Distribution Regularization</a></td><td>55</td><td>6</td><td>World Model</td><td>재학습 데이터 없이 world model을 continual 갱신하는 정규화임. continual world model로 관련됨</td></tr>
<tr><td>67</td><td><a href='https://arxiv.org/abs/2612.11761'>Outperforming Imperfect Demonstrator: Investigating Preference Integration in Adversarial Imitation Learning</a></td><td>55</td><td>6</td><td>RL</td><td>adversarial imitation learning에 preference를 통합해 demonstrator를 능가함. IL/RL 주제와 직접 관련됨</td></tr>
<tr><td>68</td><td><a href='https://arxiv.org/abs/2612.13513'>Adaptive Behavioral Foundation Models: Continual Training from Reward-Free Experience</a></td><td>55</td><td>6</td><td>RL</td><td>reward-free 경험으로 behavioral foundation model을 continual 학습함. 일반 policy와 RL 주제에 관련됨</td></tr>
<tr><td>69</td><td><a href='https://arxiv.org/abs/2612.12422'>REVIVE: REVisable Inference-time Visual Event Memory for Streaming Video Understanding</a></td><td>55</td><td>5</td><td>Video</td><td>streaming 영상 이해용 수정 가능한 event memory임. 로봇 memory와 연결 가능함</td></tr>
<tr><td>70</td><td><a href='https://arxiv.org/abs/2612.12474'>Atlas: Autoregressive View Synthesis from Reconstruction to Generation</a></td><td>55</td><td>5</td><td>3D Vision</td><td>재구성과 생성을 autoregressive view synthesis로 통합함. world model 쪽 시사점 있음</td></tr>
<tr><td>71</td><td><a href='https://arxiv.org/abs/2612.12642'>S2B-STAR: From Counterfactual Shadows to Boundary Feedback in Safe Reinforcement Learning</a></td><td>55</td><td>5</td><td>RL</td><td>safe RL에서 위험 counterfactual action을 boundary feedback으로 활용함. counterfactual과 safe RL 주제이나 로봇 검증은 불확실함</td></tr>
<tr><td>72</td><td><a href='https://arxiv.org/abs/2612.13438'>LeapBot-CE: Learning Cloud-Edge Interfaces for Asynchronous World Action Models</a></td><td>54</td><td>8</td><td>VLA</td><td>클라우드-엣지 비동기 world action model 인터페이스임. 지연 문제는 실용적임</td></tr>
<tr><td>73</td><td><a href='https://arxiv.org/abs/2612.11780'>ThermoWeaver: Thermal Data Policies for Task-Valid Manipulation Data</a></td><td>52</td><td>8</td><td>Manipulation</td><td>thermal 시뮬레이션에서 MLLM 검사로 task-valid 조작 demo를 생성함. 데이터 생성과 failure 수정 관점이나 시뮬레이션 중심임</td></tr>
<tr><td>74</td><td><a href='https://arxiv.org/abs/2612.11989'>HumanoidDojo: A Comprehensive Humanoid Loco-Manipulation Benchmark for Whole-Body Coordination and Long-Horizon Tasks</a></td><td>52</td><td>8</td><td>Manipulation</td><td>humanoid loco-manipulation 장기 과제 benchmark임. 필요한 평가이나 benchmark 기여임</td></tr>
<tr><td>75</td><td><a href='https://arxiv.org/abs/2612.12245'>Safety-Aware Diffusion Policies via Denoising-Time CBF Filtering for Robotic Manipulation</a></td><td>52</td><td>8</td><td>Manipulation</td><td>diffusion policy denoising 중 CBF 필터로 안전성을 확보함. 실용적이나 증분적임</td></tr>
<tr><td>76</td><td><a href='https://arxiv.org/abs/2612.12764'>Motion2Force: Motion-Conditioned Interaction-Force Augmentation for Humanoid Whole-Body Control</a></td><td>52</td><td>8</td><td>Humanoid</td><td>모션에서 상호작용 힘을 증강해 humanoid 전신 제어를 학습함. 유용한 데이터 증강임</td></tr>
<tr><td>77</td><td><a href='https://arxiv.org/abs/2612.13611'>VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models</a></td><td>52</td><td>8</td><td>VLA</td><td>subtask 감독 신호를 확장하는 데이터 방법임. 계층 VLA에 유용함</td></tr>
<tr><td>78</td><td><a href='https://arxiv.org/abs/2612.11870'>Can Large Language Models Pilot UAVs? A Capability-Boundary Study</a></td><td>52</td><td>7</td><td>Embodied AI</td><td>LLM이 UAV를 직접 조종할 수 있는지 AeroLab 벤치마크로 한계를 가름. LLM pilot이 진행률 10% 미만이고 임무 분해는 잘함을 보여 slow semantic layer 배치를 뒷받침함. 시뮬레이션 중심이나 embodied 평가로 의미가 큼</td></tr>
<tr><td>79</td><td><a href='https://arxiv.org/abs/2612.12541'>DriveMoT: A Mixture of Transformers with Plug-in Visual Experts for Driving World Action Modeling</a></td><td>52</td><td>6</td><td>World Model</td><td>주행 world action model에 시각 expert를 plug-in함. 주행 한정이나 WAM 구조 관련됨</td></tr>
<tr><td>80</td><td><a href='https://arxiv.org/abs/2612.11927'>CoWorld: Expanding World Modeling to Diverse and Realistic Multi-Agent Environments</a></td><td>52</td><td>5</td><td>World Model</td><td>멀티에이전트 video world model로 physical AI 확장함. 새 formulation이나 로봇 직접성은 제한적임</td></tr>
<tr><td>81</td><td><a href='https://arxiv.org/abs/2612.13468'>Robust, Then Precise: Making Video Models Great Point Trackers</a></td><td>52</td><td>5</td><td>Video</td><td>video model 기반 point tracker로 robust 후 precise 학습함</td></tr>
<tr><td>82</td><td><a href='https://arxiv.org/abs/2612.12581'>Long-Term Textual-Visual Memory for Streaming Video Understanding</a></td><td>52</td><td>4</td><td>Video</td><td>streaming 영상용 텍스트-시각 장기 memory임</td></tr>
<tr><td>83</td><td><a href='https://arxiv.org/abs/2612.13701'>Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models</a></td><td>52</td><td>4</td><td>World Model</td><td>digital twin을 multi-agent video world model의 영속 상태로 씀. persistent memory 아이디어는 흥미로우나 로봇 아님</td></tr>
<tr><td>84</td><td><a href='https://arxiv.org/abs/2612.12561'>HanToken: Compact Visuomotor Policies for Bimanual Dexterous Imitation</a></td><td>50</td><td>9</td><td>Dexterous</td><td>양손 dexterous imitation용 compact token policy임. 방향은 맞으나 증분적임</td></tr>
<tr><td>85</td><td><a href='https://arxiv.org/abs/2612.11864'>Unified SE(3) Whole-Body Trajectory Optimization and Command-Adjustable Agile Motion Imitation for Wheeled-Quadruped Robots</a></td><td>50</td><td>8</td><td>RL</td><td>wheeled-quadruped용 SE(3) trajectory optimization과 motion imitation 통합임. 로봇 중심이나 incremental한 제어 공학임</td></tr>
<tr><td>86</td><td><a href='https://arxiv.org/abs/2612.12289'>AgentMimic: Cross-Embodiment Transfer for Humanoid Whole-Body Control with Agentic Weight Editing</a></td><td>50</td><td>8</td><td>Humanoid</td><td>에이전트 방식 weight 편집으로 humanoid embodiment를 전이함. 참신하나 검증 범위 불확실함</td></tr>
<tr><td>87</td><td><a href='https://arxiv.org/abs/2612.13117'>LOD-Grasp: Language-Aligned Diffusion with Part-Orientation Conditioning for Task-Oriented Grasping</a></td><td>50</td><td>8</td><td>Grasping</td><td>언어 정렬 diffusion과 부위·방향 조건의 과제 지향 grasp임. 증분적임</td></tr>
<tr><td>88</td><td><a href='https://arxiv.org/abs/2612.13404'>PrototypeBench: Real-World Robot Evaluation with Reproducible Scenes, Automated Scene Switching, and Process Understanding</a></td><td>50</td><td>8</td><td>VLA</td><td>실로봇 VLA 재현 가능 benchmark와 자동 장면 전환임. 인프라 기여임</td></tr>
<tr><td>89</td><td><a href='https://arxiv.org/abs/2612.12126'>SPECTRE: Skeleton Priority Estimation Conditioned on TAMP Refinement Evidence</a></td><td>50</td><td>7</td><td>TAMP</td><td>TAMP 계획 순위 모델에 refinement 증거를 조건으로 줌. 개선 폭이 한정된 방법임</td></tr>
<tr><td>90</td><td><a href='https://arxiv.org/abs/2612.12068'>One-VIO: Intrinsics and Extrinsics Calibration-Free Learned Visual-Inertial Odometry for Any Lens</a></td><td>50</td><td>6</td><td>3D Vision</td><td>캘리브레이션 불필요 learned VIO로 로봇 state estimation에 유용함</td></tr>
<tr><td>91</td><td><a href='https://arxiv.org/abs/2612.12714'>Journey Dataset: Connecting Scenes and Motion Along a 400km Walk</a></td><td>50</td><td>6</td><td>Navigation</td><td>400km 보행 scene-motion 데이터셋임. 이동 관찰자 공간 지능에 유용함</td></tr>
<tr><td>92</td><td><a href='https://arxiv.org/abs/2612.12129'>SAM 4D: Temporally Coherent Online Object Reconstruction</a></td><td>50</td><td>5</td><td>3D Vision</td><td>온라인 시간 일관 객체 4D 복원임. object-centric 표현에 연결됨</td></tr>
<tr><td>93</td><td><a href='https://arxiv.org/abs/2612.12912'>VGGT-$Δ$: 3D Change Detection Made Easy</a></td><td>50</td><td>5</td><td>3D Vision</td><td>unposed 두 이미지 3D change detection임. VGGT 기반이며 로봇 scene 변화 감지에 쓸 만함</td></tr>
<tr><td>94</td><td><a href='https://arxiv.org/abs/2612.13582'>MOCA: Multi-Object Clustering and Assembly with Rectified Point Flow</a></td><td>50</td><td>5</td><td>Manipulation</td><td>다물체 파편 clustering과 assembly를 rectified point flow로 풀음. 조립 문제로 새 formulation이나 로봇 실험은 불확실함</td></tr>
<tr><td>95</td><td><a href='https://arxiv.org/abs/2612.12010'>LAMP: Efficient Online Video Understanding via Read-While-Write KV Cache</a></td><td>50</td><td>4</td><td>Video</td><td>streaming video용 KV cache 메모리 설계임. 로봇 memory와 부분 연결됨</td></tr>
<tr><td>96</td><td><a href='https://arxiv.org/abs/2612.12859'>Truth from Dreams: Reconciling Generated and Real Views for Monocular Dynamic Gaussian Splatting</a></td><td>50</td><td>4</td><td>3D Vision</td><td>단안 동적 GS에서 생성 view와 실제 view를 조정함. 동적 장면 표현임</td></tr>
<tr><td>97</td><td><a href='https://arxiv.org/abs/2612.12717'>A Portable Data Collection System with Human Gaze toward Coarse-to-Fine Imitation Learning</a></td><td>48</td><td>8</td><td>Imitation Learning</td><td>시선 기반 휴대형 demonstration 수집 시스템임. 데이터 수집 도구 성격임</td></tr>
<tr><td>98</td><td><a href='https://arxiv.org/abs/2612.12448'>Kinex: One Self-Improving Agent for Every Robot</a></td><td>48</td><td>7</td><td>Embodied AI</td><td>coding agent로 로봇을 제어하는 자기개선 harness임. 평가 근거가 불확실함</td></tr>
<tr><td>99</td><td><a href='https://arxiv.org/abs/2612.13137'>Execution-Constrained Action-Chunk Learning for Few-Episode Quadruped Locomotion Adaptation</a></td><td>48</td><td>7</td><td>Locomotion</td><td>소수 episode 사족 보행 적응용 action chunk 학습임. 적응 설정은 유용함</td></tr>
<tr><td>100</td><td><a href='https://arxiv.org/abs/2612.12251'>SuperDynamics: Learning Implicit Policies as Continuous-Time Action Functions</a></td><td>46</td><td>7</td><td>Imitation Learning</td><td>연속시간 action 함수로 implicit policy를 표현함. 표현 아이디어는 있으나 근거 불확실함</td></tr>
<tr><td>101</td><td><a href='https://arxiv.org/abs/2612.13193'>Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents</a></td><td>46</td><td>7</td><td>Embodied AI</td><td>robot-use agent harness의 자기개선 학습 틀임. 근거는 제한적임</td></tr>
<tr><td>102</td><td><a href='https://arxiv.org/abs/2612.12202'>Listen, Speak, and Move: Controllable Whole-Body Conversational Interaction from Avatars to Humanoids</a></td><td>45</td><td>6</td><td>Embodied AI</td><td>대화 기반 전신 모션을 아바타에서 휴머노이드까지 제어함. 응용은 있으나 manipulation과는 거리 있음</td></tr>
<tr><td>103</td><td><a href='https://arxiv.org/abs/2612.12398'>RetractBench: Measuring, Explaining, and Repairing Answer Retraction Failures in Streaming Video MLLMs</a></td><td>45</td><td>3</td><td>Video</td><td>스트리밍 video MLLM 답변 철회 실패 benchmark임. failure 진단 관점은 있음</td></tr>
<tr><td>104</td><td><a href='https://arxiv.org/abs/2612.12890'>GG4D: Geometry-Guided Dynamic Novel-View Synthesis</a></td><td>45</td><td>3</td><td>3D Vision</td><td>feed-forward 동적 novel view synthesis임</td></tr>
<tr><td>105</td><td><a href='https://arxiv.org/abs/2612.13496'>Sample&amp;Fuse: Enhancing Feed-Forward 3D Gaussian Splatting Renders with Per-Ray Depth Distributions</a></td><td>45</td><td>3</td><td>3D Vision</td><td>feed-forward 3DGS 렌더를 ray별 depth 분포로 보정함. 로봇 연결 약하고 렌더 enhancer 수준의 개선임</td></tr>
<tr><td>106</td><td><a href='https://arxiv.org/abs/2612.11776'>Just Add Noise: Renoise-Denoise is a Universal Primitive for Generative Control</a></td><td>45</td><td>2</td><td>Generative</td><td>renoise-denoise를 범용 생성 제어 primitive로 제안함. 생성 모델 원리이나 로봇 연결 약함</td></tr>
<tr><td>107</td><td><a href='https://arxiv.org/abs/2612.12567'>Task-Level Compute Energy of Asynchronous VLA Execution: A Preregistered Real-Robot Study</a></td><td>44</td><td>8</td><td>VLA</td><td>비동기 VLA 실행의 에너지를 실로봇으로 측정한 사전등록 연구임. 엄밀하나 기여가 좁음</td></tr>
<tr><td>108</td><td><a href='https://arxiv.org/abs/2612.12609'>HU2NUT: Human-Aware Humanoid Navigation Over Uneven Terrain via Hierarchical Deep Reinforcement Learning</a></td><td>44</td><td>7</td><td>RL</td><td>계층 RL로 인간 인지 humanoid 내비게이션을 수행함. 응용 특화 증분임</td></tr>
<tr><td>109</td><td><a href='https://arxiv.org/abs/2612.13580'>FlashRUA: Fast and Safe Robot-Use Agents via Action--Stop Decoupling</a></td><td>44</td><td>7</td><td>Embodied AI</td><td>robot-use agent의 action과 stop을 분리해 속도와 안전을 확보함. 증분적임</td></tr>
<tr><td>110</td><td><a href='https://arxiv.org/abs/2612.12009'>Glance to Update, One Pass to Decide: Real-Time Vision-Language-Action Models for Autonomous Driving</a></td><td>44</td><td>6</td><td>VLA</td><td>주행 VLA의 latency를 Glance/Gaze로 줄임. efficient inference이나 주행 도메인이고 engineering 성격임</td></tr>
<tr><td>111</td><td><a href='https://arxiv.org/abs/2612.11790'>Scaling Quadruped World Models: A 120-Million-Parameter Predictive Model of the Unitree Go2</a></td><td>42</td><td>7</td><td>World Model</td><td>Go2 quadruped world model의 size와 exposure scaling law를 맞춤. 시뮬레이션 단순 scale 분석임</td></tr>
<tr><td>112</td><td><a href='https://arxiv.org/abs/2612.12066'>Fully On-Board: Real-Time Multimodal VLA Navigation on Embedded Hardware</a></td><td>42</td><td>7</td><td>VLA</td><td>VLA 내비게이션의 온보드 실시간 구동을 다룬 배포 위주 작업임</td></tr>
<tr><td>113</td><td><a href='https://arxiv.org/abs/2612.12180'>TAP3R: Temporal Annealing of Pacing for Recurrent 3D Reconstruction</a></td><td>42</td><td>5</td><td>3D Vision</td><td>streaming 3D 재구성의 recurrent 상태 갱신 개선임. 점진적 기여임</td></tr>
<tr><td>114</td><td><a href='https://arxiv.org/abs/2612.12052'>Implicit-Euler Value Iteration: Long-Horizon Planning via Stable Integration of the Bellman Residual Flow</a></td><td>42</td><td>4</td><td>RL</td><td>Value Iteration을 Bellman residual flow의 implicit Euler로 안정화해 long-horizon planning을 개선함. 이론적 아이디어이나 로봇 검증은 없음</td></tr>
<tr><td>115</td><td><a href='https://arxiv.org/abs/2612.12802'>Capturing Inter-Task Reinforcement Learning Dynamics for Adaptive Task-Sampling</a></td><td>42</td><td>4</td><td>RL</td><td>multi-task RL의 task 간 학습 동역학으로 adaptive sampling을 함. RL 일반 방법이며 로봇 직접 검증은 불확실함</td></tr>
<tr><td>116</td><td><a href='https://arxiv.org/abs/2612.12509'>VideoFS: Agentic Long-Form Video Understanding via File-System Workspaces</a></td><td>42</td><td>3</td><td>Video</td><td>파일시스템 workspace 기반 agentic 장시간 영상 이해임</td></tr>
<tr><td>117</td><td><a href='https://arxiv.org/abs/2612.12852'>Bigger Is Not Better: Inverse Scaling and Arbitration Failure in Counterfactual Visual Grounding</a></td><td>42</td><td>3</td><td>Multimodal</td><td>반사실 grounding의 inverse scaling 분석임. prior 의존 실패 진단 관점 있음</td></tr>
<tr><td>118</td><td><a href='https://arxiv.org/abs/2612.13131'>L4Re:Low-Rank Motion Fields for Pose-Free Reconstruction of Editable 4D Gaussian Assets</a></td><td>42</td><td>3</td><td>3D Vision</td><td>pose-free 편집 가능 4DGS 복원임</td></tr>
<tr><td>119</td><td><a href='https://arxiv.org/abs/2612.13403'>Identifiability of counterfactual physical responses under partial observation</a></td><td>42</td><td>3</td><td>Causal</td><td>부분 관측에서 물리 시스템 counterfactual 반응의 identifiability를 다룸. counterfactual 주제이나 이론 중심이고 로봇 아님</td></tr>
<tr><td>120</td><td><a href='https://arxiv.org/abs/2612.12272'>Demystifying Thinking With Images</a></td><td>42</td><td>2</td><td>Multimodal</td><td>Thinking With Images 요소를 분석함. 로봇 무관이나 분석 기여는 있음</td></tr>
<tr><td>121</td><td><a href='https://arxiv.org/abs/2612.12375'>ProxyPilot: Render-Aware Physical Adversarial Patches for Robot Policies</a></td><td>40</td><td>7</td><td>Robot Safety</td><td>로봇 policy에 대한 물리 adversarial patch임. 취약성 분석으로 의미 있으나 한정적임</td></tr>
<tr><td>122</td><td><a href='https://arxiv.org/abs/2612.12589'>RoboRAS: A Unified Calibration and Domain Randomization System for Zero-Shot Sim-to-Real</a></td><td>40</td><td>7</td><td>Sim-to-Real</td><td>calibration과 domain randomization 통합 시스템임. 엔지니어링 성격임</td></tr>
<tr><td>123</td><td><a href='https://arxiv.org/abs/2612.11969'>Personalized Adaptation of a Simulation-Learned Hip Exoskeleton Controller with Human-in-the-loop Optimization to Improve Gait Symmetry</a></td><td>40</td><td>6</td><td>Robotics</td><td>시뮬레이션 학습 외골격 controller를 human-in-the-loop로 개인화함. 응용 중심이고 manipulation 아님</td></tr>
<tr><td>124</td><td><a href='https://arxiv.org/abs/2612.13021'>Retrospection, Inspection and Prospection: Holistic Temporal Modeling for Vision-and-Language Navigation</a></td><td>40</td><td>6</td><td>VLN</td><td>VLN에서 과거·현재·미래 시간 모델링임. 증분적 모듈 성격임</td></tr>
<tr><td>125</td><td><a href='https://arxiv.org/abs/2612.13247'>Task-conditioned Generative Design of Robotic Hands with Simulation in the Loop</a></td><td>40</td><td>6</td><td>Design</td><td>MLLM으로 과제 조건 로봇 손을 생성 설계함. 응용 새로움 있으나 범위 한정임</td></tr>
<tr><td>126</td><td><a href='https://arxiv.org/abs/2612.11961'>Debugging Tools for Reward Misalignment</a></td><td>40</td><td>5</td><td>RL</td><td>reward 함수와 환경 코드를 보고 reward misspecification 가설을 내는 debugger를 제안함. RL 6개 환경에서 새 오류도 찾고 사람 평가도 있으나 로봇 과제 직접 검증은 없음</td></tr>
<tr><td>127</td><td><a href='https://arxiv.org/abs/2612.12801'>IGAS: Imagination-Guided Automated Attack Search for World Models</a></td><td>40</td><td>5</td><td>World Model</td><td>world model agent의 공격 대상을 정리하고 imagination으로 후보를 거르는 IGAS를 제안함. DMC·MetaWorld에서 기존 자동 탐색보다 공격 Utility가 24~26% 오름. world model 제어의 취약성 평가로 의미 있으나 공격 성능 개선 위주임</td></tr>
<tr><td>128</td><td><a href='https://arxiv.org/abs/2612.12120'>Lost in the Sauce of Clutter: An Overlooked Gap in Multi-Modal Object Detection</a></td><td>40</td><td>4</td><td>CV</td><td>clutter 속 물체 탐지 격차를 지적함. 로봇 grasp 인지와 관련되나 분석 위주임</td></tr>
<tr><td>129</td><td><a href='https://arxiv.org/abs/2612.13599'>EventPilot: Event Cameras for Dynamic Driving Reasoning and Planning</a></td><td>40</td><td>4</td><td>Autonomous Driving</td><td>event camera로 주행 reasoning과 planning을 수행함. 새 센서 활용이나 주행 도메인임</td></tr>
<tr><td>130</td><td><a href='https://arxiv.org/abs/2612.12341'>ARMem: Autoregressive Latent Memory for Streaming Video Generation</a></td><td>40</td><td>3</td><td>Video</td><td>스트리밍 영상 생성의 latent memory임</td></tr>
<tr><td>131</td><td><a href='https://arxiv.org/abs/2612.13322'>Legato-GS: Per-Event Supervision for Dynamic Gaussian Reconstruction</a></td><td>40</td><td>3</td><td>3D Vision</td><td>이벤트 기반 동적 GS 복원임</td></tr>
<tr><td>132</td><td><a href='https://arxiv.org/abs/2612.13053'>Temporal Causal Observability: Separating Persistent Causal State from Perceptual Access</a></td><td>40</td><td>3</td><td>LG</td><td>persistent causal state와 perceptual access를 분리하는 temporal causal 표현 학습임. partial observability에 관련되나 로봇 실험 없음</td></tr>
<tr><td>133</td><td><a href='https://arxiv.org/abs/2612.12987'>ForeAct: Training Autoregressive LLM Agents to Look Ahead, Not by Searching</a></td><td>40</td><td>2</td><td>NLP</td><td>next-token 학습의 action myopia를 미래 action sketch 예측 head로 줄이는 ForeAct임. test-time search 없이 macro 성공률을 8.6점 올리고 dead-end 진입을 9.7%에서 3.4%로 낮춤. 계획 없는 lookahead 학습 발상은 흥미로우나 도구 사용 agent 한정임</td></tr>
<tr><td>134</td><td><a href='https://arxiv.org/abs/2612.13437'>AgentBlackBox: Learning Counterfactual World Models for Debugging and Repairing Language Agents</a></td><td>38</td><td>3</td><td>NLP</td><td>실패한 language agent 실행을 replay로 검증한 counterfactual 감독으로 바꿔 world model을 학습함. 실패 진단·복구라는 주제는 맞으나 대상이 LLM agent라 로봇 연결은 간접적임</td></tr>
<tr><td>135</td><td><a href='https://arxiv.org/abs/2612.12221'>Time Flies: Preserving Temporal Information in Video LLMs at Ultra-Low Token Budgets</a></td><td>38</td><td>2</td><td>Video</td><td>Video-LLM 토큰 압축 시 시간 정보 보존임. incremental임</td></tr>
<tr><td>136</td><td><a href='https://arxiv.org/abs/2612.12962'>CAMEL: Capability-Aware Motif Self-Evolution for Video LLMs</a></td><td>38</td><td>2</td><td>Video</td><td>Video LLM 자기 개선 motif임</td></tr>
<tr><td>137</td><td><a href='https://arxiv.org/abs/2612.13678'>Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation</a></td><td>38</td><td>2</td><td>Video</td><td>visual program을 통일 어휘로 쓰는 제어 가능한 영상 생성임. 로봇 연결 약함</td></tr>
<tr><td>138</td><td><a href='https://arxiv.org/abs/2612.12979'>Observation-Guided Test-Time Refinement in Singularity Space</a></td><td>38</td><td>2</td><td>LG</td><td>representation singularity space에서 관측 기반 test-time refinement를 함. test-time optimization 관련이나 로봇 연결 약함</td></tr>
<tr><td>139</td><td><a href='https://arxiv.org/abs/2612.12425'>Visuo-Functional Semantic Anchors for Cross-Category Grasp Region Transfer between Construction Hand Tools</a></td><td>36</td><td>5</td><td>Grasping</td><td>공구 grasp 영역 전이를 semantic anchor로 수행함. 응용 특화임</td></tr>
<tr><td>140</td><td><a href='https://arxiv.org/abs/2612.12163'>When to Look Again: Learning Observation Boundaries for Efficient Computer-Use Agents</a></td><td>36</td><td>2</td><td>Multimodal</td><td>computer-use agent가 한 번의 관측으로 여러 조작을 묶어 실행하도록 observation boundary를 학습함. OSWorld 성공률을 48.2%에서 55.0%로 올리고 호출은 31% 줄임. action chunking과 닮은 발상이나 GUI 도메인임</td></tr>
<tr><td>141</td><td><a href='https://arxiv.org/abs/2612.13256'>A Randomized Framework for Validating Benchmark Contamination Claims</a></td><td>36</td><td>0</td><td>LG</td><td>두 모델 복사본에 벤치마크 항목을 무작위 배정해 오염의 인과 효과를 직접 추정하는 TRACE임. 노출이 정확도를 최대 18점 올리지만 저노출에서는 변화가 없음을 보이는 설계가 엄밀함. 로봇과는 무관함</td></tr>
<tr><td>142</td><td><a href='https://arxiv.org/abs/2612.11873'>A Survey of Expectation-Maximization Methods for Policy Optimization in Deep Reinforcement Learning</a></td><td>35</td><td>5</td><td>RL</td><td>policy optimization의 EM 방법 survey임. RL 배경지식에 유용하나 새 기여 없음</td></tr>
<tr><td>143</td><td><a href='https://arxiv.org/abs/2612.12676'>UniCon: Unified Constraint Set Learning for Parametric CAD Assembly</a></td><td>35</td><td>4</td><td>3D Vision</td><td>CAD 조립 제약 학습임. 조립 pose 추론과 약하게 연결됨</td></tr>
<tr><td>144</td><td><a href='https://arxiv.org/abs/2612.12016'>Acting on an Observational Log: Offline Reinforcement Learning Agents Cannot Identify What Their Actions Cause from the Log Alone</a></td><td>35</td><td>4</td><td>RL</td><td>offline RL 로그만으로는 행동의 인과 효과를 식별할 수 없음을 두 인과 모형 반례로 보임. causal 관점의 명확한 논증이나 알려진 confounding 결과의 재서술에 가깝고 실험이 없음</td></tr>
<tr><td>145</td><td><a href='https://arxiv.org/abs/2612.12526'>StreamMT-Bench: Benchmarking Multi-Turn Multimodal Dialogue over Long-Horizon Video Streams</a></td><td>35</td><td>3</td><td>Video</td><td>스트리밍 멀티턴 대화 benchmark임</td></tr>
<tr><td>146</td><td><a href='https://arxiv.org/abs/2612.12865'>Sparse Gradient Merging for Test-Time Adaptation of Vision-Language Models</a></td><td>35</td><td>2</td><td>Multimodal</td><td>VLM test-time adaptation 희소 gradient 병합임. test-time 관점이나 incremental임</td></tr>
<tr><td>147</td><td><a href='https://arxiv.org/abs/2612.13392'>Homework in the Wild: Revealing the Perception-Reasoning Imbalance in Multimodal Foundation Models</a></td><td>35</td><td>2</td><td>Multimodal</td><td>MLLM perception-reasoning 불균형 분석임</td></tr>
<tr><td>148</td><td><a href='https://arxiv.org/abs/2612.11940'>Mind the Floor: How Much of a Temporal Video Benchmark Needs No Video?</a></td><td>35</td><td>1</td><td>Video</td><td>temporal benchmark의 annotation 편향 분석임. 평가 방법론 통찰은 있으나 로봇 무관</td></tr>
<tr><td>149</td><td><a href='https://arxiv.org/abs/2612.12430'>Hybrid3D-RL: Hybrid-Space Reinforcement Learning for High-Fidelity 3D Generation</a></td><td>35</td><td>1</td><td>3D Vision</td><td>3D 생성 RL post-training임</td></tr>
<tr><td>150</td><td><a href='https://arxiv.org/abs/2612.13613'>VLA-HIL: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms</a></td><td>34</td><td>7</td><td>VLA</td><td>임베디드 VLA 하드웨어 인식 폐루프 평가임. 도구 성격임</td></tr>
<tr><td>151</td><td><a href='https://arxiv.org/abs/2612.13548'>Is the Source Code There, and Does It Run? Availability and Reproducibility in Robotics</a></td><td>34</td><td>6</td><td>Meta-Research</td><td>로봇 논문 코드 공개와 재현성을 대규모로 측정함. 재현성 관점은 의미 있으나 방법론이 아님</td></tr>
<tr><td>152</td><td><a href='https://arxiv.org/abs/2612.11844'>Coding2Anything</a></td><td>34</td><td>3</td><td>NLP</td><td>coding agent의 물리 제어 포함 확장 관점 글임. 근거가 얕음</td></tr>
<tr><td>153</td><td><a href='https://arxiv.org/abs/2612.13675'>OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents</a></td><td>34</td><td>3</td><td>RL</td><td>성공 궤적의 순서 있는 상태 변화를 보조 예측 목표로 써 agent RL을 보강하는 OSCP임. ALFWorld 84.6%로 GRPO보다 9.5퍼센트포인트 높고 별도 world model이 필요 없음. 텍스트 환경 한정이나 long-horizon 보조 감독 발상은 로봇 RL에 참고됨</td></tr>
<tr><td>154</td><td><a href='https://arxiv.org/abs/2612.13575'>Many Sites, Rich Gates: Scaling LLMs with Per-Layer N-gram Embeddings</a></td><td>33</td><td>0</td><td>NLP</td><td>n-gram 기반 per-layer 임베딩 테이블을 SSD에 두는 LLM 확장법임. 1B 모델 평균을 5.4점 올려 Engram보다 강하나 로봇과 무관함</td></tr>
<tr><td>155</td><td><a href='https://arxiv.org/abs/2612.13120'>vla-hip: Real-Time Vision-Language-Action Inference on an AMD APU with HIP Kernels and Reference-Gated Numerics</a></td><td>32</td><td>6</td><td>VLA</td><td>AMD APU용 VLA 추론 커널임. 엔지니어링임</td></tr>
<tr><td>156</td><td><a href='https://arxiv.org/abs/2612.12146'>Scalable Simulation of Humanoid Walking on Sand with Learned Contact</a></td><td>32</td><td>5</td><td>RL</td><td>모래 위 휴머노이드 보행용 학습 접촉 시뮬레이션임. 응용 특화임</td></tr>
<tr><td>157</td><td><a href='https://arxiv.org/abs/2612.13012'>Evaluating and Optimizing Scene Constraints in Video Generation</a></td><td>32</td><td>3</td><td>Video</td><td>text-to-video의 장면 제약 충실도를 재는 SceneBench와 training-free 명세 최적화 SceneAlign을 제안함. 5개 generator 평균을 0.616에서 0.737로 올리고 상태 전이·인과 결과 제약에서 이득이 큼. 일부 항목은 퇴보하고 로봇 직접 검증은 없음</td></tr>
<tr><td>158</td><td><a href='https://arxiv.org/abs/2612.11922'>Harmony without Uniformity: Towards Weight-Free Multi-Reward Reinforcement Learning</a></td><td>32</td><td>2</td><td>RL</td><td>가중치 없는 multi-reward RL 후처리 제안임. 일반 RL 관점은 있으나 생성모델 중심</td></tr>
<tr><td>159</td><td><a href='https://arxiv.org/abs/2612.13126'>V-Socrate: Socratic Multi-Agent Keyframe Selection for Long Video Understanding</a></td><td>32</td><td>2</td><td>Video</td><td>keyframe 선택 multi-agent임</td></tr>
<tr><td>160</td><td><a href='https://arxiv.org/abs/2612.13148'>Beyond Endpoint Error: Evaluating Event-Based Optical Flow by Driving Outcomes</a></td><td>32</td><td>2</td><td>CV</td><td>event optical flow를 주행 결과로 평가함</td></tr>
<tr><td>161</td><td><a href='https://arxiv.org/abs/2612.11854'>When the Loop Closes: Diagnosing and Repairing RLVR for Small Tool-Use Agents</a></td><td>32</td><td>2</td><td>RL</td><td>소형 tool-use agent의 RLVR 실패 진단과 수리임. RL 분석이나 로봇 아님</td></tr>
<tr><td>162</td><td><a href='https://arxiv.org/abs/2612.11947'>Programming Model Behavior with Metagradient-Optimized Data</a></td><td>32</td><td>1</td><td>LG</td><td>metagradient로 데이터를 최적화해 모델 행동을 프로그래밍함. 흥미로운 아이디어이나 로봇 무관함</td></tr>
<tr><td>163</td><td><a href='https://arxiv.org/abs/2612.13531'>The Block Boundary Curse: How Block Diffusion Language Models Bring Back the Reversal Curse</a></td><td>32</td><td>0</td><td>NLP</td><td>block diffusion LM에서 block 경계를 넘는 사실의 reversal curse가 되살아남을 보이고 FoldBlock fine-tuning으로 역방향 recall을 0.8%대에서 55% 이상으로 올림. 새 현상 발견이나 로봇과 무관함</td></tr>
<tr><td>164</td><td><a href='https://arxiv.org/abs/2612.13376'>A Non-Visual, Ego-Centric Predictive World Model for RoboCup Soccer Games</a></td><td>30</td><td>7</td><td>World Model</td><td>RoboCup 휴머노이드 축구용으로 이미지 없이 좌표만 쓰는 작은 predictive world model을 제안함. 온보드 실행 가능성은 실용적이나 예측 오차 1m 미만의 예비 실험뿐이고 비교 baseline이 없음</td></tr>
<tr><td>165</td><td><a href='https://arxiv.org/abs/2612.12269'>ParticleNavigation: Sampling-based Active Inference for Range-based Mobile Robot Navigation on a Prior Map</a></td><td>30</td><td>6</td><td>Navigation</td><td>active inference와 sampling 기반 내비게이션 프레임워크임. 영향 제한적임</td></tr>
<tr><td>166</td><td><a href='https://arxiv.org/abs/2612.12431'>Fast and Intersection-free Simulation by Minimal-Coordinate Preconditioning for Articulated Manipulation</a></td><td>30</td><td>5</td><td>Simulation</td><td>관절 조작용 빠른 교차 없는 시뮬레이션임. 도구 성격임</td></tr>
<tr><td>167</td><td><a href='https://arxiv.org/abs/2612.12264'>RfM: Zero-Shot Rigging from Video Diffusion Models</a></td><td>30</td><td>3</td><td>Video</td><td>비디오 diffusion prior로 zero-shot rigging함. 애니메이션 중심임</td></tr>
<tr><td>168</td><td><a href='https://arxiv.org/abs/2612.12298'>UpBeat: Learning to Move Without Looking Ahead for Streaming Co-Speech Motion Generation</a></td><td>30</td><td>3</td><td>Embodied AI</td><td>스트리밍 co-speech 제스처 생성임</td></tr>
<tr><td>169</td><td><a href='https://arxiv.org/abs/2612.12332'>Scene-Level Conformal Guarantees for Bird&#x27;s-Eye-View Object Detection with Per-Axis Uncertainty Scales</a></td><td>30</td><td>3</td><td>CV</td><td>BEV 검출의 conformal guarantee임. 안전성 측면 있으나 자율주행 한정임</td></tr>
<tr><td>170</td><td><a href='https://arxiv.org/abs/2612.11749'>OpenCDA-MARL: A Unified Benchmarking Framework for Cooperative Autonomous Intersection Management with Multi-Agent Reinforcement Learning</a></td><td>30</td><td>3</td><td>RL</td><td>교차로 협력 주행용 MARL benchmark 프레임워크임. 자율주행 시뮬레이션 도구 수준임</td></tr>
<tr><td>171</td><td><a href='https://arxiv.org/abs/2612.12125'>Beyond Pooled Corruption Scores: A Frozen-Support Audit for Offline Reinforcement Learning</a></td><td>30</td><td>3</td><td>RL</td><td>corruption에 강한 offline RL의 frozen-support 감사임. 평가 분석 위주임</td></tr>
<tr><td>172</td><td><a href='https://arxiv.org/abs/2612.13518'>OverDrive: Fast and Fresh Serving of Vision-Language Driving Programs on Camera Streams</a></td><td>30</td><td>3</td><td>Autonomous Driving</td><td>VLM 주행 program serving 효율화임. 시스템 최적화 성격임</td></tr>
<tr><td>173</td><td><a href='https://arxiv.org/abs/2612.13633'>Safe Deployment-Time Learning from Untrusted Users</a></td><td>30</td><td>3</td><td>Multimodal</td><td>배포 후 untrusted 사용자 label로 안전하게 학습함. 로봇 직접 검증은 없음</td></tr>
<tr><td>174</td><td><a href='https://arxiv.org/abs/2612.11787'>Governed Autonomous Nanoindentation on a Commercial Instrument with Large Language Model Agents</a></td><td>30</td><td>3</td><td>Embodied AI</td><td>LLM agent로 nanoindenter를 자율 운용함. 로봇 manipulation 아닌 실험실 자동화임</td></tr>
<tr><td>175</td><td><a href='https://arxiv.org/abs/2612.12136'>AGT: Amodal 4D Reconstruction from Obstructed Driving Videos</a></td><td>30</td><td>2</td><td>3D Vision</td><td>주행 영상 amodal 4DGS 복원임. 자율주행 시뮬레이션용임</td></tr>
<tr><td>176</td><td><a href='https://arxiv.org/abs/2612.12565'>Revisiting the Necessity of Serial Rubric Evaluation for Generative Video Reward Models</a></td><td>30</td><td>2</td><td>Video</td><td>video reward model 평가 방식 재고함</td></tr>
<tr><td>177</td><td><a href='https://arxiv.org/abs/2612.12571'>Query-Aware Layer Pruning for On-Device Video VLMs</a></td><td>30</td><td>2</td><td>Video</td><td>온디바이스 video VLM 레이어 가지치기임</td></tr>
<tr><td>178</td><td><a href='https://arxiv.org/abs/2612.13699'>TWMI-Bench: Benchmarking Active Visual Agents across Multiple Images</a></td><td>30</td><td>2</td><td>Multimodal</td><td>Think-with-Images 에이전트용 multi-image benchmark임. 로봇 연결 약함</td></tr>
<tr><td>179</td><td><a href='https://arxiv.org/abs/2612.12185'>Tokenized Neural Fields: Structured Representations of Continuous Signals</a></td><td>30</td><td>2</td><td>LG</td><td>token 집합으로 연속 신호를 표현하는 neural field임. representation 아이디어이나 로봇 연결 약함</td></tr>
<tr><td>180</td><td><a href='https://arxiv.org/abs/2612.12352'>CookLab: Benchmarking Multimodal Perception of Evolving Physical and Chemical Processes</a></td><td>30</td><td>2</td><td>Multimodal</td><td>물리/화학 과정 변화 인식 multimodal benchmark임. 로봇 직접 연결 약함</td></tr>
<tr><td>181</td><td><a href='https://arxiv.org/abs/2612.11982'>FlashMEM: Bridging Agent Memory and Efficient LLM Inference</a></td><td>30</td><td>2</td><td>NLP</td><td>LLM agent memory와 추론 효율 결합임. robot memory와는 거리 있음</td></tr>
<tr><td>182</td><td><a href='https://arxiv.org/abs/2612.12383'>Forth-and-Back: Experiential Learning for Self-Evolving Agents through Back-Propagated Failure Attribution</a></td><td>30</td><td>2</td><td>NLP</td><td>실패를 단계별로 역추적해 원인 skill을 고치고 실패 경험을 증류하는 Forth-and-Back임. WebArena·AppWorld에서 최대 10.3퍼센트포인트 오름. skill 수리 발상은 로봇 failure recovery와 통하나 웹 agent 한정임</td></tr>
<tr><td>183</td><td><a href='https://arxiv.org/abs/2612.12580'>Guarding Memory Validity: Learning Joint Schema and Content Maintenance for Trustworthy Self-Evolving Agents</a></td><td>30</td><td>2</td><td>NLP</td><td>agent 메모리의 schema와 versioned content를 함께 유지하는 SOMem과 SCOPO 학습을 제안함. 메모리 오염 문제는 robot memory와 통하나 장기 대화 벤치마크 위주이고 자료는 공개 예정임</td></tr>
<tr><td>184</td><td><a href='https://arxiv.org/abs/2612.12854'>ProSPECT: Progress-State Consistency for Task Progress Tracking and Error Propagation Control in LLM Agents</a></td><td>30</td><td>2</td><td>NLP</td><td>agent 행동이 과제 진행을 실제로 앞당기는지 외부 상태와 대조하는 ProSPECT임. 오류 전파 제어와 지역 피드백은 failure recovery와 통하나 WebShop 등 LLM agent 한정임</td></tr>
<tr><td>185</td><td><a href='https://arxiv.org/abs/2612.11920'>Remember, but Drop the Clocks: Training-Free Denoising Residuals for Multimodal Diffusion Language Models</a></td><td>30</td><td>1</td><td>Multimodal</td><td>diffusion LM의 training-free 추론 개선임. 로봇과 무관</td></tr>
<tr><td>186</td><td><a href='https://arxiv.org/abs/2612.12505'>OmniVol: Cross-Modal Budget Allocation for Omni-LLMs</a></td><td>30</td><td>1</td><td>Multimodal</td><td>Omni-LLM 키프레임 예산 배분임</td></tr>
<tr><td>187</td><td><a href='https://arxiv.org/abs/2612.13259'>Weight Space Reasoning: Reading and Writing Weights of Computer Vision Models</a></td><td>30</td><td>1</td><td>LG</td><td>weight space 추론임. 로봇 무관</td></tr>
<tr><td>188</td><td><a href='https://arxiv.org/abs/2612.11727'>The Statistical Complexity of Selective State-Space Models</a></td><td>30</td><td>1</td><td>LG</td><td>selective SSM의 통계적 복잡도 이론임. 로봇 무관한 순수 이론임</td></tr>
<tr><td>189</td><td><a href='https://arxiv.org/abs/2612.12553'>Match While Alive: A Survival View of On-Policy Trajectory Distillation</a></td><td>30</td><td>1</td><td>LG</td><td>on-policy distillation을 survival 관점으로 분석함. 로봇 연결 약함</td></tr>
<tr><td>190</td><td><a href='https://arxiv.org/abs/2612.13552'>Training Language Models to Orchestrate Their Own Exploration</a></td><td>30</td><td>1</td><td>NLP</td><td>LLM이 스스로 탐색을 orchestrate하도록 학습함. 로봇 연결 약함</td></tr>
<tr><td>191</td><td><a href='https://arxiv.org/abs/2612.13634'>Noise Schedule Tuning for Flow Matching</a></td><td>30</td><td>1</td><td>Generative</td><td>flow matching noise schedule 튜닝임. 생성 모델이나 incremental함</td></tr>
<tr><td>192</td><td><a href='https://arxiv.org/abs/2612.13423'>Sample Frequencies Are Not Probabilities: Label-Free Thresholds for Set-Valued Self-Consistency</a></td><td>30</td><td>1</td><td>NLP</td><td>집합형 출력 self-consistency에서 최적 threshold가 1/2보다 낮은 이유를 sampling sharpness로 설명하고 label 없는 규칙을 제안함. test-time 집계 관점의 분석이 탄탄하나 로봇 연결은 약함</td></tr>
<tr><td>193</td><td><a href='https://arxiv.org/abs/2612.13589'>Not All Errors Are Final: Hallucination Mitigation as Trajectory Search in Diffusion Language Models</a></td><td>30</td><td>1</td><td>NLP</td><td>diffusion LM의 denoising 경로를 탐색해 hallucination을 줄이는 ReTrace임. 늦게 드러나는 오류 신호를 초기 개입에 쓰는 test-time search 발상은 흥미로우나 절대 정확도가 9%대로 낮음</td></tr>
<tr><td>194</td><td><a href='https://arxiv.org/abs/2612.13312'>Mathematics as a Search Space: Discovering Algorithms for Visual Token Reduction</a></td><td>30</td><td>1</td><td>Multimodal</td><td>수학 공식과 도구를 분리한 탐색 공간으로 LLM이 visual token 선택 규칙을 찾는 AI-Math-AI임. 5% token 예산에서 최강 baseline보다 최대 11.1퍼센트포인트 높고 모델 간 전이도 되나 VLM token 가지치기 한정임</td></tr>
<tr><td>195</td><td><a href='https://arxiv.org/abs/2612.12243'>MotionAlign: Motion-Guided Spatial Alignment for Human--Robot Calibration</a></td><td>28</td><td>5</td><td>Perception</td><td>사람-로봇 공간 정렬 calibration 방법임. 응용 중심임</td></tr>
<tr><td>196</td><td><a href='https://arxiv.org/abs/2612.12499'>Training-Free Open World Object Detection</a></td><td>28</td><td>3</td><td>CV</td><td>training-free open world 검출임</td></tr>
<tr><td>197</td><td><a href='https://arxiv.org/abs/2612.12582'>HarnessNet: From Engineered Harnesses to Unified Neural Feedback Control</a></td><td>28</td><td>2</td><td>NLP</td><td>LLM agent harness를 neural feedback control로 통일함. 제어 관점이나 로봇 아님</td></tr>
<tr><td>198</td><td><a href='https://arxiv.org/abs/2612.12824'>Interruption Is Negative Help: A Saved-Effort Currency for Proactive Personalized Assistance</a></td><td>28</td><td>2</td><td>LLM</td><td>proactive 개인 비서의 saved-effort 지표 제안임. HRI와 거리 있고 로봇 아님</td></tr>
<tr><td>199</td><td><a href='https://arxiv.org/abs/2612.11792'>Seeing Is Not Using: Revisiting Visually Grounded Reasoning in Multimodal Reasoning Models</a></td><td>28</td><td>2</td><td>Multimodal</td><td>시각 근거 추론이 실제로 쓰이는지 재검토함. 로봇과 거리 있으나 분석은 유익함</td></tr>
<tr><td>200</td><td><a href='https://arxiv.org/abs/2612.12306'>Seeing the Conflict, Choosing Wrong: Diagnosing Explicit Reasoning Under Multimodal Knowledge Conflict</a></td><td>28</td><td>2</td><td>Multimodal</td><td>시각·텍스트·사전지식 간 충돌을 모두 다루는 KC-Triad와 attention 재가중 TCRR을 제안함. 12개 설정 중 11개에서 개선하나 평균 4~7점 수준임</td></tr>
<tr><td>201</td><td><a href='https://arxiv.org/abs/2612.12514'>Beyond Correctness: Learning from Evolving Analyses for Multi-Agent Failure Attribution</a></td><td>28</td><td>2</td><td>NLP</td><td>다중 agent 실패 귀책을 분석 진화 과정에서 배우는 LEAF임. 실패 진단 주제와 맞으나 개선이 1.5~7.3퍼센트포인트이고 LLM agent 한정임</td></tr>
<tr><td>202</td><td><a href='https://arxiv.org/abs/2612.11739'>Causal Discovery under Endogenous Contexts:Predictable Ancestor Errors and Reweighting Limits</a></td><td>28</td><td>1</td><td>LG</td><td>내생적 context 하 causal discovery 이론임. causal 주제이나 로봇과 거리 있음</td></tr>
<tr><td>203</td><td><a href='https://arxiv.org/abs/2612.13190'>Unlocking Global Latent Workspaces at Scale for Naturalistic Multimodal Datasets</a></td><td>28</td><td>1</td><td>Multimodal</td><td>frozen specialist들을 공유 latent로 잇는 Global Latent Workspace를 ImageNet 규모로 검증함. 분류·생성·캡션 모두 경쟁력이 있으나 기존 구조의 확장 평가임</td></tr>
<tr><td>204</td><td><a href='https://arxiv.org/abs/2612.11735'>Newer Is Not Always Better: The Joint Role of AdamW Moment Histories</a></td><td>28</td><td>0</td><td>LG</td><td>AdamW moment 이력의 비대칭성 분석임. 로봇 무관함</td></tr>
<tr><td>205</td><td><a href='https://arxiv.org/abs/2612.12169'>Content Clipping: Stabilizing Language-Model Training at the Data Source</a></td><td>28</td><td>0</td><td>NLP</td><td>gradient-norm 급등을 단서로 불량 학습 데이터를 찾아 다시 쓰거나 거르는 content clipping임. SFT·RL 안정화와 AIME 22.6% 향상을 보이나 로봇과 무관함</td></tr>
<tr><td>206</td><td><a href='https://arxiv.org/abs/2612.12367'>MaxSail: Navigating the Sea of Web Information with Agentic Search</a></td><td>28</td><td>0</td><td>NLP</td><td>검색 agent MaxSail이 BrowseComp 86.9%를 달성함. 데이터 구성과 VeriMax 검증 기반 탐색이 강한 결과를 내나 웹 검색 agent 엔지니어링이고 로봇과 무관함</td></tr>
<tr><td>207</td><td><a href='https://arxiv.org/abs/2612.12491'>Shortening Reasoning Traces in Quantized Models via Risk-Adaptive Probe Scheduling</a></td><td>28</td><td>0</td><td>NLP</td><td>양자화 모델에서 위험 적응형 probe 간격으로 추론을 일찍 끊는 RAPS임. 토큰 비용 50.8% 절감과 정확도 14.61퍼센트포인트 개선으로 추론 효율에 실용적이나 LLM 한정임</td></tr>
<tr><td>208</td><td><a href='https://arxiv.org/abs/2612.13196'>Discovering Circuits by Factorizing Weight-Activation Products</a></td><td>28</td><td>0</td><td>LG</td><td>weight-activation 곱을 NMF로 분해해 회로를 찾는 Backward Factor Tracing임. gradient 없이 회로를 얻고 pruning으로 검증하나 작은 모델 위주이고 로봇과 무관함</td></tr>
<tr><td>209</td><td><a href='https://arxiv.org/abs/2612.13325'>What exact recall costs, and what it misses</a></td><td>28</td><td>0</td><td>LG</td><td>far-context 이득이 정확한 반복 recall이 아니라 head당 소수 key에서 온다고 보이고 Lean으로 forgetting 하한을 증명함. 효율적 attention 설계에 시사점이 있으나 측정 모델이 작고 로봇과 무관함</td></tr>
<tr><td>210</td><td><a href='https://arxiv.org/abs/2612.12493'>Recoverable Context Compression for Long-Horizon LLM Agents</a></td><td>26</td><td>2</td><td>NLP</td><td>제거한 관측을 포인터로 복원 가능하게 두는 Context Bookmarking임. 장기 agent 메모리에 유용하나 training-free 엔지니어링이고 LLM agent 한정임</td></tr>
<tr><td>211</td><td><a href='https://arxiv.org/abs/2612.12725'>What Makes an Agent Skill Effective?</a></td><td>26</td><td>1</td><td>NLP</td><td>agent skill 문서의 구성 요소를 leave-one-out으로 뺀 1,728회 통제 실험임. skill이 SWE-bench 해결률을 30.6%에서 88.9%로 올리나 절차 문서의 효과 분석이고 로봇과는 간접적임</td></tr>
<tr><td>212</td><td><a href='https://arxiv.org/abs/2612.12902'>When Solver Progress Outruns Selection in Self-Evolving Agents</a></td><td>26</td><td>1</td><td>NLP</td><td>self-evolving agent에서 solver가 앞서도 선택이 못 따라가는 Verification Plateau를 보이고 RVD로 4~5점 올림. 현상 규명은 의미 있으나 AppWorld·코드 과제 한정임</td></tr>
<tr><td>213</td><td><a href='https://arxiv.org/abs/2612.12170'>BLADE: Block-Level Adaptive Mask Discovery with Error Compensation</a></td><td>26</td><td>0</td><td>LG</td><td>N:M 희소 mask를 block 단위로 풀어 MaskLLM 수준을 GPU 메모리 26배 적게 달성하는 BLADE임. 효율적 추론에 쓸모 있으나 LLM 압축에 한정됨</td></tr>
<tr><td>214</td><td><a href='https://arxiv.org/abs/2612.13060'>Grounded, Automated, and Explainable: A Neurosymbolic Framework for Robot Affordance Reasoning</a></td><td>25</td><td>7</td><td>Embodied AI</td><td>로봇 하드웨어 설명을 지식 그래프로 만들고 affordance를 ontology로 추론해 설명까지 만드는 neurosymbolic 틀임. 로봇 주제이나 기존 기여를 묶은 종합이고 정량 실험이 보이지 않음</td></tr>
<tr><td>215</td><td><a href='https://arxiv.org/abs/2612.12418'>LeDet: Low-Latency Event-Wise Detection of Small Objects</a></td><td>25</td><td>3</td><td>CV</td><td>이벤트 카메라 소형 물체 저지연 검출임</td></tr>
<tr><td>216</td><td><a href='https://arxiv.org/abs/2612.12930'>VectorReLoc: Reliable Vectorized SD Map Visual Re-localization with Contrastive Feature Alignment</a></td><td>25</td><td>3</td><td>Navigation</td><td>SD 지도 재측위임. 자율주행 한정임</td></tr>
<tr><td>217</td><td><a href='https://arxiv.org/abs/2612.13455'>ALiBi-Bench: Activity-Linked Inter-location Benchmark for Compositional Geo-Temporal Grounding in Urban Scenes</a></td><td>25</td><td>2</td><td>Video</td><td>도시 영상 geo-temporal grounding benchmark임</td></tr>
<tr><td>218</td><td><a href='https://arxiv.org/abs/2612.13637'>FORGE-Bench: Factory-Oriented Reasoning and Generation Evaluation for Industrial Video Generation</a></td><td>25</td><td>2</td><td>Video</td><td>산업 현장 영상 생성 benchmark임. 로봇 직접 연결 약하고 benchmark 위주임</td></tr>
<tr><td>219</td><td><a href='https://arxiv.org/abs/2612.12155'>The Algonauts Project 2027 Challenge: How the Human Brain Makes Sense of Video Games</a></td><td>25</td><td>2</td><td>LG</td><td>비디오 게임 중 뇌 활동 예측 챌린지임. perception-action 연결이나 로봇 아님</td></tr>
<tr><td>220</td><td><a href='https://arxiv.org/abs/2612.12357'>One Agent, Many Teams: Learning Pokémon VGC Doubles from Human Replays</a></td><td>25</td><td>2</td><td>RL</td><td>Pokémon VGC 더블 배틀에서 인간 replay behavior cloning 후 PPO로 다팀 policy를 학습함. 어느 단계가 팀별 성능을 좌우하는지 분석하나 게임 환경이고 비교가 scripted 상대 위주임</td></tr>
<tr><td>221</td><td><a href='https://arxiv.org/abs/2612.11769'>SARCache: Controlling Forecast Age in Diffusion Transformers</a></td><td>25</td><td>1</td><td>Generative</td><td>DiT 캐싱 개선의 incremental 가속 기법임</td></tr>
<tr><td>222</td><td><a href='https://arxiv.org/abs/2612.12662'>Vibrics: Evaluating, Diagnosing, and Refining Video Generation Pipelines</a></td><td>25</td><td>1</td><td>Video</td><td>영상 생성 pipeline 평가임</td></tr>
<tr><td>223</td><td><a href='https://arxiv.org/abs/2612.13047'>Agentic Text-Guided Object Counting and Detection</a></td><td>25</td><td>1</td><td>CV</td><td>agentic 카운팅임</td></tr>
<tr><td>224</td><td><a href='https://arxiv.org/abs/2612.13282'>Rotate to Merge: Uncovering and Resolving Subspace Conflicts in Model Merging</a></td><td>25</td><td>1</td><td>LG</td><td>model merging 부분공간 충돌 해결임</td></tr>
<tr><td>225</td><td><a href='https://arxiv.org/abs/2612.13428'>Improving Hybrid Attention for Efficient Autoregressive Video Generation</a></td><td>25</td><td>1</td><td>Video</td><td>autoregressive 영상 hybrid attention임</td></tr>
<tr><td>226</td><td><a href='https://arxiv.org/abs/2612.11737'>Geometric Deformation Does Not Imply Task-Relevant Information Degradation in Neural Representations</a></td><td>25</td><td>1</td><td>LG</td><td>표현 기하 변화와 정보 손실이 별개임을 형식화함. 로봇 무관한 이론임</td></tr>
<tr><td>227</td><td><a href='https://arxiv.org/abs/2612.12325'>Inferential Theory of Learning as a Framework for Test-Time Computation in Foundation Models</a></td><td>25</td><td>1</td><td>LG</td><td>test-time computation을 inferential theory로 설명함. 이론적 틀이나 실증 약하고 로봇 무관함</td></tr>
<tr><td>228</td><td><a href='https://arxiv.org/abs/2612.12011'>Hierarchical Capability Diagnosis: Threshold-Free Diagnosis of Multimodal LLMs from a Single Image</a></td><td>25</td><td>1</td><td>Multimodal</td><td>이미지 하나로 MLLM이 안정적으로 답하는 능력을 reward 구간별로 탐색하는 HCD와 RIVS 지표를 제안함. 진단 문제 정의는 새로우나 로봇 과제와 거리가 있음</td></tr>
<tr><td>229</td><td><a href='https://arxiv.org/abs/2612.11732'>ResRound: Improving Native NVFP4 Training via Sparse Activation Residuals and Activation-Aware Weight Rounding</a></td><td>25</td><td>0</td><td>LG</td><td>NVFP4 학습 개선 기법임. 효율 학습이나 로봇 무관하고 incremental함</td></tr>
<tr><td>230</td><td><a href='https://arxiv.org/abs/2612.11878'>PRQ: Vector Quantization with Pseudo-Random Implicit Codebooks</a></td><td>25</td><td>0</td><td>LG</td><td>pseudo-random codebook VQ로 LLM 압축함. 효율 추론이나 로봇 무관함</td></tr>
<tr><td>231</td><td><a href='https://arxiv.org/abs/2612.12889'>Depth Is Not Enough: Compositional Generalization in Looped Transformers</a></td><td>25</td><td>0</td><td>LG</td><td>looped transformer 조합 일반화 분석임. 로봇 무관함</td></tr>
<tr><td>232</td><td><a href='https://arxiv.org/abs/2612.13544'>Recovery, Transfer and Forgetting with On-Policy Distillation</a></td><td>25</td><td>0</td><td>NLP</td><td>on-policy distillation의 recovery, transfer, forgetting 분석임. 로봇 무관함</td></tr>
<tr><td>233</td><td><a href='https://arxiv.org/abs/2612.12390'>Efficient 3D Human Mesh Recovery via Shortcut Score-Guided Diffusion</a></td><td>24</td><td>2</td><td>3D Vision</td><td>step-size 조건 denoiser로 ScoreHMR 정제 시간을 50ms에서 2.5ms로 줄임. 오차는 51.1에서 51.4mm로 거의 같으나 distillation형 가속이고 인체 mesh 한정임</td></tr>
<tr><td>234</td><td><a href='https://arxiv.org/abs/2612.12233'>Stress-Testing Plato&#x27;s Key Across Training Corpora</a></td><td>24</td><td>0</td><td>NLP</td><td>Plato&#x27;s Key 가설을 영어·한국어 모델 사이 affine 전이로 시험해 언어가 달라도 전이됨을 보임. 소규모 4개 모델 분석이고 영어쌍보다 약해 결론이 제한적임</td></tr>
<tr><td>235</td><td><a href='https://arxiv.org/abs/2612.12373'>Uncertainty Quantification is a Means, Not an End: Evaluating and Enhancing Intervention Utility in Large Language Models</a></td><td>24</td><td>0</td><td>NLP</td><td>LLM 불확실성 추정을 탐지 정확도가 아니라 개입 후 순이득으로 평가해야 한다고 주장함. 위험 진단 모듈로 net gain을 12.6점 올리나 로봇과 무관함</td></tr>
<tr><td>236</td><td><a href='https://arxiv.org/abs/2612.12665'>ProcessLID: Step-wise Internal Reward in LLM Reasoning via Local Intrinsic Dimension</a></td><td>24</td><td>0</td><td>NLP</td><td>local intrinsic dimension으로 수학 추론의 단계별 정답 신호를 training-free로 얻는 ProcessLID임. 내부 표현 기반 process reward 발상은 참신하나 수학 추론 한정임</td></tr>
<tr><td>237</td><td><a href='https://arxiv.org/abs/2612.12106'>FireNav: A Physics-Grounded Benchmark for Cooperative Multi-Agent Navigation in Dynamic Indoor Fire Environments</a></td><td>22</td><td>5</td><td>Navigation</td><td>화재 환경 다중 에이전트 내비게이션 benchmark임</td></tr>
<tr><td>238</td><td><a href='https://arxiv.org/abs/2612.12970'>PokeVIO: 1-bit Deep Patch-based Fully Differentiable Visual-Inertial Odometry</a></td><td>22</td><td>5</td><td>SLAM</td><td>1-bit 신경망 VIO임. 효율성 중심임</td></tr>
<tr><td>239</td><td><a href='https://arxiv.org/abs/2612.12560'>MARCO: Mission-Aware Runtime Conflict Resolution for Task-Dependent Multi-Robot Systems</a></td><td>22</td><td>4</td><td>Multi-Robot</td><td>다중 로봇 충돌 해결 방법임. 한정된 응용임</td></tr>
<tr><td>240</td><td><a href='https://arxiv.org/abs/2612.13533'>AERIS-SLAM: Active-Emitter Robust Infrared Structural SLAM for Extreme Low-Light Scenes</a></td><td>22</td><td>4</td><td>SLAM</td><td>능동 적외선 SLAM임. 센서 특화임</td></tr>
<tr><td>241</td><td><a href='https://arxiv.org/abs/2612.13074'>Detection of Moving Objects via an Event-based Camera and a Fast Steering Mirror</a></td><td>22</td><td>3</td><td>CV</td><td>이벤트 카메라 움직임 검출임</td></tr>
<tr><td>242</td><td><a href='https://arxiv.org/abs/2612.13082'>OpticsLab: Can LLM Agents Run Laboratory Experiments?</a></td><td>22</td><td>2</td><td>Embodied AI</td><td>광학 실험대를 시뮬레이션해 LLM agent가 실험을 수행하는지 보는 OpticsLab임. 장비 오차·drift를 넣은 물리 기반 평가는 신선하나 최고 모델도 과제 절반 수준이고 로봇 조작은 없음</td></tr>
<tr><td>243</td><td><a href='https://arxiv.org/abs/2612.12140'>Defocus-Informed Monocular Metric Depth Estimation with a Large-Scale Light-Field Dataset</a></td><td>22</td><td>1</td><td>CV</td><td>defocus 기반 단안 depth 데이터셋임</td></tr>
<tr><td>244</td><td><a href='https://arxiv.org/abs/2612.12569'>Toward Accurate and Generalized Multi-View 3D Object Removal with Diffusion</a></td><td>22</td><td>1</td><td>3D Vision</td><td>멀티뷰 3D 객체 제거임</td></tr>
<tr><td>245</td><td><a href='https://arxiv.org/abs/2612.13066'>Agentic Search for Deployment-Specific Configuration of Promptable Detectors</a></td><td>22</td><td>1</td><td>CV</td><td>detector 설정 agentic 탐색임</td></tr>
<tr><td>246</td><td><a href='https://arxiv.org/abs/2612.13564'>Finding Changes on Earth: Open-Vocabulary Change Localization in Earth Observation</a></td><td>22</td><td>1</td><td>CV</td><td>위성영상 open-vocabulary change localization 문제 정의임. 로봇 무관함</td></tr>
<tr><td>247</td><td><a href='https://arxiv.org/abs/2612.13625'>FOVIS: FOveated VISion for Ultra-High-Resolution Remote Sensing Reasoning</a></td><td>22</td><td>1</td><td>Multimodal</td><td>초고해상도 원격탐사 reasoning용 foveated vision임. 로봇 무관함</td></tr>
<tr><td>248</td><td><a href='https://arxiv.org/abs/2612.11777'>Partial backpropagation for efficient neural network training and adaptation</a></td><td>22</td><td>1</td><td>LG</td><td>부분 backpropagation으로 학습 비용을 줄임. 효율 기법이나 로봇 연결 약함</td></tr>
<tr><td>249</td><td><a href='https://arxiv.org/abs/2612.12111'>Uncertainty or Learned Correlation? Training-Specific Feature Associations Shape Predicted Uncertainty</a></td><td>22</td><td>1</td><td>LG</td><td>불확실성 추정이 학습 상관을 반영함을 보임. 분석이나 로봇 연결 약함</td></tr>
<tr><td>250</td><td><a href='https://arxiv.org/abs/2612.12299'>Robustness in Foundation Models</a></td><td>22</td><td>1</td><td>Multimodal</td><td>foundation model 강건성 survey임. 로봇 연결 약함</td></tr>
<tr><td>251</td><td><a href='https://arxiv.org/abs/2612.13272'>Why Edits Erase Untouched Facts: Capacity Separation in Delta-Rule Memory</a></td><td>22</td><td>1</td><td>LG</td><td>delta-rule memory의 용량 분리 이론임. memory 아이디어이나 로봇 무관함</td></tr>
<tr><td>252</td><td><a href='https://arxiv.org/abs/2612.13356'>Self-Attention Dynamics in Transformers: An overview from a dynamical systems perspective</a></td><td>22</td><td>1</td><td>LG</td><td>transformer attention 동역학 overview임. 제어 관점 tutorial이며 새 기여 없음</td></tr>
<tr><td>253</td><td><a href='https://arxiv.org/abs/2612.12618'>Same Text, Different Bindings: Relational Memory in Contextualized KV States</a></td><td>22</td><td>1</td><td>NLP</td><td>KV 상태에 관계 memory가 남는지 분석함. 로봇과 거의 무관함</td></tr>
<tr><td>254</td><td><a href='https://arxiv.org/abs/2612.13341'>EvoSkillQA: Failure-Driven, Regression-Gated Evolution of Web Question Answering Skill Libraries</a></td><td>22</td><td>1</td><td>NLP</td><td>실패 기반 skill 라이브러리 진화 구조는 로봇 skill과 유사하나 웹 QA에 한정됨</td></tr>
<tr><td>255</td><td><a href='https://arxiv.org/abs/2612.12108'>A Write-Path Reconciliation Leak in Shared Agent Memory</a></td><td>22</td><td>1</td><td>NLP</td><td>공유 agent 메모리에서 write 경로 reconcile 단계가 타 사용자 값을 유출함을 Mem0에서 재현함. 메모리 보안의 구체적 취약점이나 로봇 memory와는 거리가 있음</td></tr>
<tr><td>256</td><td><a href='https://arxiv.org/abs/2612.12408'>IB-Mixer: Information Bottleneck Guided Model Composition for Text-Driven Human Interaction Motion Generation</a></td><td>22</td><td>1</td><td>CV</td><td>개인 motion과 상호작용 motion diffusion을 information bottleneck으로 섞는 IB-Mixer임. 모호한 상호작용 caption에서 정렬이 오르나 InterHuman 한정이고 module 추가 수준임</td></tr>
<tr><td>257</td><td><a href='https://arxiv.org/abs/2612.12533'>AnyTool-Agent: API-Guided Tool Use for Data-Scarce Ecosystems via Execution-Grounded Policy Optimization</a></td><td>22</td><td>1</td><td>NLP</td><td>API 명세에서 과제를 합성하고 실행 근거 reward로 GRPO를 보정하는 AnyTool-Agent임. avg@4가 2.5~7.4퍼센트포인트 오르나 AppWorld 도구 사용에 한정됨</td></tr>
<tr><td>258</td><td><a href='https://arxiv.org/abs/2612.12713'>Advances in Neural Optimal Transport</a></td><td>22</td><td>1</td><td>Generative</td><td>neural optimal transport의 Monge gap·GENOT·Gromov-Monge gap을 묶은 박사 논문임. flow matching 기반 coupling 등 이론은 탄탄하나 기존 발표 결과의 종합이고 로봇 연결이 약함</td></tr>
<tr><td>259</td><td><a href='https://arxiv.org/abs/2612.12113'>Spectral Tracing for Fast Diffusion</a></td><td>22</td><td>0</td><td>Generative</td><td>diffusion 가속 기법의 incremental 개선임</td></tr>
<tr><td>260</td><td><a href='https://arxiv.org/abs/2612.12698'>OctGrow: Efficient 3D Generation via Sparse Octree Growth</a></td><td>22</td><td>0</td><td>3D Vision</td><td>3D 생성 효율화임</td></tr>
<tr><td>261</td><td><a href='https://arxiv.org/abs/2612.13017'>Trajectory-Aware Precision Scheduling for FP4 Attention in Video Diffusion Transformers</a></td><td>22</td><td>0</td><td>Generative</td><td>FP4 attention 정밀도 스케줄링임</td></tr>
<tr><td>262</td><td><a href='https://arxiv.org/abs/2612.11879'>Task Vector Reuse Along Pre-Training Trajectories: Predicting and Accelerating Post-Training Evaluation</a></td><td>22</td><td>0</td><td>LG</td><td>pre-training checkpoint의 task vector 재사용으로 평가를 가속함. 로봇 무관함</td></tr>
<tr><td>263</td><td><a href='https://arxiv.org/abs/2612.12003'>Laminar: Querying Biology at Any Scale with Tissue Embedding Fields</a></td><td>22</td><td>0</td><td>LG</td><td>transcript마다 임베딩을 두고 질의 시점에 영역 크기를 고르는 tissue embedding field임. 22B transcript 사전학습과 7개 전이 과제 성과는 강하나 생물 도메인이라 로봇과 무관함</td></tr>
<tr><td>264</td><td><a href='https://arxiv.org/abs/2612.12308'>Benchmarks as Measurement Instruments: Quantifying Signal and Noise for More Efficient AI Evaluations Under Distribution Shift</a></td><td>22</td><td>0</td><td>LG</td><td>Generalizability Theory로 127개 벤치마크의 신뢰도를 분해하고 항목 선택기를 제안함. 평가 방법론으로 탄탄하나 로봇과 무관함</td></tr>
<tr><td>265</td><td><a href='https://arxiv.org/abs/2612.12681'>LatentShield: Composable Latent Multi-Agent Systems with Decision-Boundary Monitoring</a></td><td>22</td><td>0</td><td>NLP</td><td>latent 통신 multi-agent의 결정 경계에서 위험을 읽는 LatentShield임. Qwen3-4B 실패율 36.2% 감소를 보이나 LLM 안전 모니터링 한정임</td></tr>
<tr><td>266</td><td><a href='https://arxiv.org/abs/2612.12957'>Quantization Scientist: Agent-Driven Discovery of Optimized Quantization Recipes for LLM Serving</a></td><td>22</td><td>0</td><td>NLP</td><td>agent가 GPU별 양자화 recipe와 커널을 함께 찾는 QScientist임. 1.2배 속도 이득을 보이나 LLM serving 최적화 한정임</td></tr>
<tr><td>267</td><td><a href='https://arxiv.org/abs/2612.12536'>CLORB: Augmenting ORB with Self-Generated Global Context</a></td><td>20</td><td>3</td><td>3D Vision</td><td>ORB 특징 보강임. incremental임</td></tr>
<tr><td>268</td><td><a href='https://arxiv.org/abs/2612.13257'>BATPriors: Learning Behavior-Aware Trajectory Priors for End-to-End Autonomous Driving</a></td><td>20</td><td>2</td><td>Autonomous Driving</td><td>주행 궤적 prior 학습임. 로봇 학습과 거리 있음</td></tr>
<tr><td>269</td><td><a href='https://arxiv.org/abs/2612.13684'>AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent</a></td><td>20</td><td>2</td><td>Multimodal</td><td>오픈소스 full-duplex 음성 agent와 55.8k시간 데이터셋을 공개함. 음성 상호작용 인프라로 쓸모는 있으나 로봇 제어와는 거리가 있음</td></tr>
<tr><td>270</td><td><a href='https://arxiv.org/abs/2612.11880'>EdenLive: Real-Time Generative Rendering from Any Visual Reference</a></td><td>20</td><td>1</td><td>Video</td><td>실시간 생성 렌더러임. 시뮬레이션 렌더링 활용 여지는 약함</td></tr>
<tr><td>271</td><td><a href='https://arxiv.org/abs/2612.12018'>Plan2Stream: Real-Time Long Audio-Video Generation with Continuous Planning</a></td><td>20</td><td>1</td><td>Video</td><td>장시간 audio-video 생성 스트리밍임</td></tr>
<tr><td>272</td><td><a href='https://arxiv.org/abs/2612.12513'>Don&#x27;t Lose It, Reuse It: Your ViT Is Secretly a Zero-Shot Visual Anomaly Detector</a></td><td>20</td><td>1</td><td>CV</td><td>ViT 재활용 zero-shot 이상 탐지임</td></tr>
<tr><td>273</td><td><a href='https://arxiv.org/abs/2612.12775'>SDForcer: Cell-Local Surface-Distance Forcing for O-Voxel Shape Autoencoding</a></td><td>20</td><td>1</td><td>3D Vision</td><td>3D shape autoencoder임</td></tr>
<tr><td>274</td><td><a href='https://arxiv.org/abs/2612.12805'>Instruct2Alert: Decoupling Visual Verification from Temporal Alert Control in Video Safety Monitoring</a></td><td>20</td><td>1</td><td>Video</td><td>영상 안전 모니터링임</td></tr>
<tr><td>275</td><td><a href='https://arxiv.org/abs/2612.12849'>Find, Fix, Reason: A Motion-Guided Agentic Framework with Reflective Verification for Traffic Accident Detection and Understanding in Low-Quality Videos</a></td><td>20</td><td>1</td><td>Video</td><td>교통사고 이해 agent임</td></tr>
<tr><td>276</td><td><a href='https://arxiv.org/abs/2612.13285'>Exemplar-Free Few-Shot Class-Incremental Learning with Frozen Statistics</a></td><td>20</td><td>1</td><td>LG</td><td>few-shot 클래스 증분 학습임</td></tr>
<tr><td>277</td><td><a href='https://arxiv.org/abs/2612.13372'>MotionMontage: Towards Controllable Cinematic Human-Camera Motion Generation</a></td><td>20</td><td>1</td><td>Embodied AI</td><td>사람-카메라 모션 생성임</td></tr>
<tr><td>278</td><td><a href='https://arxiv.org/abs/2612.12517'>Speak Early, Commit Late: An Anchor-Producer Architecture for Thinking While Speaking in a Full-Duplex Voice Model</a></td><td>20</td><td>1</td><td>NLP</td><td>음성 모델의 동시 추론 구조임. 로봇과 거의 무관함</td></tr>
<tr><td>279</td><td><a href='https://arxiv.org/abs/2612.12440'>Unified Neural Population Tokenization for Generalizable Decoding Across Recording Conditions</a></td><td>20</td><td>1</td><td>LG</td><td>session별 파라미터가 없는 neural tokenizer로 zero-shot 교차 session 디코딩 R2를 -0.01에서 0.31로 올림. 설계는 깔끔하나 침습형 BCI 도메인이고 로봇과 거리가 있음</td></tr>
<tr><td>280</td><td><a href='https://arxiv.org/abs/2612.13219'>EnMem: Experience as Intuitive Encoder Memory</a></td><td>20</td><td>1</td><td>NLP</td><td>경험을 435M cross-encoder로 컴파일하는 EnMem임. 조건부 규칙 변화에서 89.5% 정확도를 보이나 리소그래피 등 응용 평가 위주임</td></tr>
<tr><td>281</td><td><a href='https://arxiv.org/abs/2612.12152'>BasisFlow: Accelerating Flow Matching Model via Global Temporal-Basis Distillation</a></td><td>20</td><td>0</td><td>Generative</td><td>flow matching 증류 가속임</td></tr>
<tr><td>282</td><td><a href='https://arxiv.org/abs/2612.12549'>WaDi: Weight Direction-aware Distillation for Few-step Visual Generation</a></td><td>20</td><td>0</td><td>Generative</td><td>few-step 증류임</td></tr>
<tr><td>283</td><td><a href='https://arxiv.org/abs/2612.12639'>Poisoning Multimodal RAG Through Visual Content Alone: Attacks, Analysis, and Defenses</a></td><td>20</td><td>0</td><td>NLP</td><td>멀티모달 RAG 시각 poisoning임</td></tr>
<tr><td>284</td><td><a href='https://arxiv.org/abs/2612.12777'>SPAN: Salient Point-Guided Supervision for Zero-Shot Video Moment Retrieval</a></td><td>20</td><td>0</td><td>Video</td><td>moment retrieval임</td></tr>
<tr><td>285</td><td><a href='https://arxiv.org/abs/2612.12794'>Unifying Trajectory and Distribution Supervision for Efficient Two-Step Diffusion Generation</a></td><td>20</td><td>0</td><td>Generative</td><td>2-step 증류임</td></tr>
<tr><td>286</td><td><a href='https://arxiv.org/abs/2612.13157'>One Perturbation Is All You Need: Universal Test-Time Defense for CLIP via Prototype-Guided Bidirectional Optimization</a></td><td>20</td><td>0</td><td>Multimodal</td><td>CLIP test-time 방어임</td></tr>
<tr><td>287</td><td><a href='https://arxiv.org/abs/2612.12218'>Backpropagation-Free Local Unsupervised Learning on Recurrent Neural Circuits</a></td><td>20</td><td>0</td><td>LG</td><td>backprop 없는 로컬 비지도 학습임. 로봇 무관함</td></tr>
<tr><td>288</td><td><a href='https://arxiv.org/abs/2612.12575'>LiTe: A Linear Probe Is Enough to Stop Latent Reasoning</a></td><td>20</td><td>0</td><td>NLP</td><td>linear probe로 latent reasoning 종료를 결정함. 로봇 무관함</td></tr>
<tr><td>289</td><td><a href='https://arxiv.org/abs/2612.12635'>Quantized Models That Think Too Long: A Think-Budget Remedy for Speedup Dilution</a></td><td>20</td><td>0</td><td>NLP</td><td>양자화 reasoning 모델의 think budget 조절임. 로봇 무관하고 incremental함</td></tr>
<tr><td>290</td><td><a href='https://arxiv.org/abs/2612.12846'>TopoLearner: Topological Continual Learning for Large Language Models</a></td><td>20</td><td>0</td><td>NLP</td><td>LLM continual fine-tuning에 topology 적용함. 로봇 무관함</td></tr>
<tr><td>291</td><td><a href='https://arxiv.org/abs/2612.11933'>NeuralOS: Exact Removal of Weight Programs by Deterministic Replay</a></td><td>20</td><td>0</td><td>LG</td><td>weight program 제거를 deterministic replay로 정확히 수행하는 NeuralOS임. 이론 증명은 깔끔하나 ViT 소규모 실험이고 영향 범위가 좁음</td></tr>
<tr><td>292</td><td><a href='https://arxiv.org/abs/2612.12838'>RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research</a></td><td>20</td><td>0</td><td>NLP</td><td>전문가 130명이 만든 연구 과제 80개로 agent 자기개선의 일반화를 재는 RSI-Exam임. 벤치마크 설계는 견실하나 로봇과 무관함</td></tr>
<tr><td>293</td><td><a href='https://arxiv.org/abs/2612.12969'>SP-OPD: Safety-Preserving On-Policy Distillation via Gradient-Guided Token Masking</a></td><td>20</td><td>0</td><td>NLP</td><td>on-policy distillation에서 안전 저하를 token 마스킹으로 막는 SP-OPD임. 문제 관찰은 유효하나 안전-성능 trade-off의 incremental 개선임</td></tr>
<tr><td>294</td><td><a href='https://arxiv.org/abs/2612.12248'>Grassmannian Splatting 2: A Needle Tracker Based on $\Gr(2,4)$ Geometric Rendering</a></td><td>18</td><td>3</td><td>CV</td><td>초음파 바늘 추적임. 수술 로봇과 간접 연관임</td></tr>
<tr><td>295</td><td><a href='https://arxiv.org/abs/2612.13143'>A robust and efficient vehicle velocity estimation pipeline based on short-term memory with object simplification</a></td><td>18</td><td>2</td><td>CV</td><td>차량 속도 추정임</td></tr>
<tr><td>296</td><td><a href='https://arxiv.org/abs/2612.11768'>Mafia-MD: Forecasting Human Decisions from Multimodal Group Discussion</a></td><td>18</td><td>1</td><td>Multimodal</td><td>그룹 토론에서 인간 결정 예측 데이터셋임. 로봇과 거리 멂</td></tr>
<tr><td>297</td><td><a href='https://arxiv.org/abs/2612.12214'>Hypercomplex Operational Latent Spaces</a></td><td>18</td><td>1</td><td>LG</td><td>hypercomplex latent space로 순차 연산 오차 전파를 줄임. 로봇 연결 약함</td></tr>
<tr><td>298</td><td><a href='https://arxiv.org/abs/2612.13013'>Improving Human Traversal-Time Prediction by Learning Context-Dependent Walking Speed Dynamics</a></td><td>18</td><td>1</td><td>LG</td><td>하이킹 이동 시간 예측용 보행 속도 모델임. 로봇 무관함</td></tr>
<tr><td>299</td><td><a href='https://arxiv.org/abs/2612.13153'>Auditing the Value of Replay Preferences for Tool Routing in Language Agents</a></td><td>18</td><td>1</td><td>NLP</td><td>tool routing replay 선호 감사임. 로봇 무관함</td></tr>
<tr><td>300</td><td><a href='https://arxiv.org/abs/2612.12195'>Label-Free Crosslingual Alignment for Visual Question Answering</a></td><td>18</td><td>1</td><td>Multimodal</td><td>VQA 다국어 정렬임. 로봇과 거의 무관함</td></tr>
<tr><td>301</td><td><a href='https://arxiv.org/abs/2612.11925'>PhotoPeel: Decomposing Photos into Multiple Layers</a></td><td>18</td><td>0</td><td>CV</td><td>이미지 레이어 분해임. 로봇 무관</td></tr>
<tr><td>302</td><td><a href='https://arxiv.org/abs/2612.12475'>STAR: Task-Adaptive Dual-Axis Control for Unified Training-Free Image Editing</a></td><td>18</td><td>0</td><td>CV</td><td>training-free 이미지 편집임</td></tr>
<tr><td>303</td><td><a href='https://arxiv.org/abs/2612.12538'>DCGS: Diffusion-Prior-Guided Controllable Style Transfer for 3D Gaussian Splatting</a></td><td>18</td><td>0</td><td>3D Vision</td><td>3DGS 스타일 전이임</td></tr>
<tr><td>304</td><td><a href='https://arxiv.org/abs/2612.11729'>LED-ML: Causal Lens of Layer-wise Energy Dissipation in LLM</a></td><td>18</td><td>0</td><td>NLP</td><td>LLM 내부 energy dissipation 관측 기법임. 로봇 무관함</td></tr>
<tr><td>305</td><td><a href='https://arxiv.org/abs/2612.11740'>MLP-Bench: Towards End-to-End Formal Research Assistance in Machine Learning Theory</a></td><td>18</td><td>0</td><td>NLP</td><td>ML 이론 연구 보조 benchmark임. 로봇 무관함</td></tr>
<tr><td>306</td><td><a href='https://arxiv.org/abs/2612.11857'>Copying Up to Coincidence: Sharp Prices of Novelty and Privacy in Generative Sampling</a></td><td>18</td><td>0</td><td>LG</td><td>생성 샘플링에서 novelty와 privacy 비용의 이론임. 로봇 무관함</td></tr>
<tr><td>307</td><td><a href='https://arxiv.org/abs/2612.12081'>Spartan: An IO-Aware Block-Sparse Kernel for Transformer MLP Inference on A100 and H100</a></td><td>18</td><td>0</td><td>LG</td><td>transformer MLP용 block-sparse kernel임. 효율 추론이나 시스템 최적화 수준임</td></tr>
<tr><td>308</td><td><a href='https://arxiv.org/abs/2612.12167'>Bicameral: Memory-Efficient Transformer via Latent Tensor Rematerialization</a></td><td>18</td><td>0</td><td>LG</td><td>latent tensor rematerialization으로 transformer memory를 줄임. 로봇 무관함</td></tr>
<tr><td>309</td><td><a href='https://arxiv.org/abs/2612.12284'>The Nature of Optimization in Deep Learning</a></td><td>18</td><td>0</td><td>LG</td><td>딥러닝 최적화 성질 분석임. 로봇 무관함</td></tr>
<tr><td>310</td><td><a href='https://arxiv.org/abs/2612.12433'>Expressivity Gains and Frozen-KV Bottlenecks in Looped Transformers</a></td><td>18</td><td>0</td><td>LG</td><td>looped transformer의 frozen-KV 병목 분석임. 로봇 무관함</td></tr>
<tr><td>311</td><td><a href='https://arxiv.org/abs/2612.12690'>The PFAD Not Taken: Characterizing Polysemanticity via Feature Affine Decomposition</a></td><td>18</td><td>0</td><td>LG</td><td>polysemanticity 분해 해석 기법임. 로봇 무관함</td></tr>
<tr><td>312</td><td><a href='https://arxiv.org/abs/2612.12718'>BayesianAgent: Guiding Agentic Evolution with Bayesian Optimization</a></td><td>18</td><td>0</td><td>LG</td><td>Bayesian optimization으로 agent 진화를 안내함. 로봇 무관함</td></tr>
<tr><td>313</td><td><a href='https://arxiv.org/abs/2612.12939'>Beyond the Calibration Window: Memory-Length-Aware State Pruning for Linear Attention</a></td><td>18</td><td>0</td><td>LG</td><td>linear attention state pruning임. 효율 기법이나 로봇 무관함</td></tr>
<tr><td>314</td><td><a href='https://arxiv.org/abs/2612.13660'>Why Does Deep Learning Generalize? Coherent Fitting</a></td><td>18</td><td>0</td><td>LG</td><td>일반화 coherent fitting 설명임. 로봇 무관함</td></tr>
<tr><td>315</td><td><a href='https://arxiv.org/abs/2612.12138'>LLM Capability Is Not a Scalar: Measuring the Shape of Reasoning-Model Behavior with Path Consistency and Sampling Fingerprints</a></td><td>18</td><td>0</td><td>NLP</td><td>추론 모델 능력이 스칼라가 아님을 보이는 분석임. 로봇과 무관함</td></tr>
<tr><td>316</td><td><a href='https://arxiv.org/abs/2612.13306'>Explain First, Abstain Less: How Reasoning RL Bypasses Format-Bound Abstention</a></td><td>18</td><td>0</td><td>NLP</td><td>reasoning RL이 abstention을 해치는 분석임. 로봇과 무관함</td></tr>
<tr><td>317</td><td><a href='https://arxiv.org/abs/2612.13385'>Scaling Looped Language Models: Regularization and Efficiency in Depth</a></td><td>18</td><td>0</td><td>NLP</td><td>looped LM 확장 연구임. 로봇과 무관함</td></tr>
<tr><td>318</td><td><a href='https://arxiv.org/abs/2612.11771'>Decomposing Where IC3 Gets Stuck with LLM Agents for Hardware Model Checking</a></td><td>18</td><td>0</td><td>LG</td><td>IC3가 막힌 지점을 LLM agent가 보조 속성으로 분해해 RISC-V 속성 66개를 모두 증명함. 하드웨어 검증 응용이라 로봇과 무관함</td></tr>
<tr><td>319</td><td><a href='https://arxiv.org/abs/2612.12334'>Demand-Aware Visual-Token Transmission for Multi-User Wireless-Edge VLM Inference</a></td><td>18</td><td>0</td><td>Multimodal</td><td>다중 사용자 무선 edge VLM에서 query별 visual token 수요에 맞춰 대역폭을 배분함. 목표 정확도 만족률이 13퍼센트포인트 오르나 통신 자원 배분 응용임</td></tr>
<tr><td>320</td><td><a href='https://arxiv.org/abs/2612.12455'>Flexible Neurosymbolic Inference via Multiple Bayesian Network Factorizations</a></td><td>18</td><td>0</td><td>LG</td><td>여러 Bayesian network 분해를 한 신경 추정기로 다루는 DistFormer임. 정확 추론이 불가능한 규모까지 확장하나 기존 근사 추론과 경쟁 수준임</td></tr>
<tr><td>321</td><td><a href='https://arxiv.org/abs/2612.12473'>FactorRoute: Cost-Aware Conformal Routing of Large Language Models</a></td><td>18</td><td>0</td><td>LG</td><td>copula로 모델 간 동시 실패 확률을 추정해 LLM routing 비용을 반으로 줄이는 FactorRoute임. conformal 보장은 있으나 LLM 라우팅 한정임</td></tr>
<tr><td>322</td><td><a href='https://arxiv.org/abs/2612.12732'>ASGM: Agent System Gödel Machine</a></td><td>18</td><td>0</td><td>NLP</td><td>multi-agent 시스템 전체를 자기개선 단위로 삼는 ASGM임. 개선 폭 65.4%를 주장하나 초기 시스템이 약했을 가능성이 있고 새로움이 제한적임</td></tr>
<tr><td>323</td><td><a href='https://arxiv.org/abs/2612.12796'>Three at a Time, in Linear Time: Trimodal Attention from the Kernelizable MLSVD</a></td><td>18</td><td>0</td><td>Multimodal</td><td>세 modality attention을 kernelizable MLSVD로 선형 시간에 계산함. 효율은 입증하나 CMU-MOSEI에서 MulT와 같아 실제 이득이 불분명함</td></tr>
<tr><td>324</td><td><a href='https://arxiv.org/abs/2612.13448'>OfficeRL: Training Office-Editing Agents via Verified Task Synthesis</a></td><td>18</td><td>0</td><td>NLP</td><td>Office 문서 편집을 675개 규칙으로 검증하는 RL 환경 OfficeRL을 공개함. 9B 모델이 PPT-Eval을 20.0퍼센트포인트 올리나 응용 환경 구축 위주임</td></tr>
<tr><td>325</td><td><a href='https://arxiv.org/abs/2612.13502'>AI4Sci-Bench: End-To-End Science Tasks for AI Agents</a></td><td>18</td><td>0</td><td>NLP</td><td>과학자들이 낸 end-to-end 분석 과제 100개의 AI4Sci-Bench임. 최고 통과율이 24.3%이고 일부 agent 발견이 흥미로우나 벤치마크 보고임</td></tr>
<tr><td>326</td><td><a href='https://arxiv.org/abs/2612.11820'>Learning When to Release, Revise, or Escalate Language Model Decisions with CRDO-AC Architecture</a></td><td>17</td><td>1</td><td>RL</td><td>LLM 행동을 release·revise·escalate로 가르는 위험 민감 offline actor-critic임. 합성 데이터이고 완료율 보존은 입증되지 않음</td></tr>
<tr><td>327</td><td><a href='https://arxiv.org/abs/2612.12483'>CABO: Complexity-Aware Bayesian Optimization for Data-Driven Controller Structure Selection</a></td><td>16</td><td>3</td><td>Control</td><td>ILC 구조 선택용 Bayesian optimization임. 제어 이론 위주임</td></tr>
<tr><td>328</td><td><a href='https://arxiv.org/abs/2612.12780'>Nonlinear Model Order Reduction for Soft Robots: A Kernel-based Approach</a></td><td>16</td><td>3</td><td>Soft Robot</td><td>soft robot 모델 차수 축소 방법임. 수치해석 중심임</td></tr>
<tr><td>329</td><td><a href='https://arxiv.org/abs/2612.13085'>WebLinker: State-Transition Graph Guided Trajectory Synthesis for Autonomous Web Agents</a></td><td>16</td><td>1</td><td>NLP</td><td>웹사이트 상태 전이 그래프로 web agent 학습 궤적을 합성하는 WebLinker임. 데이터 합성 파이프라인 위주임</td></tr>
<tr><td>330</td><td><a href='https://arxiv.org/abs/2612.13520'>Toward Self-Evolving AI Agents: Wireless Digital Twins as Training Grounds</a></td><td>16</td><td>1</td><td>NLP</td><td>무선 digital twin에서 agent가 검증된 수정을 학습해 통과율을 11%에서 69%로 올림. 소규모 35개 과제의 예비 실험이고 통신 도메인임</td></tr>
<tr><td>331</td><td><a href='https://arxiv.org/abs/2612.11852'>Errors Cascade but Answers Survive: Self-Exciting Error Dynamics in Mathematical Chain-of-Thought Reasoning</a></td><td>16</td><td>0</td><td>NLP</td><td>CoT 오류 동역학 통계 분석임</td></tr>
<tr><td>332</td><td><a href='https://arxiv.org/abs/2612.11997'>How Compression Breaks Long Chain-of-Thought: Collapse, Dilation and Non-Termination</a></td><td>16</td><td>0</td><td>NLP</td><td>압축된 CoT 붕괴 분석임</td></tr>
<tr><td>333</td><td><a href='https://arxiv.org/abs/2612.13308'>KeyholeBench: Reducing Evaluation Awareness with Least Privilege</a></td><td>16</td><td>0</td><td>NLP</td><td>최소 권한으로 평가 단서를 막아 agent의 evaluation awareness를 줄이는 KeyholeBench임. 단서 차단으로 인식률이 69~94%에서 11~29%로 내려가나 AWS 시나리오 3개의 파일럿임</td></tr>
<tr><td>334</td><td><a href='https://arxiv.org/abs/2612.12224'>Unified Hypothesis-Driven Multi-Object Tracking and Point Cloud Segmentation for Asynchronous Automotive Radars</a></td><td>15</td><td>2</td><td>CV</td><td>자동차 레이더 추적임</td></tr>
<tr><td>335</td><td><a href='https://arxiv.org/abs/2612.13598'>A Temporal Geometric-Information Coordination Framework for Smile Authenticity Recognition: Toward Socially Aware Robotics</a></td><td>15</td><td>2</td><td>CV</td><td>진짜/가짜 미소 인식용 compact 모델임. social robotics 언급은 있으나 incremental함</td></tr>
<tr><td>336</td><td><a href='https://arxiv.org/abs/2612.13604'>High-resolution terrain mapping from global elevation products using geospatial foundation model embeddings</a></td><td>15</td><td>2</td><td>Remote Sensing</td><td>DEM을 foundation model embedding으로 고해상도 지형 지도화함. 로봇 연결 약함</td></tr>
<tr><td>337</td><td><a href='https://arxiv.org/abs/2612.12293'>RAPID: Route-Conditioned Diffusion for Controllable Motion Generation</a></td><td>15</td><td>2</td><td>Autonomous Driving</td><td>자율주행 시뮬레이션 테스트용 경로 조건 diffusion임. 로봇 학습과 거리 있음</td></tr>
<tr><td>338</td><td><a href='https://arxiv.org/abs/2612.12213'>AnchorFlowNet: Extreme Point Cloud Upsampling via Point-Anchored Completion and Distribution-Aware Flow Matching</a></td><td>15</td><td>1</td><td>3D Vision</td><td>포인트클라우드 업샘플링임</td></tr>
<tr><td>339</td><td><a href='https://arxiv.org/abs/2612.13700'>WearAct: Streaming, High-Quality and Interactive Video Virtual Try-On</a></td><td>15</td><td>1</td><td>Video</td><td>streaming 가상 피팅 영상 생성임. 로봇 무관함</td></tr>
<tr><td>340</td><td><a href='https://arxiv.org/abs/2612.12085'>ORDO: Order-Constrained Reference Memories for Label-Free Surgical Phase Recognition</a></td><td>15</td><td>0</td><td>CV</td><td>수술 phase 인식 응용임</td></tr>
<tr><td>341</td><td><a href='https://arxiv.org/abs/2612.12225'>DreamLite2: Efficient On-Device Image Generation and Editing with Hybrid Diffusion Transformer</a></td><td>15</td><td>0</td><td>Generative</td><td>온디바이스 이미지 생성 모델임</td></tr>
<tr><td>342</td><td><a href='https://arxiv.org/abs/2612.12409'>MotionID: Motion-Aware Identity Anchoring for Identity-Preserving Video Generation</a></td><td>15</td><td>0</td><td>Video</td><td>identity 보존 영상 생성임</td></tr>
<tr><td>343</td><td><a href='https://arxiv.org/abs/2612.12604'>FoleyStream: Real-Time Streaming Audio Generation for Long Videos</a></td><td>15</td><td>0</td><td>Video</td><td>스트리밍 Foley 생성임</td></tr>
<tr><td>344</td><td><a href='https://arxiv.org/abs/2612.12697'>Loxi-Edit: Real-Time Reference-Guided Character Replacement for Live Video Streams</a></td><td>15</td><td>0</td><td>Video</td><td>실시간 캐릭터 교체임</td></tr>
<tr><td>345</td><td><a href='https://arxiv.org/abs/2612.13154'>NestGS: Explicit Multi-LoD 2D Gaussian Decoding for Image Reconstruction and Generation</a></td><td>15</td><td>0</td><td>CV</td><td>2D Gaussian 디코더임</td></tr>
<tr><td>346</td><td><a href='https://arxiv.org/abs/2612.13320'>TAG-Edit3D: Learning Transferable Edit Directions with Adaptive Geometric Guidance for 3D Scene Editing</a></td><td>15</td><td>0</td><td>3D Vision</td><td>3D 장면 편집임</td></tr>
<tr><td>347</td><td><a href='https://arxiv.org/abs/2612.13358'>Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3</a></td><td>15</td><td>0</td><td>Video</td><td>영상 편집 희소 attention임</td></tr>
<tr><td>348</td><td><a href='https://arxiv.org/abs/2612.13492'>MobileMambaV2: Scaling Multi-Receptive Visual Mamba Networks</a></td><td>15</td><td>0</td><td>CV</td><td>경량 Mamba임</td></tr>
<tr><td>349</td><td><a href='https://arxiv.org/abs/2612.11733'>What Actually Matters in Parameter-Efficient Fine-Tuning? Scale and Placement Dominate Method and Precision Under a Consumer-GPU Budget</a></td><td>15</td><td>0</td><td>LG</td><td>consumer GPU PEFT 선택 경험 분석임. 로봇 무관함</td></tr>
<tr><td>350</td><td><a href='https://arxiv.org/abs/2612.11838'>Right Tool, Wrong Task: Stopping Malicious Agent Skills Before They Act</a></td><td>15</td><td>0</td><td>NLP</td><td>악성 agent skill 차단 방어임. 로봇 무관함</td></tr>
<tr><td>351</td><td><a href='https://arxiv.org/abs/2612.12196'>Pointwise Resilient Learning</a></td><td>15</td><td>0</td><td>LG</td><td>pointwise resilient learning 이론임. 로봇 무관함</td></tr>
<tr><td>352</td><td><a href='https://arxiv.org/abs/2612.12209'>Transformers Can Learn Multiclass Classification In-Context: Isotropy Governs Generalization</a></td><td>15</td><td>0</td><td>LG</td><td>transformer in-context 다중 분류 이론임. 로봇 무관함</td></tr>
<tr><td>353</td><td><a href='https://arxiv.org/abs/2612.12340'>Residual-Aware Sparsification and Pruning: Protecting Principal Subspaces During Sparsification or Pruning</a></td><td>15</td><td>0</td><td>LG</td><td>LLM pruning 시 principal subspace 보호임. incremental한 효율 기법임</td></tr>
<tr><td>354</td><td><a href='https://arxiv.org/abs/2612.12461'>Variance-Restored Associative Right-Whitening for Continual Low-Rank Adaptation of Large Language Models</a></td><td>15</td><td>0</td><td>NLP</td><td>LLM continual LoRA whitening임. incremental함</td></tr>
<tr><td>355</td><td><a href='https://arxiv.org/abs/2612.12933'>Poisson-Kernel Attention Initialization for Sparse MoE Pretraining</a></td><td>15</td><td>0</td><td>NLP</td><td>MoE 사전학습 초기화 기법임. incremental함</td></tr>
<tr><td>356</td><td><a href='https://arxiv.org/abs/2612.13667'>Are Correct Causal Answers Decodable Even When Model Behavior Is Weak?</a></td><td>15</td><td>0</td><td>NLP</td><td>LLM causal 답 decodability 분석임. 로봇 무관함</td></tr>
<tr><td>357</td><td><a href='https://arxiv.org/abs/2612.13521'>LoopWriter: Closed-Loop Requirement Learning for Generative Writing via Keypoint Mining and Ontology Evolution</a></td><td>15</td><td>0</td><td>NLP</td><td>글쓰기 요구사항을 keypoint·ontology로 학습하는 LoopWriter임. 메모리 갱신 구조는 있으나 WritingBench 점수 개선 위주임</td></tr>
<tr><td>358</td><td><a href='https://arxiv.org/abs/2612.11983'>Do Internal Representations Reveal Hallucinations? Predictive, Geometric, and Intervention Evidence Across LLMs</a></td><td>15</td><td>0</td><td>NLP</td><td>LLaMA-2-7B 내부 표현으로 hallucination을 탐지하는 probing 연구임. AUROC 0.85 수준이고 단일 모델 위주라 새로움이 약함</td></tr>
<tr><td>359</td><td><a href='https://arxiv.org/abs/2612.12051'>HybridSR: Efficiently Guiding Search-based Symbolic Regression</a></td><td>15</td><td>0</td><td>LG</td><td>여섯 가지 탐색 전략을 공유 archive로 묶고 LLM으로 조율하는 symbolic regression HybridSR임. SRBench 복원율 개선 위주의 엔지니어링임</td></tr>
<tr><td>360</td><td><a href='https://arxiv.org/abs/2612.12330'>A Seed Agent That Improves Its Own State: Guidance and Invention Across Seven Areas, with a Ten-Seed Replication and Preregistered Ablations</a></td><td>15</td><td>0</td><td>LG</td><td>규칙 추론 과제에서 agent가 자기 상태를 개선하는지 사전등록 실험으로 검증함. 엄밀하나 장난감 과제이고 저자도 일부 주장을 철회함</td></tr>
<tr><td>361</td><td><a href='https://arxiv.org/abs/2612.12500'>Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution</a></td><td>15</td><td>0</td><td>NLP</td><td>차분 실행 검증 reward로 decompiler를 RL 학습하는 Rosetta임. 검증기 설계는 정교하나 decompile 도메인 응용임</td></tr>
<tr><td>362</td><td><a href='https://arxiv.org/abs/2612.13505'>Open-ended and auditable chemical discovery with AI agents</a></td><td>15</td><td>0</td><td>NLP</td><td>NMR 등 측정 해석을 agent가 수행하고 근거를 추적하는 SpecDeck임. 화학 발견 사례는 인상적이나 로봇과 무관한 도메인 응용임</td></tr>
<tr><td>363</td><td><a href='https://arxiv.org/abs/2612.12466'>Sync or Sink: Conversational Pace Matching for Human-Robot Collaboration</a></td><td>14</td><td>3</td><td>HRI</td><td>대화 속도 맞춤 HRI 연구임. 로봇 학습과 거리 있음</td></tr>
<tr><td>364</td><td><a href='https://arxiv.org/abs/2612.13398'>Lifelong Geometric Optimization of Roadmap Networks Accounting for Multi-Robot Motion Interference and Varying OD Demand</a></td><td>14</td><td>3</td><td>Multi-Robot</td><td>로드맵 네트워크 기하 최적화임. 로봇 학습과 거리 있음</td></tr>
<tr><td>365</td><td><a href='https://arxiv.org/abs/2612.11766'>Graph-Grounded Multimodal Agent for Trustworthy Power-Line Operations and Maintenance</a></td><td>14</td><td>2</td><td>CV</td><td>송전선 UAV 이미지에 YOLO·VLM·지식 그래프를 붙인 유지보수 agent임. 검증 샘플이 51개이고 응용 사례 수준임</td></tr>
<tr><td>366</td><td><a href='https://arxiv.org/abs/2612.13294'>Event-Based Optimal Planning and Scheduling for Satellite Maintenance Under Stochastic Service Demand</a></td><td>14</td><td>2</td><td>RL</td><td>위성 정비 계획을 SMDP와 approximate dynamic programming으로 푸는 연구임. 최적값 대비 오차 0.0142%로 타당하나 고전적 최적화 응용이고 학습 기반 로봇과는 거리가 있음</td></tr>
<tr><td>367</td><td><a href='https://arxiv.org/abs/2612.11730'>Atmosphere-Aware Place Discovery: Semantic Urban Mapping with Multimodal Vibe Enrichment</a></td><td>14</td><td>1</td><td>CV</td><td>도시 장소 분위기 기반 mapping임. 로봇 무관하고 응용 중심임</td></tr>
<tr><td>368</td><td><a href='https://arxiv.org/abs/2612.12268'>Scalable and Accurate Local Lipschitz Estimation of Residual Neural Networks</a></td><td>14</td><td>0</td><td>LG</td><td>residual network Lipschitz 추정임. 로봇 무관함</td></tr>
<tr><td>369</td><td><a href='https://arxiv.org/abs/2612.12346'>Route Choice as Generative Modeling: On the Equivalence and Generalization of Logit Route Choice via Generative Flow Networks</a></td><td>14</td><td>0</td><td>LG</td><td>경로 선택과 GFlowNet의 동치성임. 로봇 무관함</td></tr>
<tr><td>370</td><td><a href='https://arxiv.org/abs/2612.12529'>Do Mixture-of-Experts Transformers Repair Routing Errors?</a></td><td>14</td><td>0</td><td>NLP</td><td>MoE router 오류 복구 분석임. 로봇 무관함</td></tr>
<tr><td>371</td><td><a href='https://arxiv.org/abs/2612.13265'>How Predictable Is Expert Routing in MoE Models?</a></td><td>14</td><td>0</td><td>NLP</td><td>MoE expert routing 예측 가능성 분석임. 로봇 무관함</td></tr>
<tr><td>372</td><td><a href='https://arxiv.org/abs/2612.12235'>From Hating Owls to Hating People: Preference Labels Pass On a Judge&#x27;s Persona but Not Its Target</a></td><td>14</td><td>0</td><td>NLP</td><td>선호 라벨의 persona 전이 분석임. 로봇과 무관함</td></tr>
<tr><td>373</td><td><a href='https://arxiv.org/abs/2612.12385'>LoopDistill: Student-Aware Knowledge Distillation for Looped Language Models</a></td><td>14</td><td>0</td><td>NLP</td><td>looped LM 증류임. 로봇과 무관함</td></tr>
<tr><td>374</td><td><a href='https://arxiv.org/abs/2612.13623'>The Mismeasure of Toxicity: Most Published Scores Cannot Be Identified, Reproduced, or Validated</a></td><td>14</td><td>0</td><td>NLP</td><td>독성 점수 8,215편을 조사해 식별·재현 가능한 비율이 낮음을 보인 측정 타당성 연구임. 평가 방법론 기여는 있으나 로봇과 무관함</td></tr>
<tr><td>375</td><td><a href='https://arxiv.org/abs/2612.11856'>Constitutional Multi-Order Recursive Self-Improvement: Anytime-Valid Statistical Gating and Sandboxed Meta-Optimization</a></td><td>14</td><td>0</td><td>LG</td><td>자기개선 agent의 통계적 게이팅 구조 PESCO-RSI임. 구조가 복잡하나 Lean 등 좁은 환경에서만 검증됨</td></tr>
<tr><td>376</td><td><a href='https://arxiv.org/abs/2612.12067'>DeciderGraph: Efficient Execution of Multi-step Agentic Tasks with Decision Models and Procedural Graphs</a></td><td>14</td><td>0</td><td>NLP</td><td>절차 그래프를 작은 decision model로 실행해 비용을 9~170배 줄이는 DeciderGraph임. 기업 워크플로 효율화이고 로봇과 무관함</td></tr>
<tr><td>377</td><td><a href='https://arxiv.org/abs/2612.12159'>Decision Models Are Fast but Lenient Judges</a></td><td>14</td><td>0</td><td>NLP</td><td>decision model이 정답 선택은 잘해도 judge로는 오답을 63.4%만 거절함을 보임. 평가 분석으로 유용하나 범위가 좁음</td></tr>
<tr><td>378</td><td><a href='https://arxiv.org/abs/2612.12179'>This Person Does Not Exist: Synthetic-Subject Augmentation for Cross-Subject EEG Decoding</a></td><td>14</td><td>0</td><td>LG</td><td>EEG 이미지 디코더가 평균 ERP에 조건화됨을 진단하고 합성 subject 증강 SESAME으로 교차 subject 정확도를 35.3%에서 54.0%로 올림. 진단은 깔끔하나 EEG 응용임</td></tr>
<tr><td>379</td><td><a href='https://arxiv.org/abs/2612.12443'>ProbTraj: Benchmarking and Post-Training for Probabilistic Forecasting</a></td><td>14</td><td>0</td><td>NLP</td><td>확률 예측 벤치마크와 SFT·RL 후학습 방법 ProbTraj임. Brier 0.1453으로 개선하나 개발 세트 평가이고 예측 도메인 응용임</td></tr>
<tr><td>380</td><td><a href='https://arxiv.org/abs/2612.12621'>MADE: Pre-Generation Auditing of Directional Exposure in Agent Memory</a></td><td>14</td><td>0</td><td>NLP</td><td>agent 메모리 pack이 가치 방향을 얼마나 편향시키는지 생성 전에 감사하는 MADE임. 지표 설계 위주이고 효과 크기가 0.4~2.9점으로 작음</td></tr>
<tr><td>381</td><td><a href='https://arxiv.org/abs/2612.12700'>TS-Merging:Temporal Feature-Aware Dynamic Model Merging for Time Series Forecasting</a></td><td>14</td><td>0</td><td>LG</td><td>시계열 예측 전문가 모델을 window별 router로 병합하는 TS-Merging임. 병합 방법을 시계열에 옮긴 적용이고 로봇과 무관함</td></tr>
<tr><td>382</td><td><a href='https://arxiv.org/abs/2612.12704'>Adaptive Contextual Calibration for Demonstration Shortcuts in In-Context Learning</a></td><td>14</td><td>0</td><td>NLP</td><td>ICL 보정을 작은 신경망으로 근사하는 ACC임. 보정 방법의 점진적 개선이고 로봇과 무관함</td></tr>
<tr><td>383</td><td><a href='https://arxiv.org/abs/2612.12990'>Safety Alignment for Reasoning Models via Segment-aware Reinforcement Learning with On-Policy Self-Reflective Distillation</a></td><td>14</td><td>0</td><td>NLP</td><td>추론 모델 안전 정렬에 segment별 RL과 self-reflective distillation을 씀. 안전 정렬의 incremental 개선이고 로봇과 무관함</td></tr>
<tr><td>384</td><td><a href='https://arxiv.org/abs/2612.13048'>Tri-Component Attention Profiling for Training-Time Backdoor Defense in Multimodal Large Language Models</a></td><td>14</td><td>0</td><td>Multimodal</td><td>MLLM fine-tuning의 backdoor를 attention 분포로 탐지하는 TCAP++임. 방어 방법의 개선이고 로봇과 무관함</td></tr>
<tr><td>385</td><td><a href='https://arxiv.org/abs/2612.13127'>The AI Sedition Acts: Sabotage-by-Omission in LLM Briefing Pipelines</a></td><td>14</td><td>0</td><td>NLP</td><td>LLM 브리핑에서 관계 정보만 빼는 relational omission 공격을 측정함. 가상 군사 시나리오이고 로봇과 무관함</td></tr>
<tr><td>386</td><td><a href='https://arxiv.org/abs/2612.13251'>When Does Evaluation-Policy Self-Rewriting Pay Off? Scheduling Dominance, Structural-Prior Erosion, and Guarded Code Adaptation</a></td><td>14</td><td>0</td><td>RL</td><td>자기 평가 정책 재작성이 언제 이득인지 phase diagram으로 따진 연구임. 합성 PDE와 표 데이터 한정이고 결론이 조건에 크게 의존함</td></tr>
<tr><td>387</td><td><a href='https://arxiv.org/abs/2612.13587'>Reference-Free Skill-Based Self-Evolution for Professional Work</a></td><td>14</td><td>0</td><td>NLP</td><td>검증자 없이 skill을 진화시키는 SkillOpt-GDP를 GDPval에서 5.0점까지 올림. 자기 검증이 병목임을 짚는 점은 유용하나 개선 폭이 작음</td></tr>
<tr><td>388</td><td><a href='https://arxiv.org/abs/2612.12046'>Same Planned Downtime, Different Risk: Communication Outage Timing in Robot Swarms</a></td><td>12</td><td>3</td><td>Multi-Robot</td><td>swarm 통신 단절 순서의 영향을 시뮬레이션으로 본 소규모 분석임</td></tr>
<tr><td>389</td><td><a href='https://arxiv.org/abs/2612.13374'>Stable Deformation Flight of Multilinked Aerial Robots Near Ceilings Considering Ceiling Effect and Rotor-to-Rotor Interference</a></td><td>12</td><td>3</td><td>Aerial</td><td>천장 근처 다관절 비행 제어임. 학습 요소가 약함</td></tr>
<tr><td>390</td><td><a href='https://arxiv.org/abs/2612.12232'>Anomaly-Distilled Lightweight Transformers for Visual Anomaly Detection</a></td><td>12</td><td>1</td><td>CV</td><td>이상 탐지 경량화임</td></tr>
<tr><td>391</td><td><a href='https://arxiv.org/abs/2612.12395'>From Snapshots to Sequences: Track-Anchored Biomechanical Smoothing for Continuous Sparse-Data Liver Registration</a></td><td>12</td><td>1</td><td>CV</td><td>간 정합 의료 응용임</td></tr>
<tr><td>392</td><td><a href='https://arxiv.org/abs/2612.12532'>MOSAIC: Mars-Oriented Semantic Adaptive Image Compression Transmission via Feature Calibration</a></td><td>12</td><td>1</td><td>CV</td><td>화성 이미지 압축임</td></tr>
<tr><td>393</td><td><a href='https://arxiv.org/abs/2612.13523'>Hidden evaluation choices in high-resolution anomaly localization</a></td><td>12</td><td>1</td><td>CV</td><td>직물 이상 탐지의 평가 선택 분석임. 로봇 무관하고 기여가 좁음</td></tr>
<tr><td>394</td><td><a href='https://arxiv.org/abs/2612.11802'>SuperZero: An AlphaZero Style Agent for Ultimate Tic-Tac-Toe</a></td><td>12</td><td>1</td><td>RL</td><td>Ultimate Tic-Tac-Toe용 AlphaZero 에이전트임. 소규모 게임 응용임</td></tr>
<tr><td>395</td><td><a href='https://arxiv.org/abs/2612.13112'>YoJo: Low-Cost Verification and Correction of Road Map Attributes from Driving Video</a></td><td>12</td><td>1</td><td>CV</td><td>주행 영상에서 제한속도를 읽어 도로 지도 속성을 교정하는 YoJo임. 4회 주행 데이터의 소규모 응용이고 새 방법 기여가 약함</td></tr>
<tr><td>396</td><td><a href='https://arxiv.org/abs/2612.11832'>BaReFit: Fast Garment Refitting via Body-Aware Transfer and Learned Refinement</a></td><td>12</td><td>0</td><td>CV</td><td>의류 refitting 그래픽스 응용임. 로봇 무관</td></tr>
<tr><td>397</td><td><a href='https://arxiv.org/abs/2612.12319'>AGPOSR: Adaptive Generative Prior Orchestration for Image Super-Resolution</a></td><td>12</td><td>0</td><td>CV</td><td>super-resolution임</td></tr>
<tr><td>398</td><td><a href='https://arxiv.org/abs/2612.12336'>ReViseSR: Revising Generative Real-World Super-Resolution Where It Fails</a></td><td>12</td><td>0</td><td>CV</td><td>super-resolution 수정임</td></tr>
<tr><td>399</td><td><a href='https://arxiv.org/abs/2612.12512'>Reliability-Guided Large Neighborhood Search for Eroded Jigsaw Puzzle Reassembly</a></td><td>12</td><td>0</td><td>CV</td><td>jigsaw 재조립임</td></tr>
<tr><td>400</td><td><a href='https://arxiv.org/abs/2612.12804'>Rethinking Masking Policies for Federated Masked Image Modeling under Data Heterogeneity</a></td><td>12</td><td>0</td><td>LG</td><td>연합 MIM masking임</td></tr>
<tr><td>401</td><td><a href='https://arxiv.org/abs/2612.12868'>Beyond Teacher Scores: VLM-based External Verification for Sparsely Annotated Oriented Object Detection</a></td><td>12</td><td>0</td><td>CV</td><td>희소 주석 검출임</td></tr>
<tr><td>402</td><td><a href='https://arxiv.org/abs/2612.12973'>What Really Matters in Zero-Shot Image Captioning?</a></td><td>12</td><td>0</td><td>Multimodal</td><td>zero-shot 캡셔닝 분석임</td></tr>
<tr><td>403</td><td><a href='https://arxiv.org/abs/2612.13005'>MetroMesh: City Mesh Generation from Sparse Aerial Views via Geometry-Anchored Masked Voxel Completion</a></td><td>12</td><td>0</td><td>3D Vision</td><td>도시 mesh 생성임</td></tr>
<tr><td>404</td><td><a href='https://arxiv.org/abs/2612.13064'>FlowWarp: Manifold-Motivated Optical Flow Augmentation for Visual Recognition</a></td><td>12</td><td>0</td><td>CV</td><td>optical flow augmentation임</td></tr>
<tr><td>405</td><td><a href='https://arxiv.org/abs/2612.13119'>Posterior-Geometric Primal-Dual Diffusion for Inverse Problems</a></td><td>12</td><td>0</td><td>Generative</td><td>역문제 diffusion임</td></tr>
<tr><td>406</td><td><a href='https://arxiv.org/abs/2612.11863'>Attention Dynamics and Context Spectroscopy Theory for Dataset Characterization with Specialized LLM Probes</a></td><td>12</td><td>0</td><td>NLP</td><td>attention dynamics 기반 데이터셋 특성화 이론임. 로봇 무관함</td></tr>
<tr><td>407</td><td><a href='https://arxiv.org/abs/2612.12062'>How Pairwise Feature Geometry Drives Curvature in Hyperbolic Neural Networks</a></td><td>12</td><td>0</td><td>LG</td><td>hyperbolic layer의 curvature 분석임. 로봇 무관함</td></tr>
<tr><td>408</td><td><a href='https://arxiv.org/abs/2612.12124'>Statistical Certification for Active Binary Classification</a></td><td>12</td><td>0</td><td>LG</td><td>active binary classification 통계적 보증임. 로봇 무관함</td></tr>
<tr><td>409</td><td><a href='https://arxiv.org/abs/2612.12149'>SURE-CP: Support-Driven Calibration Sharing for Grouped Conformal Prediction with Extremely Data-Scarce Classes</a></td><td>12</td><td>0</td><td>LG</td><td>grouped conformal prediction 보정 공유임. 로봇 무관함</td></tr>
<tr><td>410</td><td><a href='https://arxiv.org/abs/2612.12150'>Robustness from the Prior: Regression in Context from Contaminated Tables</a></td><td>12</td><td>0</td><td>LG</td><td>오염된 tabular context에서 foundation model 강건성 분석임. 로봇 무관함</td></tr>
<tr><td>411</td><td><a href='https://arxiv.org/abs/2612.12468'>Certunda: Certified Rounding for Bit-Identical LLM Inference Across Independent Implementations</a></td><td>12</td><td>0</td><td>LG</td><td>LLM 추론의 bit-identical 재현을 위한 certified rounding임. 로봇 무관함</td></tr>
<tr><td>412</td><td><a href='https://arxiv.org/abs/2612.13042'>Beyond Imputation: Rethinking Matrix Multiplication under Missing Data</a></td><td>12</td><td>0</td><td>LG</td><td>결측 데이터 행렬곱 방법임. 로봇 무관함</td></tr>
<tr><td>413</td><td><a href='https://arxiv.org/abs/2612.13412'>Order, Exposure, or Support? Disentangling Curriculum Effects on Grokking</a></td><td>12</td><td>0</td><td>LG</td><td>grokking curriculum 효과 분해임. 로봇 무관함</td></tr>
<tr><td>414</td><td><a href='https://arxiv.org/abs/2612.11786'>Breadth or Depth? Toward Adaptive Search in Reflective Prompt Optimization</a></td><td>12</td><td>0</td><td>NLP</td><td>reflective prompt optimization 탐색 전략 분석임. 로봇과 무관함</td></tr>
<tr><td>415</td><td><a href='https://arxiv.org/abs/2612.13402'>What Do Extra LLM Calls Buy? A Break-Even Analysis of Voting, Discussion, and Cascades in Financial Numerical QA</a></td><td>12</td><td>0</td><td>NLP</td><td>금융 수치 QA에서 voting·discussion·cascade의 API 비용 대비 손익분기를 따진 분석임. 결론이 부정적이고 로봇과 무관해 낮게 봄</td></tr>
<tr><td>416</td><td><a href='https://arxiv.org/abs/2612.13424'>Synthetic Identities as Demographic Priors: Anchoring Digital Twins to Estimate Subgroup Opinion</a></td><td>12</td><td>0</td><td>NLP</td><td>LLM과 인구통계 회귀를 합쳐 소수 하위집단 설문 응답을 추정함. 응용 범위가 좁고 로봇과 무관함</td></tr>
<tr><td>417</td><td><a href='https://arxiv.org/abs/2612.11986'>AI Construct Lexis: A Network of Constructs and Measurement Instruments Used in AI Evaluation</a></td><td>12</td><td>0</td><td>NLP</td><td>AI 평가 construct와 측정 도구 관계를 8천 편에서 모은 네트워크 Lexis임. 자원 구축 성격이고 로봇과 무관함</td></tr>
<tr><td>418</td><td><a href='https://arxiv.org/abs/2612.12320'>EconSecBench: Benchmarking the Economic Security of LLM Agents</a></td><td>12</td><td>0</td><td>NLP</td><td>LLM agent의 경제적 손실을 재는 48개 시나리오 EconSecBench임. 소규모 벤치마크이고 방법 기여가 없음</td></tr>
<tr><td>419</td><td><a href='https://arxiv.org/abs/2612.12551'>SELAS: Self-Evolving Legal Agent System</a></td><td>12</td><td>0</td><td>NLP</td><td>스위스 법률 QA에서 skill을 자기 진화시키는 SELAS임. 단일 데이터셋 개선이고 응용 범위가 좁음</td></tr>
<tr><td>420</td><td><a href='https://arxiv.org/abs/2612.12613'>Explicit Interaction Does Not Automatically Provide Predictive Value in LLM-Agent Social Simulation</a></td><td>12</td><td>0</td><td>NLP</td><td>LLM agent 사회 시뮬레이션에서 명시적 상호작용이 예측에 필요한지 대조함. 통제는 꼼꼼하나 네 명 토론 한 벤치마크이고 로봇과 무관함</td></tr>
<tr><td>421</td><td><a href='https://arxiv.org/abs/2612.12620'>An Override-Aware Classifier for Transparent AI</a></td><td>12</td><td>0</td><td>LG</td><td>예외를 허용하는 defeasible Horn rule 분류기 DHCE를 ASP로 학습함. 해석 가능성은 있으나 표 형식 분류 벤치마크 수준이고 영향이 작음</td></tr>
<tr><td>422</td><td><a href='https://arxiv.org/abs/2612.12986'>MariBench: Benchmarking LLM Agents for Maritime Operational Judgment over Raw AIS Data</a></td><td>12</td><td>0</td><td>NLP</td><td>원시 AIS 선박 데이터에서 LLM agent의 판단을 보는 MariBench임. 정상 공백을 이상으로 과잉 에스컬레이션함을 보이나 해양 감시 도메인 벤치마크임</td></tr>
<tr><td>423</td><td><a href='https://arxiv.org/abs/2612.13014'>Auto-Evolved Kits for Nucleic Acid Design</a></td><td>12</td><td>0</td><td>LG</td><td>LLM이 진화시킨 코드 kit로 RNA 역접힘과 ASO 설계를 푸는 응용임. Eterna100-V1을 풀었다는 결과는 인상적이나 로봇과 무관함</td></tr>
<tr><td>424</td><td><a href='https://arxiv.org/abs/2612.13547'>NeuralSkeleton: Generative Skeleton Prediction for Heuristic Rectilinear Steiner Minimum Arborescence Construction</a></td><td>12</td><td>0</td><td>LG</td><td>칩 설계 RSMA 구성을 heatmap 생성 모델로 예측하는 NeuralSkeleton임. 최적해와 격차 0.35%로 좋으나 EDA 응용임</td></tr>
<tr><td>425</td><td><a href='https://arxiv.org/abs/2612.12175'>Lane Detection and Tracking Datasets: Efficient Investigation and New Measurement by a Novel &quot;Dataset Scenario Detector&quot; Application</a></td><td>10</td><td>1</td><td>CV</td><td>차선 검출 데이터셋 분석 도구임</td></tr>
<tr><td>426</td><td><a href='https://arxiv.org/abs/2612.12895'>Calibrated Spectral Rendering for Quantitative Underwater Color Restoration</a></td><td>10</td><td>1</td><td>CV</td><td>수중 색 복원임</td></tr>
<tr><td>427</td><td><a href='https://arxiv.org/abs/2612.11747'>IMPACT: Measuring Conditional Workflow Responses to Single-Span Model Substitution in Stateful LLM Agents</a></td><td>10</td><td>1</td><td>NLP</td><td>LLM agent 모델 치환 영향 측정임 로봇과 무관함</td></tr>
<tr><td>428</td><td><a href='https://arxiv.org/abs/2612.11923'>Robust Tree Species Classification from Point Clouds with Multi-View Density Projections and a Vision Foundation Model</a></td><td>10</td><td>0</td><td>3D Vision</td><td>나무 종 분류 응용임</td></tr>
<tr><td>429</td><td><a href='https://arxiv.org/abs/2612.12323'>Location-Conditioned Crash Risk Estimation from Satellite Imagery</a></td><td>10</td><td>0</td><td>CV</td><td>위성영상 사고 위험 추정임</td></tr>
<tr><td>430</td><td><a href='https://arxiv.org/abs/2612.12379'>Fully Automated Text-Image Synthesis for Robust Text-Based Person Retrieval</a></td><td>10</td><td>0</td><td>CV</td><td>person retrieval 데이터 합성임</td></tr>
<tr><td>431</td><td><a href='https://arxiv.org/abs/2612.12403'>ODF-PSN: An Outlier-Inlier Dual-Region Decoupling Feature-Guided Network for Photometric Stereo</a></td><td>10</td><td>0</td><td>CV</td><td>photometric stereo임</td></tr>
<tr><td>432</td><td><a href='https://arxiv.org/abs/2612.12441'>CLEMENS: Controllable Learning for Multi-Degradation Image Restoration and Enhancement with Selectivity</a></td><td>10</td><td>0</td><td>CV</td><td>이미지 복원임</td></tr>
<tr><td>433</td><td><a href='https://arxiv.org/abs/2612.12446'>HalluciText: Mitigating Text Hallucinations in Diffusion-Based Image Restoration</a></td><td>10</td><td>0</td><td>CV</td><td>복원 text 환각 완화임</td></tr>
<tr><td>434</td><td><a href='https://arxiv.org/abs/2612.12683'>Counterfactual Complementarity Gating for Infrared and Visible Image Fusion</a></td><td>10</td><td>0</td><td>CV</td><td>적외선 가시광 융합임</td></tr>
<tr><td>435</td><td><a href='https://arxiv.org/abs/2612.12813'>SDVIFusion: Visible-Only Infrared-Visible Image Fusion for Scalable Downstream Tasks</a></td><td>10</td><td>0</td><td>CV</td><td>영상 융합임</td></tr>
<tr><td>436</td><td><a href='https://arxiv.org/abs/2612.12848'>NAGDiff: Pixel-Space Diffusion with Null-Space Guidance and Adaptive Token Granularity for Image Super-Resolution</a></td><td>10</td><td>0</td><td>CV</td><td>super-resolution임</td></tr>
<tr><td>437</td><td><a href='https://arxiv.org/abs/2612.13061'>Does Curvature Make a Hyperbolic GAN Generator Robust to Noise?</a></td><td>10</td><td>0</td><td>LG</td><td>hyperbolic GAN 분석임</td></tr>
<tr><td>438</td><td><a href='https://arxiv.org/abs/2612.13333'>Exposure-Conditioned Depth-Free Space-Variant Defocus Augmentation for Single Domain-Generalized Detection</a></td><td>10</td><td>0</td><td>CV</td><td>defocus augmentation임</td></tr>
<tr><td>439</td><td><a href='https://arxiv.org/abs/2612.11738'>STP: A Parameter-level Sharing CFD Surrogate Model for Steady and Transient Tasks</a></td><td>10</td><td>0</td><td>LG</td><td>CFD surrogate 모델의 steady/transient 공유임. 로봇 무관함</td></tr>
<tr><td>440</td><td><a href='https://arxiv.org/abs/2612.11754'>Overlap-Aware Soft-InfoNCE for Fine-Grained Emotion Classification</a></td><td>10</td><td>0</td><td>NLP</td><td>세밀 감정 분류용 contrastive loss 변형임. incremental하고 로봇 무관함</td></tr>
<tr><td>441</td><td><a href='https://arxiv.org/abs/2612.11932'>Babel-FL: Backbone Heterogeneity Confines Backdoors in Embedding-Level Federated Learning</a></td><td>10</td><td>0</td><td>LG</td><td>federated learning backdoor를 backbone 이질성으로 제한함. 로봇 무관함</td></tr>
<tr><td>442</td><td><a href='https://arxiv.org/abs/2612.12207'>VSGL: Efficient Graph Regression and Classification via Dual-Branch Hyperdimensional Encoding</a></td><td>10</td><td>0</td><td>LG</td><td>hyperdimensional 그래프 학습임. 로봇 무관함</td></tr>
<tr><td>443</td><td><a href='https://arxiv.org/abs/2612.12317'>Calibrated uncertainty for AI agents on a re-implemented qubit system-identification benchmark: a conformal study</a></td><td>10</td><td>0</td><td>LG</td><td>qubit 시스템 식별 agent의 conformal 불확실성임. 로봇 무관함</td></tr>
<tr><td>444</td><td><a href='https://arxiv.org/abs/2612.12568'>Resolvent-memory learning for neural operators</a></td><td>10</td><td>0</td><td>LG</td><td>neural operator용 resolvent memory임. 로봇 무관함</td></tr>
<tr><td>445</td><td><a href='https://arxiv.org/abs/2612.12847'>Which ELBO Do We Actually Use? On Posterior Factorizations in Variational Autoencoders with Gaussian Mixture Priors</a></td><td>10</td><td>0</td><td>LG</td><td>GMM prior VAE의 ELBO factorization 분석임. 로봇 무관함</td></tr>
<tr><td>446</td><td><a href='https://arxiv.org/abs/2612.13129'>Learning Which Mistakes Matter: Topology- and Repair-Aware Neural Large Neighborhood Search for Mixed-Integer Programming</a></td><td>10</td><td>0</td><td>LG</td><td>MIP용 neural LNS임. 로봇 무관함</td></tr>
<tr><td>447</td><td><a href='https://arxiv.org/abs/2612.13207'>Equal Layer Weights Are Not Enough: Layer Specialization in Deep kNN and Input-Adaptive Weighting under a Clean-Accuracy Budget</a></td><td>10</td><td>0</td><td>LG</td><td>Deep kNN layer 가중치임. 로봇 무관함</td></tr>
<tr><td>448</td><td><a href='https://arxiv.org/abs/2612.13291'>What the Final Model Hides: Identifying the Stability Gap in Machine Unlearning</a></td><td>10</td><td>0</td><td>LG</td><td>machine unlearning 안정성 격차임. 로봇 무관함</td></tr>
<tr><td>449</td><td><a href='https://arxiv.org/abs/2612.11743'>Does an Agent Reason in Language? Lessons from Adult Lesions for Evaluation</a></td><td>10</td><td>0</td><td>NLP</td><td>agent 추론 매체에 대한 평가 논의임 로봇과 무관함</td></tr>
<tr><td>450</td><td><a href='https://arxiv.org/abs/2612.13444'>DoZero: Tiny Portuguese Embedding Models Trained from Scratch</a></td><td>10</td><td>0</td><td>NLP</td><td>포르투갈어 소형 임베딩 모델을 distillation으로 학습함. 효율은 좋으나 언어 특화 엔지니어링 성격이 강함</td></tr>
<tr><td>451</td><td><a href='https://arxiv.org/abs/2612.11965'>Mortgage-Bench: A Benchmark for End-to-End Mortgage Loan Processing Agents</a></td><td>10</td><td>0</td><td>NLP</td><td>모기지 심사 agent 벤치마크 Mortgage-Bench임. 합성 150건이고 규칙을 프롬프트에 넣으면 점수가 크게 달라져 벤치마크 설계 의존이 큼</td></tr>
<tr><td>452</td><td><a href='https://arxiv.org/abs/2612.12055'>Faithful Reconstruction of Spectral Line Features in Neural Codecs for Astronomical Foundation Models</a></td><td>10</td><td>0</td><td>LG</td><td>천문 스펙트럼 autoencoder에 방출선 손실을 더해 재구성을 개선함. 좁은 도메인의 loss 추가 수준임</td></tr>
<tr><td>453</td><td><a href='https://arxiv.org/abs/2612.12333'>When &quot;Agreed&quot; Is Not Agreement: Semantic Option Value in LLM-Agent Negotiation</a></td><td>10</td><td>0</td><td>NLP</td><td>LLM 협상에서 semantic option value를 재는 통제 실험임. 효과 구간이 넓고 주요 대비가 성립하지 않아 영향이 작음</td></tr>
<tr><td>454</td><td><a href='https://arxiv.org/abs/2612.12374'>GeoCodeBench: A Real-World Benchmark for Geospatial Code Generation</a></td><td>10</td><td>0</td><td>NLP</td><td>실제 오픈소스에서 만든 지리공간 코드 생성 벤치마크 178개 과제임. 최고 통과율 58% 미만을 보이는 벤치마크 보고임</td></tr>
<tr><td>455</td><td><a href='https://arxiv.org/abs/2612.12663'>From AI Advice to Audit Priority: Evaluating Whether Human Dissent Improves Model-Risk Queues</a></td><td>10</td><td>0</td><td>LG</td><td>사람의 반대 의견이 AI 오류 감사 큐에 얼마나 도움 되는지 재는 평가 틀임. 의료 영상 판독 맥락이고 로봇과 무관함</td></tr>
<tr><td>456</td><td><a href='https://arxiv.org/abs/2612.12674'>Quantifying Feature Criticality in Decision Trees: Complexity and Algorithms (Extended Version)</a></td><td>10</td><td>0</td><td>LG</td><td>결정 트리 설명에서 feature criticality 확률 계산이 #P-hard임을 보이고 CNF 인코딩을 제시함. 이론 기여는 있으나 매우 좁음</td></tr>
<tr><td>457</td><td><a href='https://arxiv.org/abs/2612.12682'>Adaptive SLM-Based Guardrails via Hybrid Loss LoRA Fine-tuning for Adversarial Robustness</a></td><td>10</td><td>0</td><td>NLP</td><td>소형 LM과 hybrid loss LoRA로 guardrail을 빠르게 적응시킴. 손실 조합 수준의 incremental 작업임</td></tr>
<tr><td>458</td><td><a href='https://arxiv.org/abs/2612.12709'>LEAP: Label-Efficient Evidence-Augmented Prompting for Annotation-Scarce Large-Label-Space In-Context Learning</a></td><td>10</td><td>0</td><td>NLP</td><td>큰 label 공간 ICL을 후보 localization과 경계 정제 두 단계로 나눈 LEAP임. 개선이 1.8~3.5% 수준임</td></tr>
<tr><td>459</td><td><a href='https://arxiv.org/abs/2612.13140'>Evaluating Human Intervention to Mitigate Methodological Homogenization in AI-Assisted Research</a></td><td>10</td><td>0</td><td>NLP</td><td>AI 연구 agent의 방법론 동질화를 사람 개입으로 줄이는 실험임. 사회과학 분석 맥락이고 로봇과 무관함</td></tr>
<tr><td>460</td><td><a href='https://arxiv.org/abs/2612.13160'>IntentSum: User Intent Summarization from GUI Trajectories with Lightweight Text Models</a></td><td>10</td><td>0</td><td>NLP</td><td>GUI 궤적에서 OCR과 작은 T5로 사용자 의도를 요약하는 IntentSum임. 상대 F1 4.1% 개선의 경량화 작업임</td></tr>
<tr><td>461</td><td><a href='https://arxiv.org/abs/2612.13303'>Compressing Lean Proofs into Faithful and Concise Human Mathematical Language: A Case Study on the Riemann Hypothesis</a></td><td>10</td><td>0</td><td>NLP</td><td>Lean로 검증된 리만 가설 증명 71k줄을 사람이 읽을 수 있게 압축하는 사례 연구임. 설명 틀은 흥미로우나 단일 증명에 대한 작업이고 로봇과 무관함</td></tr>
<tr><td>462</td><td><a href='https://arxiv.org/abs/2612.13350'>The Hegel Machine: Epistemic Recursive Self-Improvement Where the History of Assumptions Is the Theory Itself</a></td><td>10</td><td>0</td><td>NLP</td><td>가정의 역사를 이론 자체로 삼는 자기개선 agent 구상임. 초록이 철학적 동기 설명에서 끝나 방법과 실험 증거를 확인할 수 없음</td></tr>
<tr><td>463</td><td><a href='https://arxiv.org/abs/2612.12365'>Multimodal Visual Interaction for an Assistive Pan-Tilt Shower Control</a></td><td>8</td><td>2</td><td>Assistive</td><td>샤워 헤드 보조 시각 제어 시스템임. 학습 기여 약함</td></tr>
<tr><td>464</td><td><a href='https://arxiv.org/abs/2612.12579'>Spatiotemporal Synchronisation of an Onboard Multisensor System for Railway Perception and Mapping</a></td><td>8</td><td>2</td><td>Perception</td><td>철도 센서 동기화 시스템임. 응용 엔지니어링임</td></tr>
<tr><td>465</td><td><a href='https://arxiv.org/abs/2612.12318'>Agroforestree: A Multimodal Dataset for Individual Tree Detection and Species Identification</a></td><td>8</td><td>0</td><td>CV</td><td>농림 나무 데이터셋임</td></tr>
<tr><td>466</td><td><a href='https://arxiv.org/abs/2612.12321'>Synthetic-to-Real Ear Tag Detection and Reading for Swine Re-Identification and Long-Term Tracking</a></td><td>8</td><td>0</td><td>CV</td><td>돼지 ear tag 검출임</td></tr>
<tr><td>467</td><td><a href='https://arxiv.org/abs/2612.12339'>Rewiring Brain-to-Vision Mapping: Hierarchical Embedding Alignment for Brain Decoding</a></td><td>8</td><td>0</td><td>CV</td><td>EEG 시각 디코딩임</td></tr>
<tr><td>468</td><td><a href='https://arxiv.org/abs/2612.12350'>Learning Heterogeneous Spatial Frequency Mappings for SAR-to-Optical Image Translation via Mixture-of-Experts Routing</a></td><td>8</td><td>0</td><td>CV</td><td>SAR 영상 변환임</td></tr>
<tr><td>469</td><td><a href='https://arxiv.org/abs/2612.12476'>Reconstruct and Verify: One-Step Diffusion for High-Fidelity Makeup Transfer</a></td><td>8</td><td>0</td><td>CV</td><td>메이크업 전이임</td></tr>
<tr><td>470</td><td><a href='https://arxiv.org/abs/2612.12501'>Learning Expert Rating Distributions for Parkinson&#x27;s Disease Motor Assessment</a></td><td>8</td><td>0</td><td>CV</td><td>파킨슨 평가임</td></tr>
<tr><td>471</td><td><a href='https://arxiv.org/abs/2612.12525'>Cross-Geometry Supervised Projection Learning for CT in Generalized Radon Space</a></td><td>8</td><td>0</td><td>CV</td><td>CT 투영 학습임</td></tr>
<tr><td>472</td><td><a href='https://arxiv.org/abs/2612.12596'>Useful Complementarity in Vehicle Re-Identification: Accuracy and Computational Cost</a></td><td>8</td><td>0</td><td>CV</td><td>차량 재식별임</td></tr>
<tr><td>473</td><td><a href='https://arxiv.org/abs/2612.12627'>TopoPath-Zero: Topology-Constrained Multi-Vision-Language Reasoning for Label-Free Histopathology Tissue Segmentation</a></td><td>8</td><td>0</td><td>CV</td><td>병리 분할임</td></tr>
<tr><td>474</td><td><a href='https://arxiv.org/abs/2612.12650'>HiFuse: A Hierarchical Visual Fusion Framework for Unified EEG Visual Decoding</a></td><td>8</td><td>0</td><td>CV</td><td>EEG 디코딩임</td></tr>
<tr><td>475</td><td><a href='https://arxiv.org/abs/2612.12699'>Saliency-Constrained Feature-domain Unfolding Network for Infrared-Visible Image Fusion</a></td><td>8</td><td>0</td><td>CV</td><td>영상 융합임</td></tr>
<tr><td>476</td><td><a href='https://arxiv.org/abs/2612.12735'>Generalized Radon Space: Unified Projection Representation Across CT Geometries</a></td><td>8</td><td>0</td><td>CV</td><td>CT geometry 표현임</td></tr>
<tr><td>477</td><td><a href='https://arxiv.org/abs/2612.12748'>Beyond Intelligibility: Minute-Long Lip-to-Speech</a></td><td>8</td><td>0</td><td>Video</td><td>lip-to-speech임</td></tr>
<tr><td>478</td><td><a href='https://arxiv.org/abs/2612.12808'>vEM-Bench: An End-to-End Agent Benchmark for Cellular Ultrastructure Analysis from Voxels to Conclusions</a></td><td>8</td><td>0</td><td>Multimodal</td><td>현미경 agent benchmark임</td></tr>
<tr><td>479</td><td><a href='https://arxiv.org/abs/2612.12809'>R$^2$UHD: Closing the Context-Detail Reciprocal Refinement Loop for Lightweight UHD Image Restoration</a></td><td>8</td><td>0</td><td>CV</td><td>UHD 복원임</td></tr>
<tr><td>480</td><td><a href='https://arxiv.org/abs/2612.12811'>IAPure: Rethinking Purification-Resistant Personalization Defenses via Identity-Aware Diffusion Purification</a></td><td>8</td><td>0</td><td>CV</td><td>개인화 방어임</td></tr>
<tr><td>481</td><td><a href='https://arxiv.org/abs/2612.12872'>Alters: Unifying Remote Sensing Generation and Dense Prediction via Image Editing</a></td><td>8</td><td>0</td><td>CV</td><td>원격탐사 생성임</td></tr>
<tr><td>482</td><td><a href='https://arxiv.org/abs/2612.13028'>PinMix: Image-Guided Coordinate-based Fusion of Geospatial Foundation Representations</a></td><td>8</td><td>0</td><td>CV</td><td>지리 표현 융합임</td></tr>
<tr><td>483</td><td><a href='https://arxiv.org/abs/2612.13194'>TokenBrush: Feed-Forward Gaussian Avatar Stylization via Token Modulation</a></td><td>8</td><td>0</td><td>3D Vision</td><td>아바타 스타일화임</td></tr>
<tr><td>484</td><td><a href='https://arxiv.org/abs/2612.13460'>Vision-language models as zero-shot annotators for animal pose estimation</a></td><td>8</td><td>0</td><td>CV</td><td>동물 포즈 주석임</td></tr>
<tr><td>485</td><td><a href='https://arxiv.org/abs/2612.11731'>Physics-informed unit-normalized selective embedding with harmonic loss for fault identification using vibration and acoustic signals</a></td><td>8</td><td>0</td><td>LG</td><td>유도전동기 진동 기반 고장 진단임. 로봇 무관함</td></tr>
<tr><td>486</td><td><a href='https://arxiv.org/abs/2612.11751'>Let the Reranker Read the Judgment: Long Query-Focused Evidence and a Query-Adaptive Mixture of Experts for Legal Retrieval</a></td><td>8</td><td>0</td><td>NLP</td><td>법률 검색 reranker 개선임. 로봇 무관함</td></tr>
<tr><td>487</td><td><a href='https://arxiv.org/abs/2612.11762'>Accelerating Streaming Data for AI with an Intelligent Memory Fabric</a></td><td>8</td><td>0</td><td>LG</td><td>스트리밍 데이터 ingestion용 memory fabric 시스템임. 로봇 무관함</td></tr>
<tr><td>488</td><td><a href='https://arxiv.org/abs/2612.11772'>Congestion Forecasting (Actionably) Revisited: Limitations of Deep Learning and Potential of LLM-as-Data-Scientist</a></td><td>8</td><td>0</td><td>LG</td><td>휴일 혼잡 예측에서 LLM을 data scientist로 씀. 로봇 무관함</td></tr>
<tr><td>489</td><td><a href='https://arxiv.org/abs/2612.11860'>Neural Switch Optimization in Power Grids</a></td><td>8</td><td>0</td><td>LG</td><td>전력망 switch 최적화용 neural 모델임. 로봇 무관함</td></tr>
<tr><td>490</td><td><a href='https://arxiv.org/abs/2612.11962'>Computing an Accuracy-Complexity Tradeoff Frontier of Sum-of-Rules Models</a></td><td>8</td><td>0</td><td>LG</td><td>sum-of-rules 모델 정확도-복잡도 frontier 계산임. 로봇 무관함</td></tr>
<tr><td>491</td><td><a href='https://arxiv.org/abs/2612.12026'>A Small-Model Approach to Zero-Shot Perturbation Response Prediction</a></td><td>8</td><td>0</td><td>LG</td><td>유전자 교란 반응 예측용 소형 모델임. 로봇 무관함</td></tr>
<tr><td>492</td><td><a href='https://arxiv.org/abs/2612.12168'>LabEvolve: Evidence-Driven Program Evolution for Quantum Circuit Compilation</a></td><td>8</td><td>0</td><td>LG</td><td>양자 회로 컴파일용 program evolution임. 로봇 무관함</td></tr>
<tr><td>493</td><td><a href='https://arxiv.org/abs/2612.12226'>PM1: A Multimodal Foundation Model for Genomes, Phenotypes, and Images at Biobank Scale</a></td><td>8</td><td>0</td><td>Multimodal</td><td>유전체/영상 biobank foundation model임. 로봇 무관함</td></tr>
<tr><td>494</td><td><a href='https://arxiv.org/abs/2612.12285'>TempoSteer: Learning to Compose Time with Lexical Direction Steering for LLM-Based Time Series Forecasting</a></td><td>8</td><td>0</td><td>LG</td><td>LLM 기반 시계열 예측 steering임. 로봇 무관함</td></tr>
<tr><td>495</td><td><a href='https://arxiv.org/abs/2612.12423'>Vista: A Detect-then-Verify Framework for Zero-Shot Multivariate Time Series Anomaly Detection</a></td><td>8</td><td>0</td><td>LG</td><td>시계열 이상 탐지 detect-then-verify임. 로봇 무관함</td></tr>
<tr><td>496</td><td><a href='https://arxiv.org/abs/2612.12469'>D-Mapper: A Diffusion-based Framework for Aligning Assignment and Optimization Spaces in Integer Program Solution Generation</a></td><td>8</td><td>0</td><td>LG</td><td>정수 계획 해 생성용 diffusion임. 로봇 무관함</td></tr>
<tr><td>497</td><td><a href='https://arxiv.org/abs/2612.12503'>FalOTS: Orthogonal Target-Aware SAM for Federated Active Learning Under Global Class Imbalance</a></td><td>8</td><td>0</td><td>CV</td><td>federated active learning 클래스 불균형임. 로봇 무관함</td></tr>
<tr><td>498</td><td><a href='https://arxiv.org/abs/2612.12572'>From Generalization to Adaptation: Rolling-Origin Subject-Specific Continual Learning for EEG Foundation Models</a></td><td>8</td><td>0</td><td>LG</td><td>EEG foundation model continual learning임. 로봇 무관함</td></tr>
<tr><td>499</td><td><a href='https://arxiv.org/abs/2612.12678'>Nothing to Attend To: Redundancy, Not Synergy, in Multimodal Molecular Property Prediction</a></td><td>8</td><td>0</td><td>LG</td><td>분자 성질 예측 multimodal 중복성 분석임. 로봇 무관함</td></tr>
<tr><td>500</td><td><a href='https://arxiv.org/abs/2612.12686'>Laplacian Moment Features for Graph Neural Networks with Applications to Telecommunications Fraud Detection</a></td><td>8</td><td>0</td><td>LG</td><td>통신 사기 탐지용 GNN 특징임. 로봇 무관함</td></tr>
<tr><td>501</td><td><a href='https://arxiv.org/abs/2612.12720'>VESPER: Variable-Specific Regularization for Enhancing Predictive Performance in Tabular Deep Learning</a></td><td>8</td><td>0</td><td>LG</td><td>tabular DL 변수별 regularization임. 로봇 무관함</td></tr>
<tr><td>502</td><td><a href='https://arxiv.org/abs/2612.12770'>Duet: Physics-Inspired Dual-Stream Recurrent Learning for Coupled Pressure-Velocity Fields</a></td><td>8</td><td>0</td><td>LG</td><td>CFD 압력-속도 장 학습임. 로봇 무관함</td></tr>
<tr><td>503</td><td><a href='https://arxiv.org/abs/2612.12855'>When Early Gains Mislead: Distributional Warmup, Checkpoints, and the Risk of Choosing a Training Regime</a></td><td>8</td><td>0</td><td>LG</td><td>distributional warmup 효과 분석임. 로봇 무관함</td></tr>
<tr><td>504</td><td><a href='https://arxiv.org/abs/2612.12938'>Sharp Minimax Regret for General Classes with Unbounded Weights</a></td><td>8</td><td>0</td><td>LG</td><td>online learning minimax regret 이론임. 로봇 무관함</td></tr>
<tr><td>505</td><td><a href='https://arxiv.org/abs/2612.13030'>Native Sparse Time Attention for High-Dimensional Multivariate Forecasting</a></td><td>8</td><td>0</td><td>LG</td><td>시계열 sparse attention임. 로봇 무관함</td></tr>
<tr><td>506</td><td><a href='https://arxiv.org/abs/2612.13138'>ReHedge: Replay-Enhanced Hedge for Active Learning Under Audited Annotation Budgets on Imbalanced Drifting Streams</a></td><td>8</td><td>0</td><td>LG</td><td>불균형 스트림 active learning임. 로봇 무관함</td></tr>
<tr><td>507</td><td><a href='https://arxiv.org/abs/2612.13486'>Knowing or Deferring? Decomposing Subject-Level Sycophancy in LLMs</a></td><td>8</td><td>0</td><td>NLP</td><td>LLM sycophancy 분해임. 로봇 무관함</td></tr>
<tr><td>508</td><td><a href='https://arxiv.org/abs/2612.13581'>Label noise improves implicit regularization in linear networks for matrix sensing</a></td><td>8</td><td>0</td><td>LG</td><td>label noise와 implicit regularization 이론임. 로봇 무관함</td></tr>
<tr><td>509</td><td><a href='https://arxiv.org/abs/2612.13597'>TimeH2O: A Foundation Model for Time Series Forecasting</a></td><td>8</td><td>0</td><td>LG</td><td>시계열 foundation model임. 로봇 무관함</td></tr>
<tr><td>510</td><td><a href='https://arxiv.org/abs/2612.13610'>TS-ICL v2: A Continuous Time Series Foundation Model for Forecasting, Imputation and Classification</a></td><td>8</td><td>0</td><td>LG</td><td>시계열 foundation model v2임. 로봇 무관함</td></tr>
<tr><td>511</td><td><a href='https://arxiv.org/abs/2612.13673'>Measuring How AI Agents Persuade and Negotiate: Outcome-Grounded Process Evaluation of Strategic Dialogue</a></td><td>8</td><td>0</td><td>NLP</td><td>AI 설득/협상 평가임. 로봇 무관함</td></tr>
<tr><td>512</td><td><a href='https://arxiv.org/abs/2612.12091'>BRIDGE: A Bias Register-Integrated Dataset for Generalized Evaluation of LLM Bias Detection</a></td><td>8</td><td>0</td><td>NLP</td><td>LLM 편향 탐지 데이터셋임 로봇과 무관함</td></tr>
<tr><td>513</td><td><a href='https://arxiv.org/abs/2612.12130'>How robust are MedGemma 2&#x27;s medical gains? An independent, contamination-aware audit against its own base model</a></td><td>8</td><td>0</td><td>NLP</td><td>MedGemma 독립 감사임 로봇과 무관함</td></tr>
<tr><td>514</td><td><a href='https://arxiv.org/abs/2612.12131'>Cekura Bench: Benchmarking Realtime Voice Agents Under Cue-Anchored Perturbations</a></td><td>8</td><td>0</td><td>NLP</td><td>음성 agent benchmark임 로봇과 무관함</td></tr>
<tr><td>515</td><td><a href='https://arxiv.org/abs/2612.12193'>Discourse Boundaries Shape Context Retrieval in Language Models</a></td><td>8</td><td>0</td><td>NLP</td><td>담화 경계 맥락 검색 분석임 로봇과 무관함</td></tr>
<tr><td>516</td><td><a href='https://arxiv.org/abs/2612.12206'>Constraining Autoregressive Language Models to Attested Token Transitions with a Corpus-Built Graph</a></td><td>8</td><td>0</td><td>NLP</td><td>말뭉치 그래프로 생성 제약함 로봇과 무관함</td></tr>
<tr><td>517</td><td><a href='https://arxiv.org/abs/2612.12212'>DepMem: Reusable Dependency Memory for Syntax-Conditioned Lexical Reconstruction</a></td><td>8</td><td>0</td><td>NLP</td><td>의존 memory 어휘 복원임 로봇과 무관함</td></tr>
<tr><td>518</td><td><a href='https://arxiv.org/abs/2612.12287'>DGTune: Dynamic Hierarchical Gradient Aggregation for Multi-Dimensional Tutor Model Optimization</a></td><td>8</td><td>0</td><td>NLP</td><td>튜터 모델 최적화임 로봇과 무관함</td></tr>
<tr><td>519</td><td><a href='https://arxiv.org/abs/2612.12290'>textGrain: Entropy-Calibrated Watermarking for Language Model Text</a></td><td>8</td><td>0</td><td>NLP</td><td>텍스트 워터마킹임 로봇과 무관함</td></tr>
<tr><td>520</td><td><a href='https://arxiv.org/abs/2612.12404'>Constraint Lifecycle Tracking for Multi-Turn Instruction Following in Large Language Models</a></td><td>8</td><td>0</td><td>NLP</td><td>다중 턴 제약 추적임 로봇과 무관함</td></tr>
<tr><td>521</td><td><a href='https://arxiv.org/abs/2612.12407'>Argument Strength at Scale: Bayesian Relevance vs. Conditional Probability in Large Language Models</a></td><td>8</td><td>0</td><td>NLP</td><td>LLM 확률의 논증 강도 분석임 로봇과 무관함</td></tr>
<tr><td>522</td><td><a href='https://arxiv.org/abs/2612.12426'>Does Bias Jump at the Modality Boundary in LLM-based ASR?</a></td><td>8</td><td>0</td><td>NLP</td><td>LLM ASR 편향 분석임 로봇과 무관함</td></tr>
<tr><td>523</td><td><a href='https://arxiv.org/abs/2612.12439'>GuardMem: A Risk-Aware Gated Long-Term Memory System for IoT Edge Agents</a></td><td>8</td><td>0</td><td>NLP</td><td>IoT 엣지 agent memory임 로봇과 무관함</td></tr>
<tr><td>524</td><td><a href='https://arxiv.org/abs/2612.12449'>ReCAT: Recalibrating LLM Confidence on African-Language Tasks</a></td><td>8</td><td>0</td><td>NLP</td><td>아프리카 언어 confidence 보정임 로봇과 무관함</td></tr>
<tr><td>525</td><td><a href='https://arxiv.org/abs/2612.12515'>Stockmark-OCR: Failure-Driven Render-as-Annotation Synthesis with Verifiable Preference and Policy Optimization for Complex Japanese Documents</a></td><td>8</td><td>0</td><td>NLP</td><td>일본어 OCR 모델임 로봇과 무관함</td></tr>
<tr><td>526</td><td><a href='https://arxiv.org/abs/2612.12552'>Influence Is Not Support: Detect Disagreement, Verify Support in Retrieval-Gated Medical QA</a></td><td>8</td><td>0</td><td>NLP</td><td>의료 QA 검색 게이트 분석임 로봇과 무관함</td></tr>
<tr><td>527</td><td><a href='https://arxiv.org/abs/2612.12564'>LLM Memory After Source Revocation: Claim Persistence and Targeted Invalidation in RAG</a></td><td>8</td><td>0</td><td>NLP</td><td>RAG 출처 철회 후 memory 분석임 로봇과 무관함</td></tr>
<tr><td>528</td><td><a href='https://arxiv.org/abs/2612.12570'>E-CONAN for Textual Generative Models Evaluation, SAMER as a Case Study</a></td><td>8</td><td>0</td><td>NLP</td><td>텍스트 간소화 평가임 로봇과 무관함</td></tr>
<tr><td>529</td><td><a href='https://arxiv.org/abs/2612.12583'>PatientLM: Controllable Patient Simulation for Interactive Medical Evaluation and Training</a></td><td>8</td><td>0</td><td>NLP</td><td>환자 시뮬레이션임 로봇과 무관함</td></tr>
<tr><td>530</td><td><a href='https://arxiv.org/abs/2612.12649'>RADI: Reasoning Anchor Guided Implicit Chain-of-Thought Distillation for Conversational Stance Detection</a></td><td>8</td><td>0</td><td>NLP</td><td>대화 입장 탐지 증류임 로봇과 무관함</td></tr>
<tr><td>531</td><td><a href='https://arxiv.org/abs/2612.13471'>nanoMaternalPFN: A Family of Efficient Lightweight Tabular Foundation Models for Maternal and Perinatal Health Prediction</a></td><td>8</td><td>0</td><td>LG</td><td>산모 건강 예측용 초소형 tabular foundation model임. 정확도는 TabPFN과 비슷한 수준이고 응용이 좁음</td></tr>
<tr><td>532</td><td><a href='https://arxiv.org/abs/2612.13614'>Heimdal: A PII Masking Model That Outperforms OpenAI&#x27;s Privacy Filter and GLiNER2</a></td><td>8</td><td>0</td><td>NLP</td><td>다국어 PII 마스킹 모델 Heimdal임. 벤치마크 비교는 있으나 모두 합성 데이터이고 응용 제품 성격임</td></tr>
<tr><td>533</td><td><a href='https://arxiv.org/abs/2612.11759'>Trustworthy LLMs for Healthcare: Benchmarking Clinical Safety, Empathy, and Sycophancy</a></td><td>8</td><td>0</td><td>NLP</td><td>의료 챗봇의 안전·공감·sycophancy를 평가하는 지표 틀임. 로봇과 무관하고 새 방법 기여가 약함</td></tr>
<tr><td>534</td><td><a href='https://arxiv.org/abs/2612.12036'>From Chatbots to Traffic Controllers: The Evolution of Large Language Models in Transportation Systems Management and Operations</a></td><td>8</td><td>0</td><td>NLP</td><td>교통 운영에서 LLM의 역할을 Chatbot·Predictor·Controller로 나눈 서술형 리뷰임. 방법 기여가 없고 로봇과 무관함</td></tr>
<tr><td>535</td><td><a href='https://arxiv.org/abs/2612.12118'>The MIT AI Systems Dataset: Environmental, Compute, and Workload Traces</a></td><td>8</td><td>0</td><td>LG</td><td>슈퍼컴퓨터 시설의 전력·냉각·워크로드 trace 데이터셋임. 시스템 자료 공개이고 로봇과 무관함</td></tr>
<tr><td>536</td><td><a href='https://arxiv.org/abs/2612.12523'>Tool-Prune: Calibrated Schema Pruning, Sub-Millisecond Offline Quantized Retrieval, and Confidence-Gated Tool Routing for AI Agents</a></td><td>8</td><td>0</td><td>NLP</td><td>MCP 도구 스키마를 줄이는 Tool-Prune 라이브러리임. 엔지니어링 도구이고 연구 기여가 약함</td></tr>
<tr><td>537</td><td><a href='https://arxiv.org/abs/2612.12637'>Mechanism-Aware Cognitive Recalibration for Cold-Start Cognitive Diagnosis</a></td><td>8</td><td>0</td><td>LG</td><td>교육용 cognitive diagnosis의 문제 cold-start를 LLM 의미 재보정으로 푸는 MACR임. 교육 도메인 응용임</td></tr>
<tr><td>538</td><td><a href='https://arxiv.org/abs/2612.12909'>FrontierEcon: Can AI Agents Meet the Standards of Economics&#x27; Top Five Journals?</a></td><td>8</td><td>0</td><td>NLP</td><td>경제학 상위 학술지 연구를 agent가 재현하는지 보는 FrontierEcon 벤치마크임. 도메인 평가이고 로봇과 무관함</td></tr>
<tr><td>539</td><td><a href='https://arxiv.org/abs/2612.13230'>Evidence-State-Guided LLM Agent for Planetary Gear Fault Diagnosis</a></td><td>8</td><td>0</td><td>NLP</td><td>유성기어 고장 진단에 LLM agent를 쓴 사례 연구임. 5개 사례의 타당성 확인 수준임</td></tr>
<tr><td>540</td><td><a href='https://arxiv.org/abs/2612.13278'>Availability-Adaptive Scheduling for Collaborative Edge Domain Adaptation under Intermittent Participation</a></td><td>8</td><td>0</td><td>LG</td><td>온디바이스 federated 학습에서 참여 가용성을 고려한 client 스케줄링 AAS임. 금융 코드 학습 한정의 좁은 응용임</td></tr>
<tr><td>541</td><td><a href='https://arxiv.org/abs/2612.13369'>When Negative Triples Aren&#x27;t Completely False: A Schema Injection Approach for Link Prediction</a></td><td>8</td><td>0</td><td>LG</td><td>지식 그래프 link prediction에서 schema와 맞는 negative triple에 부분 진실값을 주는 손실임. 좁은 도메인의 손실 변형임</td></tr>
<tr><td>542</td><td><a href='https://arxiv.org/abs/2612.12661'>cbias: A Unified Toolkit for Benchmarking Contextual Biasing in ASR</a></td><td>7</td><td>0</td><td>NLP</td><td>ASR 도구임 로봇과 무관함</td></tr>
<tr><td>543</td><td><a href='https://arxiv.org/abs/2612.12664'>Who Translated the Buddha&#x27;s Word? TripitakaBench: Attributing, Dating, and Classifying a Millennium of Chinese Sutras</a></td><td>7</td><td>0</td><td>NLP</td><td>불경 번역 benchmark임 로봇과 무관함</td></tr>
<tr><td>544</td><td><a href='https://arxiv.org/abs/2612.12757'>Can LLM Interviewers Hear What Is Not Said: A Benchmark and Human Interview Corpus for Deep Listening</a></td><td>7</td><td>0</td><td>NLP</td><td>인터뷰 LLM benchmark임 로봇과 무관함</td></tr>
<tr><td>545</td><td><a href='https://arxiv.org/abs/2612.12758'>Do Empathy Rewards Reflect Real Users?</a></td><td>7</td><td>0</td><td>NLP</td><td>공감 reward 검증임 로봇과 무관함</td></tr>
<tr><td>546</td><td><a href='https://arxiv.org/abs/2612.12803'>Self-Guided Unsupervised Contrastive Learning for Extreme Zero-Shot Text Classification</a></td><td>7</td><td>0</td><td>NLP</td><td>제로샷 텍스트 분류임 로봇과 무관함</td></tr>
<tr><td>547</td><td><a href='https://arxiv.org/abs/2612.12830'>LLM Sycophancy Follows Who Claims to Know, Not Who Is Judged to Know</a></td><td>7</td><td>0</td><td>NLP</td><td>LLM sycophancy 분석임 로봇과 무관함</td></tr>
<tr><td>548</td><td><a href='https://arxiv.org/abs/2612.12906'>Ermis Voice: Listening and Turn-Boundary Control for CPU-Based Telephone Voice Agents</a></td><td>7</td><td>0</td><td>NLP</td><td>CPU 음성 agent임 로봇과 무관함</td></tr>
<tr><td>549</td><td><a href='https://arxiv.org/abs/2612.12922'>Do AI Reviewers Converge? Diversity Collapse in Model-Generated Peer Review</a></td><td>7</td><td>0</td><td>NLP</td><td>AI 리뷰 다양성 붕괴 분석임 로봇과 무관함</td></tr>
<tr><td>550</td><td><a href='https://arxiv.org/abs/2612.12935'>Syllable-based Tokenization Improves Robustness for Atypical Speech</a></td><td>7</td><td>0</td><td>NLP</td><td>음절 토큰화 ASR임 로봇과 무관함</td></tr>
<tr><td>551</td><td><a href='https://arxiv.org/abs/2612.12945'>SORU: Decoupled-Subtraction Unlearning for Text Sequences in Post-Activation Space</a></td><td>7</td><td>0</td><td>NLP</td><td>텍스트 unlearning임 로봇과 무관함</td></tr>
<tr><td>552</td><td><a href='https://arxiv.org/abs/2612.12950'>A Rank-Level Attribution Analysis for Log-Prob-Based Hallucination Detection</a></td><td>7</td><td>0</td><td>NLP</td><td>환각 탐지 분석임 로봇과 무관함</td></tr>
<tr><td>553</td><td><a href='https://arxiv.org/abs/2612.12952'>Explainable Hallucination Detection for Critical Token Identification Based on Log-probs</a></td><td>7</td><td>0</td><td>NLP</td><td>환각 탐지 설명임 로봇과 무관함</td></tr>
<tr><td>554</td><td><a href='https://arxiv.org/abs/2612.13026'>Sense-Based Annotation of Geographical Nouns in Ancient Greek and Latin: A Diachronic Study with LLMs</a></td><td>7</td><td>0</td><td>NLP</td><td>고대 지명 주석임 로봇과 무관함</td></tr>
<tr><td>555</td><td><a href='https://arxiv.org/abs/2612.13115'>Bridging Local and Global Knowledge Gap: An LLM Augmented Dual-Scale Graph Learning Framework for Joint Information Extraction</a></td><td>7</td><td>0</td><td>NLP</td><td>정보 추출 그래프 학습임 로봇과 무관함</td></tr>
<tr><td>556</td><td><a href='https://arxiv.org/abs/2612.13159'>From Supervision Scarcity to Scalable Practice: Structured LLM Feedback for Resistance-Aware Counselor Training</a></td><td>7</td><td>0</td><td>NLP</td><td>상담 훈련 피드백임 로봇과 무관함</td></tr>
<tr><td>557</td><td><a href='https://arxiv.org/abs/2612.13188'>Micro-Perturb: An Automated Perturbation-Based Framework for Evaluating LLMs on Table-Text Weakness Detection</a></td><td>7</td><td>0</td><td>NLP</td><td>표-텍스트 약점 탐지 평가임 로봇과 무관함</td></tr>
<tr><td>558</td><td><a href='https://arxiv.org/abs/2612.13262'>Evaluating Multilingual Sycophancy in Frontier Large Language Models</a></td><td>7</td><td>0</td><td>NLP</td><td>다국어 sycophancy 평가임 로봇과 무관함</td></tr>
<tr><td>559</td><td><a href='https://arxiv.org/abs/2612.13263'>VoxNexus-MT-0.6B: Compact Multilingual Translation from Structural Compression to Ultra-Low Bits</a></td><td>7</td><td>0</td><td>NLP</td><td>다국어 번역 모델 압축임 로봇과 무관함</td></tr>
<tr><td>560</td><td><a href='https://arxiv.org/abs/2612.13280'>Classify by Position, Not by Label: Deploying an LLM Pipeline to Make US Early Learning Standards Machine-Readable</a></td><td>7</td><td>0</td><td>NLP</td><td>교육 표준 LLM 파이프라인임 로봇과 무관함</td></tr>
<tr><td>561</td><td><a href='https://arxiv.org/abs/2612.13295'>Characterizing the Geometric and Temporal Organization of Emotion in Neural Representation Spaces</a></td><td>7</td><td>0</td><td>NLP</td><td>감정 표현 기하 분석임 로봇과 무관함</td></tr>
<tr><td>562</td><td><a href='https://arxiv.org/abs/2612.13362'>Hyperbolic Embedding Layers for Language Modeling</a></td><td>7</td><td>0</td><td>NLP</td><td>쌍곡 임베딩 LM임 로봇과 무관함</td></tr>
<tr><td>563</td><td><a href='https://arxiv.org/abs/2612.13386'>Watch Your Norms: On Test-Time Expert Reduction in Multilingual MoEs</a></td><td>7</td><td>0</td><td>NLP</td><td>MoE expert 감소 분석임 로봇과 무관함</td></tr>
<tr><td>564</td><td><a href='https://arxiv.org/abs/2612.12058'>Toward Snake-Like Magnetic Microrobots: Fabrication and Assembly of Rigid-Jointed and Compliant Modular Chains</a></td><td>6</td><td>2</td><td>Hardware</td><td>자성 마이크로로봇 제작·조립 공학 위주이고 학습 요소가 없음</td></tr>
<tr><td>565</td><td><a href='https://arxiv.org/abs/2612.13415'>Division of labour in soft electrostatic muscles</a></td><td>6</td><td>1</td><td>Hardware</td><td>soft 정전기 근육 액추에이터임</td></tr>
<tr><td>566</td><td><a href='https://arxiv.org/abs/2612.12362'>Adaptive Traffic Signal Control at the Pingit Intersection: A Comparative Study of Deep Q-Network and Deep Deterministic Policy Gradient Methods</a></td><td>6</td><td>1</td><td>RL</td><td>교차로 신호 제어에서 DQN과 DDPG를 비교함. 기존 알고리즘의 단순 적용이고 대기열 감소가 21%에 그침</td></tr>
<tr><td>567</td><td><a href='https://arxiv.org/abs/2612.12444'>From Prompt Engineering to Context Engineering: A Practical Guide for Contemporary AI Tools</a></td><td>6</td><td>1</td><td>NLP</td><td>context engineering을 정리한 사용자용 실무 가이드임. 연구 기여가 없고 서술형 글임</td></tr>
<tr><td>568</td><td><a href='https://arxiv.org/abs/2612.11748'>A Comparative Analysis of Few-Shot Learning Models for Text-Based Diagnosis of Crop Pests and Diseases in Ghana</a></td><td>6</td><td>0</td><td>NLP</td><td>가나 작물 병해 few-shot 비교 분석임. 로봇 무관함</td></tr>
<tr><td>569</td><td><a href='https://arxiv.org/abs/2612.11847'>Model underspecification contributes considerable uncertainty to explainable AI attributions of western U.S. water scarcity</a></td><td>6</td><td>0</td><td>LG</td><td>서부 미국 물 부족 XAI 불확실성 분석임. 로봇 무관함</td></tr>
<tr><td>570</td><td><a href='https://arxiv.org/abs/2612.12176'>SOUR: Scaling Synthetic Data for Small Molecule Structure Elucidation via Train- and Test-Time Guidance</a></td><td>6</td><td>0</td><td>LG</td><td>소분자 구조 규명용 합성 데이터임. 로봇 무관함</td></tr>
<tr><td>571</td><td><a href='https://arxiv.org/abs/2612.12687'>Graph-Aware Subspace Clustering for Near-Infrared Spectrometer Analysis</a></td><td>6</td><td>0</td><td>LG</td><td>근적외선 분광기 subspace clustering임. 로봇 무관함</td></tr>
<tr><td>572</td><td><a href='https://arxiv.org/abs/2612.12730'>FedCMK: Prototype-Guided Classifier Training and Residual Correction for Label-Skewed Federated Learning in IoT</a></td><td>6</td><td>0</td><td>LG</td><td>IoT federated learning 분류기 보정임. 로봇 무관함</td></tr>
<tr><td>573</td><td><a href='https://arxiv.org/abs/2612.12883'>RouteNAM: Source-Attributed Additive Probabilistic Forecasting on Dynamic Graphs</a></td><td>6</td><td>0</td><td>LG</td><td>동적 그래프 확률 예측임. 로봇 무관함</td></tr>
<tr><td>574</td><td><a href='https://arxiv.org/abs/2612.12941'>Advancing broad learning through structured feature generation</a></td><td>6</td><td>0</td><td>LG</td><td>broad learning 특징 생성임. 로봇 무관함</td></tr>
<tr><td>575</td><td><a href='https://arxiv.org/abs/2612.13300'>Structure-Aware Semi-Supervised Learning for Multiple Novel Classes</a></td><td>6</td><td>0</td><td>LG</td><td>novel class 반지도 학습임. 로봇 무관함</td></tr>
<tr><td>576</td><td><a href='https://arxiv.org/abs/2612.13503'>CISMix: Channel-Independent Encoding and Support-Aware Channel Mixing for Irregular Time Series Forecasting</a></td><td>6</td><td>0</td><td>LG</td><td>불규칙 시계열 예측임. 로봇 무관함</td></tr>
<tr><td>577</td><td><a href='https://arxiv.org/abs/2612.11742'>Reflex-Guard: A Low-Latency Guardrail for LLM Prompt Safety Using Dense Semantic Embeddings</a></td><td>6</td><td>0</td><td>NLP</td><td>LLM 프롬프트 안전 guardrail임 로봇과 무관함</td></tr>
<tr><td>578</td><td><a href='https://arxiv.org/abs/2612.11744'>Where Decisions End and Generation Begins: Discriminative Decision Primitives for Medical Agents</a></td><td>6</td><td>0</td><td>NLP</td><td>의료 에이전트 결정 primitive임 로봇과 무관함</td></tr>
<tr><td>579</td><td><a href='https://arxiv.org/abs/2612.11745'>Decision Models on Bengali: Accuracy, Calibration and Robustness to Romanization</a></td><td>6</td><td>0</td><td>NLP</td><td>벵골어 decision model 평가임 로봇과 무관함</td></tr>
<tr><td>580</td><td><a href='https://arxiv.org/abs/2612.11774'>Agents in the Archive: Does an Agentic Loop Improve LLM Transcription and Extraction of Historical Print?</a></td><td>6</td><td>0</td><td>NLP</td><td>역사 문서 전사용 agent 루프 평가임 로봇과 무관함</td></tr>
<tr><td>581</td><td><a href='https://arxiv.org/abs/2612.11784'>Interpretable Specifications for Sequential Refinement of LLM Output</a></td><td>6</td><td>0</td><td>NLP</td><td>LLM 출력 반복 개선 명세임 로봇과 무관함</td></tr>
<tr><td>582</td><td><a href='https://arxiv.org/abs/2612.11785'>fihrIA-ASR: State-of-the-Art Speech Recognition and Semantic Evaluation for Moroccan Darija</a></td><td>6</td><td>0</td><td>NLP</td><td>모로코 방언 음성 인식임 로봇과 무관함</td></tr>
<tr><td>583</td><td><a href='https://arxiv.org/abs/2612.11810'>Coreference Signals in Pretrained Language Model Attention</a></td><td>6</td><td>0</td><td>NLP</td><td>attention의 coreference 신호 분석임</td></tr>
<tr><td>584</td><td><a href='https://arxiv.org/abs/2612.11765'>Agent-Driven RTL Optimization Under Constrained Interaction: An Evidence-Audited Study of Candidate Evaluation and Physical-Design Outcomes</a></td><td>6</td><td>0</td><td>LG</td><td>LLM agent로 FSM RTL 타이밍을 고치려 한 탐색 연구임. 인과 주장도 성립하지 못했고 완주한 run이 1개뿐임</td></tr>
<tr><td>585</td><td><a href='https://arxiv.org/abs/2612.11826'>Orthogonal Scaling in Agentic AI: Why a 0.8B Small Language Model in the YPipe Full-Stack Neuro-Symbolic AI Platform Outperforms 70B-671B LLMs on Safety Guardrails</a></td><td>6</td><td>0</td><td>NLP</td><td>0.8B 모델과 symbolic 검증이 70B 이상 LLM을 안전 guardrail에서 앞선다는 주장임. 자체 플랫폼 홍보 성격이 강하고 비교가 공정하지 않음</td></tr>
<tr><td>586</td><td><a href='https://arxiv.org/abs/2612.11929'>Sparse Graph Signal Reconstruction and Interpretable Spectral Clustering via Generalized L1 Tikhonov Regularization on Complex Networks</a></td><td>6</td><td>0</td><td>LG</td><td>상수도망 압력 신호를 graph Tikhonov 정규화로 복원함. 고전적 신호처리 응용이고 로봇과 무관함</td></tr>
<tr><td>587</td><td><a href='https://arxiv.org/abs/2612.12392'>Measuring What Matters: Introducing LLM-as-a-Judge Metrics for Ambient Medical AI Scribe</a></td><td>6</td><td>0</td><td>NLP</td><td>의료 대화 전사의 임상적 오류를 LLM judge로 재는 지표 CMWE·CMFE임. 응용 지표이고 로봇과 무관함</td></tr>
<tr><td>588</td><td><a href='https://arxiv.org/abs/2612.12539'>Nullspan: Single-Pass Grounded Extraction, Calibrated Abstention, and Tree-Isolated 8K Typed Decisions with Zero Output Tokens</a></td><td>6</td><td>0</td><td>NLP</td><td>encoder 한 번 통과로 JSON 추출을 하는 Nullspan임. 자체 벤치마크 중심의 제품형 보고임</td></tr>
<tr><td>589</td><td><a href='https://arxiv.org/abs/2612.12901'>Good Solutions Are Not Always Worth Expanding: Beyond Current-Front Selection in Pareto Rule-Set Search</a></td><td>6</td><td>0</td><td>LG</td><td>Pareto rule-set 탐색의 parent 선택 방식을 고친 InTimeRS임. 좁은 탐색 알고리즘의 개선임</td></tr>
<tr><td>590</td><td><a href='https://arxiv.org/abs/2612.13080'>False-Green-Aware AI Triage for Pedestrian Head-Protection CAE in Early Vehicle Design</a></td><td>6</td><td>0</td><td>LG</td><td>차량 후드 보행자 머리 충격 CAE 사전 선별 surrogate임. 단일 OEM 22대 데이터의 산업 응용임</td></tr>
<tr><td>591</td><td><a href='https://arxiv.org/abs/2612.12329'>Enhancing Shower Independence Through Pseudo-Static Balancing and Accessible Tactile Controls</a></td><td>5</td><td>1</td><td>Assistive</td><td>샤워 보조 장치 설계임. 연구 기여 약함</td></tr>
<tr><td>592</td><td><a href='https://arxiv.org/abs/2612.12671'>A Lightweight, Low-power-cost Rotary Electroadhesive Clutch for Wearable Devices</a></td><td>5</td><td>1</td><td>Hardware</td><td>웨어러블 정전기 클러치 하드웨어임</td></tr>
<tr><td>593</td><td><a href='https://arxiv.org/abs/2612.12258'>Gaze as Images: Evaluating Frozen Vision-Language Encoders for Distinguishing Autism Subgroups by IQ</a></td><td>5</td><td>0</td><td>Multimodal</td><td>자폐 시선 분류임</td></tr>
<tr><td>594</td><td><a href='https://arxiv.org/abs/2612.12451'>From the Inside Out: Realistic Finger Vein Generation via 3D Identity Modeling</a></td><td>5</td><td>0</td><td>CV</td><td>지정맥 생성임</td></tr>
<tr><td>595</td><td><a href='https://arxiv.org/abs/2612.12587'>Evaluating ImageNet Xception and Radial Fourier Features alongside Frozen CLIP for Deepfake Detection</a></td><td>5</td><td>0</td><td>CV</td><td>deepfake 탐지임</td></tr>
<tr><td>596</td><td><a href='https://arxiv.org/abs/2612.12612'>TotalChest: An Automatic 71-Structure Segmentation Model for Chest CT with Application to Anatomical Network Analysis</a></td><td>5</td><td>0</td><td>CV</td><td>흉부 CT 분할임</td></tr>
<tr><td>597</td><td><a href='https://arxiv.org/abs/2612.12645'>UniEM: A unified framework for scalable quantitative analysis of electron microscopy images</a></td><td>5</td><td>0</td><td>CV</td><td>전자현미경 분석임</td></tr>
<tr><td>598</td><td><a href='https://arxiv.org/abs/2612.12696'>Appearance and Voice-Attribute Embeddings for Cross-Lingual Face-Voice Association</a></td><td>5</td><td>0</td><td>Multimodal</td><td>face-voice 챌린지임</td></tr>
<tr><td>599</td><td><a href='https://arxiv.org/abs/2612.12740'>FineDent: Findings-Centric Dental Vision-Language Representations through Joint Understanding and Generation</a></td><td>5</td><td>0</td><td>Multimodal</td><td>치과 VLM임</td></tr>
<tr><td>600</td><td><a href='https://arxiv.org/abs/2612.12749'>EndoVLG: Region-to-Region Vision-Language Modeling for Endoscopy Report Generation</a></td><td>5</td><td>0</td><td>Multimodal</td><td>내시경 보고서 생성임</td></tr>
<tr><td>601</td><td><a href='https://arxiv.org/abs/2612.12860'>TDSL: Text-Guided Dual-Stream Learning with CLIP for Generalized Multimodal Face Anti-Spoofing</a></td><td>5</td><td>0</td><td>CV</td><td>face anti-spoofing임</td></tr>
<tr><td>602</td><td><a href='https://arxiv.org/abs/2612.12914'>Unified Continuous Filtered Backprojection by 2D Learnable Interpolation Network</a></td><td>5</td><td>0</td><td>CV</td><td>CT FBP임</td></tr>
<tr><td>603</td><td><a href='https://arxiv.org/abs/2612.13023'>Towards More Robust Representations for Low-Resource Clinical Diagnosis: Parkinson&#x27;s Disease Detection as a Test Case</a></td><td>5</td><td>0</td><td>LG</td><td>파킨슨 표현임</td></tr>
<tr><td>604</td><td><a href='https://arxiv.org/abs/2612.13165'>MICS-Bench: A Benchmark of Foundation Models for Medical In-Context Segmentation</a></td><td>5</td><td>0</td><td>CV</td><td>의료 분할 benchmark임</td></tr>
<tr><td>605</td><td><a href='https://arxiv.org/abs/2612.13244'>3D Few-Shot Medical Image Segmentation via Minimal-Context Annotation</a></td><td>5</td><td>0</td><td>CV</td><td>의료 분할임</td></tr>
<tr><td>606</td><td><a href='https://arxiv.org/abs/2612.13268'>MSAF-NeXt: A Unified Multi-Scale Feature Fusion Framework for Facial Emotion Recognition Across Benchmark and Autism-Related Datasets</a></td><td>5</td><td>0</td><td>CV</td><td>표정 인식임</td></tr>
<tr><td>607</td><td><a href='https://arxiv.org/abs/2612.11987'>A Comprehensive Framework for Understanding Generative AI Performance in Healthcare</a></td><td>5</td><td>0</td><td>LG</td><td>의료 생성 AI 평가 프레임워크임. 로봇 무관함</td></tr>
<tr><td>608</td><td><a href='https://arxiv.org/abs/2612.12277'>In-Context Learning with Tabular Foundation Models for Methane Emission Classification</a></td><td>5</td><td>0</td><td>LG</td><td>메탄 배출 분류에 tabular foundation model 적용함. 로봇 무관함</td></tr>
<tr><td>609</td><td><a href='https://arxiv.org/abs/2612.12307'>RaPID: A Zero-Shot Radiation Pattern Surrogate Model Using Artificial Intelligence for Phased Array Antenna Design</a></td><td>5</td><td>0</td><td>LG</td><td>phased array 안테나 surrogate임. 로봇 무관함</td></tr>
<tr><td>610</td><td><a href='https://arxiv.org/abs/2612.12477'>DepM$^3$: Modality-Agnostic Mixture-of-Experts with Mamba for Depression Detection</a></td><td>5</td><td>0</td><td>Multimodal</td><td>우울증 탐지용 MoE임. 로봇 무관함</td></tr>
<tr><td>611</td><td><a href='https://arxiv.org/abs/2612.12496'>Beyond Holdout Geometry: Graph-Context Profiling for Spatial GNN Validation</a></td><td>5</td><td>0</td><td>LG</td><td>spatial GNN 검증 설계 프로파일링임. 로봇 무관함</td></tr>
<tr><td>612</td><td><a href='https://arxiv.org/abs/2612.12559'>Quantifying Neurophysiological Interpretations of Decoding Models for EEG-Based Brain-Computer Interfaces</a></td><td>5</td><td>0</td><td>LG</td><td>EEG 디코더 attribution 정량화임. 로봇 무관함</td></tr>
<tr><td>613</td><td><a href='https://arxiv.org/abs/2612.12785'>Learning Distance between Mathematical Expressions</a></td><td>5</td><td>0</td><td>NLP</td><td>수식 간 거리 학습임. 로봇 무관함</td></tr>
<tr><td>614</td><td><a href='https://arxiv.org/abs/2612.12893'>KDBoost: Probabilistic Boosting with Domain Kernels for Interpretable Scientific Prediction</a></td><td>5</td><td>0</td><td>LG</td><td>과학 데이터용 kernel boosting임. 로봇 무관함</td></tr>
<tr><td>615</td><td><a href='https://arxiv.org/abs/2612.13095'>End-to-End Secure Aggregation for Lightweight signSGD Federated Learning</a></td><td>5</td><td>0</td><td>LG</td><td>signSGD federated secure aggregation임. 로봇 무관함</td></tr>
<tr><td>616</td><td><a href='https://arxiv.org/abs/2612.13181'>Strength Lies in Difference: Complementary Information-Guided Anchor Multi-view Clustering</a></td><td>5</td><td>0</td><td>LG</td><td>multi-view clustering임. 로봇 무관함</td></tr>
<tr><td>617</td><td><a href='https://arxiv.org/abs/2612.13378'>A comparison of two correlation losses and different strategies for Shallow and Deep Neural Networks</a></td><td>5</td><td>0</td><td>LG</td><td>correlation loss 비교임. incremental함</td></tr>
<tr><td>618</td><td><a href='https://arxiv.org/abs/2612.13490'>Approximate Bayesian inversion of geophysical data using flow maps</a></td><td>5</td><td>0</td><td>LG</td><td>지구물리 역문제 flow map임. 로봇 무관함</td></tr>
<tr><td>619</td><td><a href='https://arxiv.org/abs/2612.13565'>WüNLP at COILD-INDIC-MT 2026: LoRA-Tuned LLMs for Direct Indic-Indic Translation and the Cost of Romanization</a></td><td>5</td><td>0</td><td>NLP</td><td>인도어 간 번역 shared task에 LoRA 튜닝 LLM으로 제출한 보고임. 방법 기여가 거의 없음</td></tr>
<tr><td>620</td><td><a href='https://arxiv.org/abs/2612.12791'>NeuroLens: An Evidence-Grounded, Self-Updating Retrieval-Augmented Generation Workbench for Parkinson&#x27;s Disease Literature</a></td><td>5</td><td>0</td><td>NLP</td><td>파킨슨병 문헌 RAG 워크벤치 NeuroLens임. 질문 30개로 평가한 응용 시스템 보고임</td></tr>
<tr><td>621</td><td><a href='https://arxiv.org/abs/2612.13226'>Securing LLM-Based Resume Parsing Systems from Adversarial Document Threats</a></td><td>5</td><td>0</td><td>NLP</td><td>이력서 파싱 LLM의 prompt injection 방어 다층 구조임. 보안 엔지니어링 보고이고 연구 기여가 약함</td></tr>
<tr><td>622</td><td><a href='https://arxiv.org/abs/2612.13327'>Mathematical and AI-Driven Methods for Bead Geometry Prediction in Additive Manufacturing and Cladding</a></td><td>5</td><td>0</td><td>LG</td><td>용접 bead 형상을 수학 모델·CVAE·AutoDL로 비교함. 샘플 44개 규모의 제조 응용이고 새 방법이 없음</td></tr>
<tr><td>623</td><td><a href='https://arxiv.org/abs/2612.12201'>GNN-GVAE pipeline for DNA-gyrase inhibitor antibiotic discovery: a case study on ChEMBL data</a></td><td>4</td><td>0</td><td>LG</td><td>항생제 후보 발굴 GNN-GVAE 사례 연구임. 로봇 무관함</td></tr>
<tr><td>624</td><td><a href='https://arxiv.org/abs/2612.12286'>ChemVD: Constructing Open-world Reaction Variable Spaces via Hierarchical Contrastive Alignment</a></td><td>4</td><td>0</td><td>LG</td><td>화학 반응 조건 공간 구성임. 로봇 무관함</td></tr>
<tr><td>625</td><td><a href='https://arxiv.org/abs/2612.12524'>Blind spots and strengths of LLMs in predicting chemical reaction conditions and incompatibilities</a></td><td>4</td><td>0</td><td>NLP</td><td>LLM의 화학 반응 조건 예측 분석임. 로봇 무관함</td></tr>
<tr><td>626</td><td><a href='https://arxiv.org/abs/2612.12975'>Convergence of Gradient Descent for Wide Shallow Networks in an Inverse Wave Source Problem with Interior Observations</a></td><td>4</td><td>0</td><td>LG</td><td>파동 역문제 경사하강 수렴 이론임. 로봇 무관함</td></tr>
<tr><td>627</td><td><a href='https://arxiv.org/abs/2612.13142'>HAT-GPT-S: A Structurally-Aware Foundation Model for Hierarchical Transaction Sequences</a></td><td>4</td><td>0</td><td>LG</td><td>거래 시퀀스 foundation model임. 로봇 무관함</td></tr>
<tr><td>628</td><td><a href='https://arxiv.org/abs/2612.13178'>GeoFedGNN: Unifying Urban Graph Federation through Ownership-Conditioned Transfer</a></td><td>4</td><td>0</td><td>LG</td><td>도시 그래프 federation임. 로봇 무관함</td></tr>
<tr><td>629</td><td><a href='https://arxiv.org/abs/2612.13310'>Chemical Knowledge Distilled from Language Models Improves Environmental Biodegradability Prediction of Small Molecules</a></td><td>4</td><td>0</td><td>LG</td><td>환경 생분해성 예측임. 로봇 무관함</td></tr>
<tr><td>630</td><td><a href='https://arxiv.org/abs/2612.13650'>When Early Offline Evaluation Rejects Better Conversion Models</a></td><td>4</td><td>0</td><td>LG</td><td>전환율 모델 오프라인 평가임. 로봇 무관함</td></tr>
<tr><td>631</td><td><a href='https://arxiv.org/abs/2612.12297'>Behavior-Informed Student Modeling in Programming Practice</a></td><td>4</td><td>0</td><td>LG</td><td>프로그래밍 학습 행동 신호를 Deep Knowledge Tracing에 더한 교육 데이터 연구임. 개선이 작고 로봇과 무관함</td></tr>
<tr><td>632</td><td><a href='https://arxiv.org/abs/2612.12878'>End-to-end Optical Music Recognition on handwritten archival music: first results with Zeus and MuSViT</a></td><td>3</td><td>0</td><td>CV</td><td>악보 인식임</td></tr>
<tr><td>633</td><td><a href='https://arxiv.org/abs/2612.12896'>Report-Derived Pseudo-Labels for MRI-Only Knee Abnormality Classification Under Extreme Label Scarcity: An Exploratory Study</a></td><td>3</td><td>0</td><td>CV</td><td>무릎 MRI임</td></tr>
<tr><td>634</td><td><a href='https://arxiv.org/abs/2612.12910'>Estimation of Dense Pinna Landmarks from 3D Head Meshes</a></td><td>3</td><td>0</td><td>CV</td><td>귀 landmark임</td></tr>
<tr><td>635</td><td><a href='https://arxiv.org/abs/2612.12923'>How much room for a product? A slot census of English microdramas</a></td><td>3</td><td>0</td><td>Video</td><td>마이크로드라마 분석임</td></tr>
<tr><td>636</td><td><a href='https://arxiv.org/abs/2612.12943'>SEAS: Sequential Evidence Accumulation with Anytime-Valid Stopping for Microscopic Waterfowl Down and Feather Classification</a></td><td>3</td><td>0</td><td>CV</td><td>깃털 분류임</td></tr>
<tr><td>637</td><td><a href='https://arxiv.org/abs/2612.13210'>UnMix-SEM: Uncalibrated Multi-Detector Intrinsics Extraction and Denoising in Single-View Scanning Electron Microscopy</a></td><td>3</td><td>0</td><td>CV</td><td>SEM 분해임</td></tr>
<tr><td>638</td><td><a href='https://arxiv.org/abs/2612.13242'>Multimodal large language models can match human raters when comparing the quality of photoacoustic images</a></td><td>3</td><td>0</td><td>Multimodal</td><td>광음향 평가임</td></tr>
<tr><td>639</td><td><a href='https://arxiv.org/abs/2612.13337'>Learning Generalist CT Representations through Heterogeneous Multi-Model Distillation</a></td><td>3</td><td>0</td><td>CV</td><td>CT 표현임</td></tr>
<tr><td>640</td><td><a href='https://arxiv.org/abs/2612.11972'>Beyond Reduction: Formalizing Undecidability Via Effective Inseparability</a></td><td>2</td><td>0</td><td>NLP</td><td>정지 문제 이론 형식화임</td></tr>
</tbody></table>

</details>
