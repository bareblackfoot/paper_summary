# 오늘의 arXiv Top 15: 2026-12-03 (목)

> 대상: cs.CV, cs.LG, cs.RO, cs.CL, cs.AI 의 **New submissions 전수 평가**

**신규 논문 수: 전체 595편 → 중복 제거 후 595편 (이번 평가 대상 595편)**

| 카테고리 | New submissions |
|---|---|
| cs.CV | 242 |
| cs.LG | 132 |
| cs.RO | 86 |
| cs.CL | 48 |
| cs.AI | 87 |

---

## Top 15

### 1. Praxis-1: From Video Pretraining to Robot Control (84점)

[arXiv](https://arxiv.org/abs/2612.04352) · [PDF](https://arxiv.org/pdf/2612.04352) · [alphaXiv](https://www.alphaxiv.org/abs/2612.04352) · [코드](https://github.com/runwayml/praxis-1-oss)

- **저자**: Aarush Gupta, Anastasis Germanidis, Andy Chen, Anton Pankratov, Áron Filkey, Baptiste Bellot-Gurlet, Cindy Wang, Cole Garry 외 19명
- **분야**: World Model · robotics relevance 10/10 · 1차 스크리닝 82점
- **읽은 원문**: PDF 전문

> 27B 파라미터 MoE video foundation model 위에 작은 action expert를 붙여, 다음 구간의 영상과 행동을 함께 denoising하는 robot policy를 만들고 가중치와 코드를 공개함. DROID(단일 팔 Franka 공개 로봇 데이터셋)로 fine-tuning한 모델이 RoboLab-120 1,200 episode 중 555개를 성공함.

**무슨 문제인가**

VLA는 pretrained vision-language backbone으로 웹 지식을 가져오지만, 이 backbone은 다음 프레임을 예측하도록 학습된 적이 없음. 그래서 영상 생성 모델 위에 policy를 세우는 world action model(영상과 행동을 같이 예측하는 policy) 연구가 늘고 있음. 그러나 행동을 영상 모델에 어떻게 넣어야 영상 능력을 해치지 않는지, 행동 학습 전에 무엇으로 학습해야 하는지는 정리되지 않았음. 남은 행동 오차가 영상 예측에서 오는지 행동 변환에서 오는지도 측정되지 않아, 다음 계산 자원을 어디에 써야 할지 알기 어려웠음.

**어떻게 푸나**

Praxis-1은 영상·이미지·오디오 생성용으로 pretraining된 27B 파라미터 mixture-of-experts diffusion transformer를 backbone으로 씀. 토큰당 활성 파라미터는 2.8B임. 먼저 full attention backbone을 chunk-causal 구조로 바꿈: 영상을 1.6초 단위 chunk로 나누고, 각 chunk를 앞선 chunk의 깨끗한 사본만 보고 denoising하도록 mid-training함. 그다음 314M 파라미터 action expert를 붙임. expert는 backbone encoder 14개 block 중 고르게 고른 8개 block의 출력을 cross-attention으로 읽고, 같은 chunk의 영상이 denoising되는 동안 행동을 함께 denoising함. 그래서 행동은 모델이 상상한 미래 영상에 조건화됨. backbone에는 행동·자세 토큰이 들어가지 않아 영상 모델로 남지만, 행동 loss는 backbone까지 학습시킴. 입력은 지시문, 여러 카메라를 이어 붙인 영상 이력, chunk 시작 시점 로봇 자세이고 출력은 다음 chunk의 영상과 chunk 시작 자세 기준 상대 end-effector 행동임. 학습은 영상 pretraining, 로봇·1인칭 사람·일반 영상 mid-training, 여러 로봇 행동 학습, 로봇별 짧은 fine-tuning 순서로 진행함.

**결과**

- 오차 분해: held-out DROID window 32개에서 chunk 끝 end-effector 위치 오차를 잼. 실제 미래 영상에서 행동을 읽으면(oracle) 1.14cm, 모델이 상상한 영상에서 읽으면(deployment) 5.71cm로 약 5배임. 이전 fine-tune에서 expert가 생성된 영상을 다시 읽어 행동을 뽑게 하면 오차가 0.15cm 미만만 늘었음. 그래서 저자는 행동 읽기보다 영상 예측이 오차 대부분을 만든다고 해석함.
- RoboLab-120(DROID형 단일 팔 시뮬레이션 탁상 과제 120개) 공식 프로토콜에서 1,200 episode 중 555개(46.3%)를 성공함. 별도 sampler 비교 실험에서는 backbone을 한 번만 돌리고 expert만 2 step denoising하면 28.5%임. 영상과 행동을 2 step 함께 denoising하면 39.3%임.
- SimplerEnv(Google robot 시뮬레이션 조작 과제 4개, 864 episode)에서 RT-1 데이터로 fine-tuning한 성공률이 80.0%임. 같은 데이터로 fine-tuning한 FLUX 3 Action(Black Forest Labs가 2026년 9월 RoboLab-120 최고 성능으로 발표한 robot policy)은 39.7%임. Google robot은 이전 학습 단계에 없던 로봇임.
- 실제 Franka FR3에서 FLUX 3 Action이 공개한 단일 물체 과제 10개를 과제당 10회 돌림. 100 episode 중 88회를 성공했고 FLUX 3 Action은 80회임. H100 한 장에서 1.6초 분량 행동을 0.14~0.18초에 반환함.

**한계**

실로봇 평가는 Franka FR3 과제 16개(과제당 5회)와 비교 실험 과제 10개 수준이고, 저자 스스로 offline·시뮬레이션·실로봇 순위가 어긋난다고 밝힘. 공개 checkpoint는 checkpoint 비교표의 RoboLab-120 평가(과제당 5회)에서 39.2%로 이전 checkpoint(25.5%)보다 높았지만, 실로봇 표준 과제 6개에서는 11/30으로 이전 checkpoint(26/30)보다 낮았음. 영상 예측이 병목이라는 결론은 teleoperation 시연 하나를 정답으로 둔 offline 오차에 기대며, 사전학습 데이터와 구성은 비공개임.

**누리랩 연구와의 연결**

- oracle 대 deployment 오차 분해는 world model 기반 VLA에서 실패 원인을 영상 예측과 행동 변환으로 나누는 진단 도구로 쓸 수 있음. failure detection 연구에서 상상한 미래와 실제 관측의 차이를 실패 신호로 쓰는 실험의 출발점이 됨.
- Apache 2.0으로 공개된 DROID·YAM(양팔 로봇)·SO-101(저가형 단일 팔) checkpoint와 fine-tuning 코드는 manipulation용 world action model baseline으로 바로 쓸 수 있음.

*대표 그림: 로봇 팔이 세 가지 지시(Pick coke can, Move orange near Red Bull, Put apple in top drawer)를 수행하는 장면을 시간 순서 프레임으로 나열한 그림임. 렌더링된 시뮬레이션 탁상 장면으로 보이며, 성공률 같은 측정값은 담고 있지 않음.*

---

### 2. LongContextVLA: Scaling Robot Memory to Hundreds of Images via Reasoning (82점)

[arXiv](https://arxiv.org/abs/2612.03534) · [PDF](https://arxiv.org/pdf/2612.03534) · [alphaXiv](https://www.alphaxiv.org/abs/2612.03534) · [프로젝트 페이지](https://jwbkim.github.io/longcontextvla/)

- **저자**: Ji Woong Kim, Ke Wang, Ajay Sridhar, Aneesh Muppidi, Marcel Torne, Chelsea Finn
- **분야**: VLA · robotics relevance 10/10 · 1차 스크리닝 76점
- **학회**: ICLR 양식 (추정) · 근거: 제목 전체 대문자, 1단 구성
- **읽은 원문**: PDF 전문

> VLA에 에피소드 시작부터의 top-down 영상 수백 장을 그대로 넣고, 과거 사건을 시간과 함께 서술하는 reasoning을 병렬 decoding으로 함께 학습시킴. 실로봇 기억 과제 3개 조건의 평균 성공률이 가장 강한 baseline의 44.4%에서 74.4%로 오름.

**무슨 문제인가**

물건을 어디서 꺼냈는지, 컵이 어디로 옮겨졌는지처럼 과거를 기억해야 하는 로봇 과제가 많지만, 대부분의 VLA는 현재 관측이나 과거 몇 장만 입력으로 받음. 기존 memory 방법은 몇 초 분량의 촘촘한 frame, 드문드문 고른 keyframe, 텍스트 요약 중 하나를 씀. 이런 방식은 나중에야 중요해지는 시각 정보나 연속된 움직임을 놓칠 수 있음. 과거 frame을 많이 넣으면 계산량이 커져 실시간 제어가 어렵고, 미래 행동 모방만으로는 긴 영상에서 필요한 정보를 뽑도록 배우기 어려움.

**어떻게 푸나**

LongContextVLA(LC-VLA)는 Qwen3.5-4B VLM을 전체 fine-tuning한 VLA임. 입력은 에피소드 시작부터 2Hz로 모은 top-down 영상, 현재 양손 wrist 영상 2장, 언어 지시, proprioception이고, 출력은 reasoning, subtask 문장, action token임. reasoning 정답은 별도 LLM이 만든 문장으로, "2초에 공이 가운데 컵 아래로 감"처럼 과거 사건을 시각과 함께 서술함. 학습은 subtask+action, 자기회귀 reasoning+subtask+action, 병렬 reasoning+subtask+action의 세 loss를 1/3씩 섞음. 병렬 reasoning은 입력 끝에 예약 토큰 K개를 붙여 reasoning 토큰 전체를 forward pass 한 번에 예측하고, 추론 때는 그 표현만 subtask와 action 예측에 씀. 속도를 위해 top-down history에 대한 full attention layer의 KV cache와, Qwen3.5의 GatedDeltaNet layer가 쓰는 convolution·recurrent state를 결정 사이에 재사용함. 새 frame만 encoding함. action은 OAT(ordered action tokenizer)로 chunk 하나를 토큰 32개로 이산화함. 이 토큰을 1, 1, 2, 4, 8, 16개씩 여섯 번에 나눠, 묶음마다 병렬 생성함.

**결과**

- 실로봇 평가 3개 조건(컵 섞기 5회·6회의 처음 보는 순서, 서랍 과제의 처음 보는 배치, 조건당 30회)에서 평가함. 평균 성공률은 LC-VLA 74.4%, SimpleMemVLA(영상 history를 처리해 생성한 subtask 표현으로 action expert를 조건화하는 방법) 44.4%, MemER 33.3%, π0.7 24.4%임.
- reasoning 학습의 효과를 본 ablation에서 subtask만 학습한 변형은 51.1%, 자기회귀 reasoning을 학습에만 더한 변형은 53.3%임. 병렬 reasoning까지 쓴 전체 모델은 74.4%로 subtask 변형보다 23.3퍼센트포인트 높음.
- 단일 H100에서 cache를 쓴 결정 한 번의 지연은 visual token 258k개(top-down 영상 약 3.6k장)에서 381ms, 1M개(약 13.9k장)에서 824ms임. cache 없이 다시 계산하면 1M개에서 370.6초가 걸림.
- 사람 시연 영상 10초를 memory context에 넣어 분류 규칙을 따르게 한 과제(시행 10회)에서 학습 때 없던 물체 5개 분류 성공률이 90%임. 같은 조건에서 MemER는 80%, π0.7은 20%임.

**한계**

실로봇 과제는 고정된 탁상 환경의 3종이고 각 과제가 약 15초에서 90초 길이라, 1M token을 수용하는 능력에 비해 실제로 쓴 context는 짧음(cup 120장, drawer 272장). 시뮬레이션 RoboMME(로봇 memory 과제 16개 benchmark)에서 기본 모델은 평균 25.5%이고, action expert를 붙인 변형만 43.2%로 MemER와 비슷함. 저자도 병렬 decoding된 reasoning 문장이 자기회귀 생성보다 일관성이 낮다고 인정함. 코드 공개 여부는 본문에서 확인 불가함.

**누리랩 연구와의 연결**

- robot memory 연구에서 압축이나 keyframe 선택 없이 촘촘한 영상 history를 그대로 쓰는 기준선으로 쓸 수 있음. KV cache 재사용과 병렬 reasoning 설계는 긴 context VLA의 test-time 계산 비용 문제에 바로 적용 가능함.
- 과거 사건을 시각과 함께 서술하게 하는 reasoning 정답은 failure detection이나 recovery에서 "언제 무엇이 잘못됐는지"를 설명하는 출력 형식으로 확장해 볼 만함.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 개요도임. 200장 이상의 top-down 영상 memory가 Qwen3.5-4B backbone으로 들어가 실시간 reasoning, subtask, action token을 내고, 이를 컵 섞기, 서랍 정리, 영상 시연 기반 분류 과제에 적용하는 흐름을 보여 줌.*

---

### 3. AfterMath: Predicting 3D World Motion from Human and Robot Actions (80점)

[arXiv](https://arxiv.org/abs/2612.04328) · [PDF](https://arxiv.org/pdf/2612.04328) · [alphaXiv](https://www.alphaxiv.org/abs/2612.04328) · [프로젝트 페이지](https://aftermathwm.github.io)

- **저자**: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 80점
- **읽은 원문**: PDF 전문

> 사람 손이나 로봇 팔의 미래 움직임을 3D 표면 점으로 넣으면, 사전학습 video diffusion backbone이 장면 속 점들의 미래 3D 궤적을 한 번의 forward pass로 예측함. 처음 보는 휴대폰 촬영 영상에서 동역학 점수(DQS)가 가장 강한 baseline의 0.362에서 0.555로 오름.

**무슨 문제인가**

embodied agent가 행동을 고르려면 그 행동을 했을 때 물체가 어떻게 움직일지 미리 알아야 함. 기존 3D point tracking은 이미 찍힌 영상에서 움직임을 복원할 뿐이고, 행동을 조건으로 미래 움직임을 예측하지는 않음. 행동 조건 video world model은 미래 영상을 만든 뒤 다시 tracking해야 하고, 사람 손과 여러 로봇 팔의 행동을 한 입력 형식으로 다루기도 어려움. 저자들은 이 문제를 행동 조건 3D 점 궤적 예측으로 정의함: 첫 이미지, 그 pointmap, 미래 행동 열이 주어지면 장면 점들의 미래 3D 위치를 맞히는 과제임.

**어떻게 푸나**

AfterMath는 첫 RGB 이미지, 그 3D pointmap, 미래 21 frame 동안의 손 또는 로봇 팔 움직임을 받아 장면 점들의 21 frame 3D 궤적을 출력함. 이미지와 pointmap은 각각 고정된 Wan2.1 VAE와, 뒤에서 backbone으로 쓰는 3D tracking 모델 TrackCraft3R의 pointmap VAE로 latent가 되고, 미래 시점 자리는 mask latent로 채움. 행동은 손 mesh나 로봇 팔·gripper mesh의 표면 점을 고정된 TripoSG 3D shape encoder에 넣고, 학습하는 adapter가 손 하나당 frame마다 256개 token으로 줄임. 이 표면 점 표현 덕분에 사람과 로봇 5종의 데이터를 한 모델로 함께 학습함. 3D point tracking용으로 바꾼 video diffusion backbone(TrackCraft3R)이 장면·행동·query token을 self-attention으로 함께 처리하며, 반복 denoising 없이 한 번에 결과를 냄. 출력 head는 변위·속도·가속도(D/V/A)를 따로 예측하고, 움직이는 점에 가중치를 주는 loss와 세 값 사이의 미분 일관성 제약으로 학습함. 정답 궤적은 전체 영상을 본 teacher(TrackEverything)가 오프라인으로 복원한 것임.

**결과**

- OOD Human(학습에 없던 휴대폰 촬영 사람 상호작용 영상 50개)에서 DQS(움직이는 점 판별 F1과 궤적 방향·크기 일치도의 기하평균)가 0.555임. 가장 강한 baseline인 PointWorld는 0.362, 렌더링한 손·로봇 동작을 조건으로 받는 영상 생성 world model Doppel로 영상을 만든 뒤 TrackEverything으로 tracking한 baseline은 0.283임. PointWorld와 UniTAS(action 생성과 장면 움직임을 함께 모델링하는 방법)는 같은 데이터·같은 epoch로 다시 학습한 것과 비교함.
- OOD Robot(학습에 없던 YAM 로봇 원격조종 clip 50개)에서 로봇 데이터만 쓴 모델의 DQS는 0.516, 사람·로봇 공동 학습 모델은 0.514임. 가장 강한 baseline Doppel + TrackEverything은 0.444임. 사람 데이터만 쓴 모델에 로봇 데이터를 더하면 OOD Human의 7개 지표가 모두 좋아짐.
- 같은 모델을 변위 MSE 하나로만 학습하면 OOD Human DQS가 0.257이고, D/V/A 학습으로 바꾸면 0.468로 오름(사람 데이터만 쓴 조건). 손을 21개 keypoint로 넣으면 DQS가 0.189로 내려감.
- 실로봇 YAM 양팔 실험에서는 사람이 물체 없이 손동작만 한 영상을 넣어 물체의 3D 궤적을 예측함. planner가 이 궤적을 따라 로봇을 open loop로 움직임. 노트북 덮기·병 넘겨주기는 5회 중 4회, 상자 밀기·컵 집어 옮기기·닦기는 5회 모두 성공함. 이 실험에는 비교 baseline이 없음.

**한계**

정답 궤적이 teacher model의 복원 결과라서 그 오차와 편향이 그대로 학습되고, 평가도 같은 teacher 기준임. 손 pose 추정이 틀리면 예측도 틀리며, 처음 보는 embodiment에 대한 zero-shot 일반화는 보이지 않음. 실로봇 실험은 과제 5개 × 5회뿐이고, 예측한 물체 궤적을 open loop로 따라간 것이며 closed-loop 제어에 쓴 실험은 없음. 프로젝트 페이지는 있으나 본문에 코드 공개 언급은 없음.

**누리랩 연구와의 연결**

- 행동 후보를 넣으면 물체 3D 궤적이 나오는 forward model이라 test-time planning에서 행동 후보를 비교하거나, 예측 궤적과 실제 궤적의 차이로 failure detection을 하는 데 바로 쓸 수 있음. 같은 장면에 다른 손 궤적을 넣는 counterfactual 예측도 그림으로 보임.
- 손과 로봇 팔을 mesh 표면 점으로 통일한 행동 표현은 사람 영상으로 manipulation world model을 학습하는 cross-embodiment 연구의 비교 대상이 됨.

*대표 그림: 왼쪽은 사람 손 장면 1개와 로봇 팔 장면 4개의 첫 이미지와 미래 행동 mesh이고, 가운데는 video diffusion backbone에 손·로봇 mesh token을 넣어 한 번에 예측하는 구조를 그린 개념도임. 오른쪽은 각 장면에서 그릇·냄비 등 물체 점의 예측 3D 궤적을 세 시점에 걸쳐 색 선으로 겹쳐 보인 정성 예시이며 수치 비교는 없음.*

---

### 4. ActiveMoMa: Distilling Verified Active Recovery for Efficient Agentic Mobile Manipulation (80점)

[arXiv](https://arxiv.org/abs/2612.03729) · [PDF](https://arxiv.org/pdf/2612.03729) · [alphaXiv](https://www.alphaxiv.org/abs/2612.03729) · [프로젝트 페이지](https://activemoma.github.io/) · [코드](https://github.com/Gamma-Robot/ActiveMoMa)

- **저자**: Lin Qian, Yuehao Huang, Xinhai Li, Xiaotao Zhang, Xuanrui Cui, Hujun Yin, Chenjia Bai, Xuelong Li
- **분야**: Embodied AI · robotics relevance 9/10 · 1차 스크리닝 72점
- **학회**: Meta 자체 양식 · 근거: 글꼴 OptimisticDisp, 학회 양식 아님
- **읽은 원문**: PDF 전문

> 작은 VLM agent가 실패한 skill을 다시 할지 다른 목표로 바꿀지를 teacher의 답이 아니라 저장된 실패 상태에서 실제로 실행해 본 결과로 배우게 함. 다시 해도 안 되는 실패에서 목표를 바꾸는 비율이 teacher의 38%보다 높은 54%가 되고, 6개 과제 점수는 teacher와 1퍼센트포인트 차이인 72.4%임.

**무슨 문제인가**

mobile manipulation용 vision-language agent는 frontier model(teacher)의 답을 작은 모델(student)에 distillation해 로컬에서 돌리는 추세임. 이때 실패 직후 teacher가 낸 답을 실행해 보지 않은 채 정답으로 씀. 저자들이 student의 실패 상태를 저장하고 재시도 후보를 실행해 보니 검증 데이터 수집 첫 라운드에서 판정이 난 실패 상태의 63%는 어떤 재시도도 성공하지 않았음. teacher는 이런 상태에서 38%만 목표를 바꾸고, teacher를 따라 배운 student는 학습 방식에 따라 3~16%로 teacher보다 더 적게 목표를 바꿈. 성공한 수정만 남기는 기존 검증 방식은 포기해야 할 실패에 정답 label을 주지 못함.

**어떻게 푸나**

ActiveMoMa는 Galaxea R1 Pro 로봇을 BEHAVIOR-1K 시뮬레이터에서 8개 skill(go_to, search, find, approach, pick, place, release, done)로 움직이는 agent임. 입력은 과제 문장, 이전 tool 보고 text, 최근 카메라 이미지 3장이고 출력은 진행 메모, 생각, JSON tool call 하나임. student는 LoRA를 붙인 Qwen3-VL-8B, teacher는 GPT-6 Astra임. verified distillation은 student가 approach·pick·place에서 실패한 상태를 저장하고 teacher, student, 파라미터 grid에서 재시도 후보를 모아 상태당 최대 10개를 실행함. 하나라도 통과하면 가장 좋은 재시도를, 모두 실패하면 다른 목표로 넘어가는 replan을 label로 줌. 실행 결과로 skill 파라미터와 replan 대상도 고르며, replan 후보는 실행 뒤 student 호출 4번을 더 돌려 과제 진행이 가장 큰 것을 씀. 실로봇에서는 실패 상태를 되돌려 후보를 실행해 볼 수 없으므로 student는 tool 보고만 보고 판단함. 그래서 tool이 측정한 것만 학습 때와 같은 문장 형식으로 보고하게 함.

**결과**

- BEHAVIOR-1K(시뮬레이션 가정 활동 benchmark) 실패 상태 154개로 만든 decision test에서 ActiveMoMa는 회복 불가 상태의 54%, 회복 가능 상태의 13%에서 replan함. teacher는 38%와 24%, 검증 없이 teacher 제안으로 학습한 student는 3%와 0%임.
- 학습에 없던 instance 120개(6개 과제 각 20개) 평균 점수가 검증 없는 student 66.4%에서 72.4%로 오름. teacher는 73.4%이고 차이는 유의하지 않음. 어려운 3개 과제 평균은 36.6%에서 49.0%로 오름.
- 실패 뒤 헛쓴 호출 수가 episode당 8.9회에서 5.2회로 줄고 teacher는 6.4회임. 결정 1회 중앙값은 RTX 5090 한 장에서 1.65초로 teacher 15.3초보다 8배 넘게 빠름.
- 시뮬레이션에서 다른 로봇으로만 학습한 adapter를 Astribot S1 실로봇에 옮겨 큐브·과일을 접시에 놓는 4개 과제를 모두 완료함. 손이 닿지 않는 큐브 비교 3회에서 base model은 모두 호출 50회를 다 쓰고, ActiveMoMa는 3회 모두 다른 큐브를 가져옴.

**한계**

회복 가능 여부는 실행해 본 후보(상태당 중앙값 10개)에 대한 판정이라 회복 불가 비율은 상한임. 시뮬레이션은 정확한 로봇·카메라 pose, 지도, benchmark의 보조 grasp를 쓰고, 평가는 benchmark 1개와 실로봇 1대의 단순한 접시 놓기 과제로 한정됨. 실로봇은 과제마다 1~3회 실행이라 성공률로 보기 어려움.

**누리랩 연구와의 연결**

- failure recovery를 재시도와 replan의 선택 문제로 정의하고, 저장된 상태에서 후보를 실행해 회복 가능 여부를 label로 만드는 절차임. failure detection·recovery 연구에서 VLM 판단 대신 실행 결과로 supervision을 만드는 방법으로 바로 참고할 수 있음.
- tool이 측정한 것만 보고하게 해야 student 판단이 유지된다는 input ablation(실패 보고 내용을 지우면 결정의 30%가 바뀜)은 VLA·agent의 sim-to-real 인터페이스 설계에 근거가 됨.

*대표 그림: 가운데에 Retry와 Replan을 고르는 ActiveMoMa 순환 구조를, 왼쪽에 시뮬레이션 실패 상태에서 teacher·grid·student 후보를 실행해 label을 만드는 과정을, 오른쪽에 실로봇에서 막힌 목표 대신 다른 큐브를 가져오는 장면을 그림. 아래 막대그래프는 replan 비율 3/38/54%, 헛쓴 호출 8.9/6.4/5.2회, 점수 72.4%, 결정 시간 1.65초, 같은 실로봇 과제의 완료 시간 10.4분(teacher 17.4분) 등 본문 수치를 요약함.*

---

### 5. SomaWAM: Learning How the Body Meets the World (79점)

[arXiv](https://arxiv.org/abs/2612.04358) · [PDF](https://arxiv.org/pdf/2612.04358) · [alphaXiv](https://www.alphaxiv.org/abs/2612.04358) · [프로젝트 페이지](https://wang-yinxi.github.io/SomaWAM/)

- **저자**: Yinxi Wang, Yiming Zhang, Jiaming Liu, Hao Chen, Zeping Xi, Zean Xi, Yankai Shu, Peiyuan Zhi 외 5명
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> 휴머노이드 world action model에 미래 skeleton 그림(관절 torque를 색으로 칠함)과 신체 부위별 접촉을 적은 구조화 code 예측을 더해 whole-body 행동 생성을 도움. Unitree G1 실로봇 6개 과제 평균 progress score(과제를 같은 가중치의 하위 단계로 나눠 완료한 비율로 매긴 점수)가 가장 강한 baseline Fast-WAM의 55.0%에서 76.3%로 오름.

**무슨 문제인가**

World Action Model(WAM)은 미래 video와 action을 함께 예측하는 policy로, 휴머노이드 loco-manipulation에도 쓰이기 시작함. 그런데 머리 카메라 video에는 로봇 몸의 일부만 보이고, 관절에 얼마나 힘이 걸리는지는 드러나지 않음. 또 video와 몸 동작을 예측해도 어느 신체 부위가 어떤 물체와 어떤 방식으로 닿는지는 모델 안에 암묵적으로만 남음. 카트를 밀 때 손은 카트를 밀고 발은 바닥을 번갈아 딛는 것처럼, 부위별 접촉 관계를 모르면 걷기와 조작을 함께 조율하기 어려움.

**어떻게 푸나**

SomaWAM은 세 transformer expert를 attention으로 묶은 Mixture-of-Transformers 구조임. 입력은 현재 머리 카메라 RGB, 과거 RGB 4장, 언어 지시, 로봇 state이고 출력은 16-step whole-body action chunk임. 첫째 whole-body world expert(Wan2.2-TI2V-5B 기반)는 미래 RGB와 함께 두 시점(머리에서 내려다본 ego view, 골반 뒤 back view)의 skeletal map video를 예측함. skeletal map은 forward kinematics로 얻은 21개 keypoint를 선으로 이은 그림이고, 뼈 색은 정규화한 관절 torque 크기를 파랑에서 빨강으로 나타냄. 둘째 coding expert(Qwen3-VL-4B 기반)는 Relation Code를 예측함. Relation Code는 60칸 고정 template으로, 현재·다음 자세, 13개 신체 부위의 현재·다음 접촉 대상과 방식(예: r_hand = touch(box, grasp)), 물체 간 관계 2개를 적음. 셋째 0.58B diffusion transformer인 action expert가 두 expert의 layer별 feature에 cross-attention해 flow matching으로 action을 만듦. skeletal map은 학습 때 supervision으로만 쓰고, 추론 때 world expert는 미래 RGB만 예측함. Relation Code는 추론 때도 coding expert가 예측해 action expert에 넘기며, 학습용 정답 label은 GPT-6 Astra로 offline 생성함.

**결과**

- SIMPLE(Unitree G1 시뮬레이션 과제 6개를 domain randomization 3단계로 평가하는 benchmark)에서 전체 평균 성공률이 96.7%임. 학습 기반 최강 baseline인 VLA Ψ0는 75.2%, 시연 데이터를 보고 control code를 쓰는 GPT-6 Astra ICL은 84.6%임.
- SIMPLE ablation에서 world model 없이 74.2%, RGB 미래 예측만 86.6%, skeletal map 추가 시 91.4%, torque 색 추가 시 96.7%로 단계마다 오름. Relation Code를 빼면 86.6%로 내림.
- 실로봇 Unitree G1에서 과제당 시연 150개로 학습한 6개 가정 과제(카트 밀기, 상자 옮기기, 옷 정리 등)를 과제당 20 trial씩 3번 반복해 평가함. 6개 과제 모두에서 최고 progress score를 냄. 평균은 76.3%이고 Fast-WAM 55.0%, GR00T N1.7 53.5%, π0.5 53.3%임.
- 상자 옮기기 과제에서 배경·상자 색·물체 모양을 바꾼 일반화 평가 평균은 77.1%로 Fast-WAM의 56.7%보다 높음. 상자 옮기기 기본 조건에서 미래 RGB와 skeletal map 예측을 모두 빼면 progress score가 94.7%에서 64.7%로 내림.

**한계**

실로봇 실험은 G1 한 기종의 6개 과제이고, 과제마다 따로 fine-tuning한 policy임. Relation Code 학습 label이 GPT-6 Astra 자동 주석에 기대며, 실로봇에서는 end-effector torque가 skeletal map에 들어가지 않음. 본문에 코드 공개 여부는 적혀 있지 않음.

**누리랩 연구와의 연결**

- 신체 부위별 접촉과 다음 접촉을 slot 형태의 code로 예측하게 한 설계는 scene graph식 관계 표현을 policy 조건으로 쓰는 사례임. 접촉 예측과 실제 접촉을 비교하면 failure detection 신호로도 쓸 수 있음.
- torque를 색으로 칠한 skeleton video를 world model 보조 target으로 쓴 방식은 시각 world model에 proprioception과 힘 정보를 넣는 방법으로 manipulation world model 연구에 바로 옮겨 볼 만함.

*대표 그림: 측정 결과가 아니라 SomaWAM의 방법 구조를 그린 그림임. (a)는 world expert(미래 RGB와 ego·back skeletal map 예측), coding expert(60칸 relation code), action expert가 cross-expert attention으로 이어진 구조임. (b)는 torque 크기를 색으로 칠한 skeleton 예시이고, (c)는 무릎 꿇고 상자를 잡는 G1에 붙인 relation code 예시임.*

---

### 6. To Imagine Is to Decide: Post-Training World-Action Models with Hierarchical Credit Assignment (78점)

[arXiv](https://arxiv.org/abs/2612.03011) · [PDF](https://arxiv.org/pdf/2612.03011) · [alphaXiv](https://www.alphaxiv.org/abs/2612.03011)

- **저자**: Shengyuan Wang, Honglin Zhang, Fengli Xu, Wei Wu, Chen Gao, Yong Li
- **분야**: World Model · robotics relevance 10/10 · 1차 스크리닝 82점
- **읽은 원문**: PDF 전문

> world-action model(WAM)이 행동 전에 만드는 미래 영상을 예측이 아니라 policy의 선택으로 보고, 미래 생성기(World)까지 실행 성공률로 RL post-training함. RoboTwin 2.0 과제 4개 평균 성공률이 action 생성기(Actor)만 학습할 때 52.5%에서 70.0%로 오름.

**무슨 문제인가**

WAM은 policy 안에 영상 생성 모델을 두고, 먼저 미래 장면을 상상한 뒤 그 상상을 조건으로 action을 만듦. 기존 RL post-training은 action 생성기(Actor)만 학습하고 미래 생성기(World)는 고정함. World까지 바꾸는 방법도 성공 영상을 재현하거나 전문가 영상과 비슷해지도록 학습시켜, 미래를 겉모습의 정확도로만 평가함. 그러나 겉보기에 거의 같은 두 미래가 지금의 Actor에게는 성공과 실패로 갈릴 수 있어, 이 기준으로는 World가 어떤 미래를 골라야 하는지 배우지 못함.

**어떻게 푸나**

WACA(World-Action Credit Assignment)는 WAM을 미래 z를 고르는 World와 z 아래에서 action을 고르는 Actor의 두 단계 policy로 봄. advantage를 미래의 가치(지금 Actor가 그 미래로 얻는 기대 성공률)와 미래가 주어졌을 때 action의 가치로 나누고, 각 부분은 자기 몫의 신호로만 학습함. 미래의 가치는 시뮬레이터에서 같은 관측 이력(root)을 복원하고 후보 미래 K개를 뽑아, 같은 Actor noise로 끝까지 실행해 성공 횟수로 추정함. root는 성공과 실패가 섞이는 이력에서만 잡고, Beta 사후분포로 최고 후보가 최저 후보보다 나을 확률이 0.9를 넘을 때만 credit으로 씀. World는 Actor를 고정한 채 세 loss로 업데이트됨. 첫째는 credit이 높은 후보 미래에 더 큰 가중치를 준 flow matching임. 둘째는 현재 Actor가 실제로 만든 장면에 맞추는 grounding loss, 셋째는 사전학습 값에서 멀어지지 않게 하는 reference loss임. 이어서 바뀐 World로 rollout을 새로 모음(refresh). 그다음 World를 고정한 채 return 가중 flow matching으로 Actor를 다시 맞추고, 같은 loss를 demonstration에도 걸어 demonstration 행동에서 멀어지지 않게 함(demonstration anchor).

**결과**

- RoboTwin 2.0(양팔 조작 시뮬레이션 benchmark, Hard 설정) 과제 4개, 과제당 처음 보는 장면 20개에서 평균 성공률이 WACA 70.0%임. 가장 강한 baseline인 WAM-RL(성공 영상으로 World를 맞추는 방법)은 61.3%, FPO(PPO의 likelihood 비를 flow matching loss 비로 바꾼 방법)는 56.3%, PPO와 Actor-only는 52.5%임.
- 같은 checkpoint를 과제당 50개 장면으로 다시 평가하면 Actor-only 대비 평균 53.5%에서 62.5%로 오름. 장면 단위 짝 비교에서 37승 19패이고 sign test p는 약 0.02임.
- hanging-mug 과제 50개 장면 ablation에서 전체 WACA는 38%임. 후보별 credit을 무작위로 뒤섞거나 credit 없이 grounding loss만 쓰면 26~28%로 사전학습 policy(28%) 수준에 머묾. Actor-only로 학습한 Actor는 그대로 두고 World만 WACA로 학습한 것으로 바꿔도 34%가 됨.
- 같은 이력에서 뽑은 후보 미래 181쌍 중 겉모습 정확도로 구분되는 쌍은 19개, 실행 결과로 구분되는 쌍은 57개임. 성공과 실패가 섞여 나오는 이력 156곳에서 후보 미래 간 성공 확률의 표준편차는 21퍼센트포인트(95% CI 14~27)로 측정됨.

**한계**

모든 실험이 시뮬레이션이고 실로봇 실험은 없음. 미래의 가치를 추정하려면 시뮬레이터 상태를 복원해 같은 이력에서 여러 번 실행해야 하므로, 실제 환경에 바로 옮기기 어렵다는 점을 저자도 인정함. 평가는 과제당 20~50개 장면, 학습 장면 8개 규모이고 LoRA adapter만 학습함. 본문에 코드 공개 주소는 없음.

**누리랩 연구와의 연결**

- 이 논문은 world model을 예측기가 아니라 policy의 결정으로 보고, 실행 결과로 credit을 줌. 같은 이력에서 미래만 바꿔 실행하는 설계는 world model 기반 VLA post-training과 counterfactual reasoning 연구에 바로 쓸 수 있음.
- 저자가 논의에서 언급한 대로 WACA로 개선된 World는 test-time 후보 검색의 생성기로도 쓸 수 있어, test-time optimization 연구와 비교하거나 결합할 대상이 됨.

*대표 그림: 측정 결과가 아니라 방법 구조를 설명하는 개념도임. hanging-mug 과제의 한 이력에서 World가 뽑은 겉보기 비슷한 두 미래가 같은 Actor noise 3개로 실행하면 2/3 성공과 0/3 성공으로 갈리는 예를 보여 줌. 후보별 posterior 가치와 credit에 따라 후보를 뽑을 확률을 조정하는 가중치 표, World 업데이트·refresh·Actor 정렬의 세 단계 학습 순서도 함께 그림.*

---

### 7. RobotZero: Learning Embodiment-Agnostic Action-Contact World Modeling from Human Videos (78점)

[arXiv](https://arxiv.org/abs/2612.03019) · [PDF](https://arxiv.org/pdf/2612.03019) · [alphaXiv](https://www.alphaxiv.org/abs/2612.03019) · [프로젝트 페이지](https://jiayi-wu-leo.github.io/robotzero/)

- **저자**: Jiayi Wu, Hadi Alzayer, Botao He, Zihao He, Cornelia Fermuller, Jia-Bin Huang, Furong Huang, Ruoshi Liu 외 1명
- **분야**: World Model · robotics relevance 10/10 · 1차 스크리닝 78점
- **읽은 원문**: PDF 전문

> 사람 손 영상만으로 post-training한 video world model이 로봇 데이터로 weight를 update하지 않고 그리퍼·dexterous hand·humanoid 손의 미래 영상과 접촉 위치를 예측함. 로봇 5종 영상 benchmark의 20개 데이터셋·지표 조합 중 18개에서 기존 world model보다 높은 점수를 냄.

**무슨 문제인가**

로봇 world model은 대부분 로봇마다 다른 action space와 그 로봇의 상호작용 데이터로 학습하므로 새 로봇에 바로 옮기기 어려움. 사람의 egocentric 영상은 장면·동작·실패 사례가 다양해 상호작용 dynamics를 배우기에 좋은 자료임. 하지만 사람 손과 로봇 손은 모양과 관절 구조가 달라서, 사람 영상으로 배운 모델을 로봇 action으로 조건화할 공통 표현이 없었음. OSCAR 같은 skeleton 기반 방법은 몸 표면의 형상 정보를 담지 않고, 접촉 위치를 함께 예측하지도 않음.

**어떻게 푸나**

RobotZero는 사람을 여러 embodiment 중 하나로 보고, 관측·action·접촉을 모두 카메라 이미지 좌표의 dense map으로 표현함. VGA(Visual Geometry Action)는 움직이는 몸의 표면 normal을 관측 카메라 좌표에서 렌더링한 3채널 이미지이며, 사람은 손 mesh로, 로봇은 URDF와 forward kinematics로 만듦. VCF(Visual Contact Field)는 물체 표면에서 접촉이 일어나는 위치를 손가락 번호 없이 이미지 위의 heatmap으로 나타낸 것임. 모델은 과거 RGB, 과거·미래 VGA, 카메라 6DoF 궤적을 입력받아 미래 RGB와 VCF를 출력함. backbone은 사전학습된 video diffusion model Cosmos3-Nano이며, LoRA와 입출력 projection만 HOT3D(사람 손·물체 3D 추적 egocentric 데이터셋)로 학습함. VCF는 별도 token 없이 마지막 DiT hidden state에 linear readout을 붙여 읽고, video loss와 함께 학습함.

**결과**

- 로봇 5종(Franka·xArm6 그리퍼, 직접 녹화한 Franka tri-gripper, G1+Inspire 손, Vega-1+Sharpa 손)의 궤적 500개로 평가함. 영상 품질과 action 추종 정도(IoUctrl: 예측 영상의 로봇 mask와 입력 동작 mask의 겹침)를 잼. DROID에서 FVD(생성 영상과 실제 영상의 분포 거리, 낮을수록 좋음)가 가장 강한 baseline Ctrl-World의 230에서 126으로 내림.
- 접촉 시점 예측(Onset: 접촉 시작을 0.5초 안에 맞힌 비율)에서 접촉 평가에만 쓴 HRDexDB의 xArm6+Allegro 손 데이터 기준 0.340을 얻음. 실제 미래 영상을 본 RoboInter-VLM은 0.041임. 사람 손 데이터의 접촉 위치 IoU는 0.406으로, 실제 영상을 본 EgoHOS의 0.165보다 높음.
- RoboCasa365(시뮬레이션 가정 조작 benchmark) 6개 과제에서 policy 7종의 순위를 예측 영상과 GPT-6 judge로 매김. 시뮬레이터 성공률 순위와의 Spearman 상관이 0.98임.
- 실로봇 실험은 Franka tri-gripper의 기록된 4개 과제 101개 구간을 다시 예측한 것임. 실제 영상과 예측 영상의 진행률 점수 Pearson 상관이 0.64임.

**한계**

policy 평가와 rollout 선택은 모두 이미 실행해 기록한 미래 동작을 넣어 다시 예측한 offline 실험이며, 모델로 고른 action을 로봇에서 새로 실행한 closed-loop 결과는 없음. 성공 판정과 진행률은 GPT-6 judge 점수라 센서로 잰 정답이 아님. VGA는 카메라 시야 밖의 몸 동작을 담지 못하고, 학습 데이터는 HOT3D 하나이며, 코드 공개 여부는 본문에서 확인 불가임.

**누리랩 연구와의 연결**

- 사람 영상만으로 여러 로봇 손에 쓰는 action-conditioned world model이라, manipulation용 world model과 test-time planning(후보 action을 예측 영상으로 평가해 고르기)의 baseline으로 쓸 수 있음.
- 예측 영상과 VLM judge로 성공·실패를 가려내는 구조는 실행 전 failure detection으로 이어질 수 있으나, closed-loop 검증은 직접 해야 함.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 왼쪽은 사람 손 영상에서 만든 입력(카메라 pose, VGA, RGB, VCF)이고, 가운데는 이 token들을 DiT에 넣어 미래 RGB와 접촉을 읽는 구조임. 오른쪽은 로봇 URDF로 후보 action을 VGA로 바꿔 예측하고 VLM judge가 하나를 고르는 과정임.*

---

### 8. Not Where You Think: Which Steps Matter to Robot Policies (78점)

[arXiv](https://arxiv.org/abs/2612.03212) · [PDF](https://arxiv.org/pdf/2612.03212) · [alphaXiv](https://www.alphaxiv.org/abs/2612.03212)

- **저자**: Haoyun Yang, Ziheng Huang, Ruixi Zhou, Junhao Wu, Xueyang Zhou, Yi Ding, Yongchao Chen
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 77점
- **읽은 원문**: PDF 전문

> VLA와 world action model이 실제로 취약한 구간은 잡는 순간이 아니라 그 직전의 접근 구간임을 시뮬레이션 분기 실험으로 보임. LIBERO-Long에서 end-effector를 약 4cm 미는 오차가 접근 중에는 성공률을 34.1퍼센트포인트, 잡는 순간에는 13.6퍼센트포인트 낮춤.

**무슨 문제인가**

keyframe 방법, coarse-to-fine imitation, 단계별 RL reward는 잡기와 놓기 같은 접촉 순간이 가장 중요하다는 가정 위에 설계됨. 그런데 VLA와 WAM(world action model: 행동과 함께 미래 관측도 예측하는 policy)은 모든 step을 같은 무게로 학습하고 closed loop로 돌아감. 이런 policy에서도 접촉 순간이 가장 중요한지는 검증된 적이 없음. 어느 구간이 중요한지에 따라 데이터, loss 가중치, 사람 개입을 어디에 모을지가 달라지므로 이 가정을 직접 재야 함.

**어떻게 푸나**

저자는 episode를 시뮬레이터 상태 기준으로 free motion, approach(잡기 0.5~1.25초 전), grasp, carry, release 구간으로 나누고 두 가지 측정을 함. Breaking은 저장한 시뮬레이터 상태에서 같은 noise seed로 두 분기를 돌리고, 한쪽만 chunk 첫 4개 action에 수평 push를 더함. 두 분기의 성공률 차이가 그 구간에서 오차 하나가 치르는 비용임. Fixing은 policy를 고정하고 0.8초 window 하나에서만 작동하는 작은 residual policy를 GRPO로 학습함. 학습하지 않은 residual도 무작위 출력만으로 일부 실패를 살리므로, 이 비율을 빼고 학습으로 추가로 살린 실패 비율(learned rescue)을 구함. 마지막으로 policy의 보정 gain, controller 추종 속도, 그리퍼 close 명령 시점을 따로 재서 closed-loop 모델로 합치고, 접근 구간 push의 실패율을 예측함.

**결과**

- LIBERO-Long(긴 순차 조작 과제 10개)에서 VLA 4개(OpenVLA-OFT, π0, π0.5, GR00T N1.7)와 WAM 2개(Cosmos Policy, RynnVLA-002)를 평가함. 6개 policy를 합친 push 비용은 approach 34.1, grasp 13.6, free motion 7.6퍼센트포인트임. approach와 grasp의 차이 20.1퍼센트포인트는 p<0.001이고, 4개 benchmark 8개 suite 중 6개에서 유의함.
- 손이 움직인 거리를 grasp push와 같게 맞춰도 VLA 4개에서 approach가 13.1퍼센트포인트 더 비쌈. push로 생긴 위치 오차 가운데 end-effector가 한 control step에 되돌리는 양은 최대 3.9%임. 그리퍼 close 명령은 정렬이 맞기를 기다리지 않고 나옴.
- 측정값만으로 만든 closed-loop 모델은 VLA의 approach push 실패율을 31.4%로 예측하고 실측은 34.6%임. Cosmos Policy에서는 15.1% 대 25.0%로 맞지 않음.
- Fixing에서 학습으로 추가로 살린 실패는 grasp window가 free motion보다 10.3퍼센트포인트 낮음(policy·과제 조합 15개, 실패 352개). 실로봇 bimanual Franka에서 π0.5 rollout 288회 중 approach 교란 실패가 16회, grasp는 4회임.

**한계**

Breaking과 Fixing은 시뮬레이션에서 공개 checkpoint와 규칙으로 정한 구간만 씀. 실로봇은 π0.5 하나, 과제 4개이며 그리퍼 open·close 명령을 뒤집는 교란 실험을 빼면 approach와 grasp 차이가 유의하지 않음(p=0.17). closed-loop 설명은 LIBERO-Long과 그 controller에서만 확인했고, 정렬을 기다리게 재학습한 OpenVLA-OFT는 push 없는 성공률이 12.8~27.2퍼센트포인트 내려감.

**누리랩 연구와의 연결**

- failure detection/recovery에서 감시와 개입을 잡기 순간보다 접근 구간에 두어야 한다는 측정 근거임. 그리퍼 close 시점에 오차가 얼마나 남는지를 failure 예측 변수로 쓸 수 있음.
- 저장 상태에서 분기를 돌리는 Breaking은 VLA에 대한 counterfactual 개입 도구로 그대로 쓸 수 있음. residual RL이나 test-time 보정을 어느 구간에 둘지 정할 때 비교 기준이 됨.

*대표 그림: OpenVLA-OFT의 LIBERO-Long 한 episode에서 두 측정을 그린 그림임. (a)는 손과 물체 거리 곡선 위에 구간을 표시한 도식임. (b)는 같은 저장 상태에서 밀지 않은 분기는 성공하고 4.7cm 밀린 분기는 실패하는 시뮬레이션 화면이고, (c)는 residual이 작동하는 window 배치임.*

---

### 9. Scaling Gain Estimator: Learning to Allocate Test-Time Compute Dynamically for Vision-Language-Action Models (76점)

[arXiv](https://arxiv.org/abs/2612.02941) · [PDF](https://arxiv.org/pdf/2612.02941) · [alphaXiv](https://www.alphaxiv.org/abs/2612.02941) · [프로젝트 페이지](https://yangchenchen-jin.github.io/SGE-page/)

- **저자**: Yangchenchen Jin, Yuning Han, Yudong Liu, Yunze Man, Lin Duan, Tamer Kahveci, Hongxu Yin, Jingwei Sun
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 74점
- **읽은 원문**: PDF 전문

> VLA의 test-time scaling을 모든 step에 돌리지 않고, 이번 step에서 돌리면 성공률이 얼마나 오를지 예측하는 선형 모델로 돌릴 step만 고름. 세 policy와 세 selector 조합 9개 모두에서 평균 성공률이 매 step scaling보다 높고(일부는 표준편차 안의 차이) episode당 추론 시간은 16~49% 줄어듦.

**무슨 문제인가**

VLA의 test-time scaling(TTS)은 매 step마다 action chunk 후보를 여러 개 뽑고 selector로 하나를 고르는 방식임. 기존 방법(CoVer: contrastive verifier로 후보를 고름, RoboMonkey, TACO: 익숙함 pseudo-count가 가장 높은 후보를 고름)은 모두 매 step에 TTS를 돌리므로 후보 생성과 selector 호출 비용이 계속 듦. π0에 7B reward model인 RoboMonkey를 매 step 붙이면 episode 실행 시간이 3.4배로 늘어남. 저자들은 TTS의 효과가 step마다 크게 다르고, 어떤 step에서는 오히려 성공률을 낮춘다고 관찰함. 그런데 성공 여부는 episode 끝에 한 번만 나오므로 어느 step의 scaling이 도움이 됐는지 직접 알 수 없음.

**어떻게 푸나**

SGE(Scaling Gain Estimator)는 지금 step에 TTS를 돌렸을 때와 안 돌렸을 때의 성공 확률 차이(scaling gain)를 예측함. 입력은 고정된 VLA가 action head 직전에 이미 계산한 2,048차원 표현의 token 평균이고, 출력은 gain 예측값 하나임. 예측값이 θ(기본 0)보다 크면 후보 N개를 뽑아 selector를 부르고, 아니면 원래 action chunk를 그대로 실행함. 학습 데이터는 처음부터 끝까지 도는 평범한 rollout에서 각 step의 TTS 여부를 확률 e로 무작위로 정해 모음. e는 rollout 안에서는 고정하고 rollout 사이에서는 0.1~0.9로 바꿈. 각 step의 label은 episode 성공에서 같은 e의 평균 성공률을 뺀 값에 TTS 여부의 역확률 가중치를 곱해 만듦. 저자들은 이 label이 scaling gain의 unbiased estimate임을 증명함. 선형 모델은 ridge regression으로 학습하며 CPU에서 몇 분이면 끝남. 학습 데이터가 평범한 rollout뿐이므로 expert demonstration도 중간 상태로 되돌리는 state reset도 필요 없음.

**결과**

- 같은 연산량 비교: π0.5와 RoboMonkey를 RoboLab(Isaac Lab 기반 DROID 플랫폼 조작 과제 모음)의 과제 10개에서 돌림. 매 step TTS는 성공률이 TTS 없을 때의 39.4%에서 34.2%로 오히려 내림. SGE는 53.6%이고, 같은 trigger rate의 random skipping은 41.0%, 불확실성 기반 ATTC 방식은 43.3%임.
- SIMPLER(WidowX 조작 과제 4개 시뮬레이션)에서 GR00T N1.7과 CoVer 조합의 성공률이 매 step TTS 51.4%에서 SGE 57.2%로 오름. 이때 SGE가 TTS를 돌린 step은 전체의 30~40%임. 다만 π0와 CoVer 조합은 매 step TTS 59.0%, SGE 60.8%로 표준편차(2.1, 2.6) 안의 차이임.
- 예측이 실제 gain을 가르는지 보려고 π0, SIMPLER에서 SGE가 0 이하로 예측한 step에만 TTS를 돌림. 성공률이 매 step TTS보다 14.6~17.3퍼센트포인트 낮아짐.
- 실로봇(AgileX PiPER 팔, TACO selector) 과제 2개를 과제당 50회 평가함. onion on cube 과제에서 성공률이 SGE 54%, 매 step TTS 50%, 같은 예산의 random skipping 32%임. SGE의 episode 시간은 매 step TTS보다 19% 짧음.

**한계**

실로봇 평가는 과제 2개를 물체 배치 5개에서 10회씩, 과제당 50회 했고 TACO selector 하나만 씀. selector마다 SGE를 따로 학습해야 하고, SIMPLER에서는 selector당 rollout 15,000개(66~103 GPU-hours)를 모음. SIMPLER의 일부 조합은 매 step TTS와의 차이가 표준편차 범위 안이고, 선형 모델보다 큰 estimator는 비교하지 않음.

**누리랩 연구와의 연결**

- test-time optimization을 언제 돌릴지를 episode 성공/실패만으로 학습하는 방법이라, VLA에 verifier나 world model 기반 planning을 붙일 때 호출 시점을 정하는 데 그대로 쓸 수 있음.
- 역확률 가중 label로 step 단위 인과 효과를 추정하는 방식은 failure detection에서 어느 step이 실패에 기여했는지 가리는 문제와 같은 구조임.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 고정된 VLA의 내부 표현을 SGE가 읽어 gain이 θ보다 크면 후보 N개와 selector를 거치고 아니면 원래 action chunk를 실행하는 흐름과, 무작위 TTS rollout에서 만든 unbiased label로 SGE를 학습하는 과정을 보여 줌.*

---

### 10. SnapAct: Efficient Visual-Action Memory for Long-Horizon Vision-Language-Action Models (74점)

[arXiv](https://arxiv.org/abs/2612.03522) · [PDF](https://arxiv.org/pdf/2612.03522) · [alphaXiv](https://www.alphaxiv.org/abs/2612.03522) · [프로젝트 페이지](https://lexvvcy.github.io/SnapAct/)

- **저자**: Lufang Chiang, Yu-Cheng Lin, Kang-Shuo Li, Chi-Pin Huang, Fu-En Yang, Yu-Chiang Frank Wang
- **분야**: VLA · robotics relevance 10/10 · 1차 스크리닝 82점
- **읽은 원문**: PDF 전문

> VLA가 policy를 부를 때마다 이미 encoding한 화면 하나와, 그 사이에 실행한 action chunk를 요약한 token 하나만 memory에 쌓게 함. LIBERO-Mem 평균 성공률을 FrameSamp의 38.5%에서 44.0%로 올리면서 계산량은 12.8배 줄임.

**무슨 문제인가**

물건을 몇 번 옮겼는지 세거나 가려진 물체 위치를 기억해야 하는 과제에서는 현재 화면만 보는 VLA가 실패함. 기존 memory VLA는 별도 VLM으로 frame을 고르거나(MemER), 지난 frame을 모두 저장해 일부를 뽑음(FrameSamp). 이력 전체를 recurrent state 하나로 접는 방식(CAMP)도 있음. 앞의 두 방식은 episode가 길어질수록 계산과 저장량이 늘고, 세 번째 방식은 특정 과거 시점을 따로 꺼내 볼 수 없음. 또 화면만 저장하면 로봇이 무엇을 했는지는 남지 않음. 예를 들어 그릇을 들었다가 같은 자리에 놓으면 매번 같은 장면이 되어 횟수가 화면에 드러나지 않음.

**어떻게 푸나**

SnapAct는 VLM을 고정한 pretrained VLA(SmolVLA, 450M parameter)에 memory를 붙이고 action expert만 학습함. policy를 부를 때마다 VLM이 이미 encoding한 현재 화면의 visual token을 그대로 저장하며, 이를 visual anchor라고 부름. 그다음 실행한 50 step짜리 action chunk는 작은 Transformer encoder가 token 하나로 요약함(action summary token). 이 token은 decoder로 원래 chunk를 다시 만드는 reconstruction loss로 self-supervised 학습하고, decoder는 학습 후 버림. memory는 최근 N개의 (visual anchor, action token) 쌍이며, action expert가 각 layer에서 cross-attention으로 읽어 RMSNorm의 scale과 shift를 조절함. 학습은 demonstration의 실제 관측과 행동으로 memory를 채우는 teacher forcing으로 하고, flow matching loss와 reconstruction loss를 한 단계에서 함께 줄임. 과거 행동을 그대로 베끼는 shortcut을 막으려고 action token을 일정 확률로 지우는 action dropout을 씀.

**결과**

- LIBERO-Mem(LIBERO 위에 반복 횟수, 물체 재배치, 가려진 물체 추적처럼 기억이 필요한 조작 과제 10개를 모은 benchmark)에서 평균 성공률이 44.0%임. memory 없는 SmolVLA는 22.7%, FrameSamp는 38.5%, HAMLET(관측마다 VLM으로 moment token 몇 개를 만들어 요약하는 기존 memory 방법)은 35.2%, CAMP는 29.8%임. 같은 checkpoint, 고정 VLM, 같은 학습 설정에서 비교함.
- RoboMME(세기, 물체 영속성, 참조, 시연 따라 하기 네 종류 기억을 재는 과제 16개)에서 평균 성공률이 FrameSamp의 13.0%에서 18.8%로 오름. 차이는 주로 시연 따라 하기(Imitation) 과제에서 나오며 SnapAct 35.5%, FrameSamp 16.0%임. 절대 성공률은 모든 방법에서 낮음.
- 같은 LIBERO-Mem 조건에서 FrameSamp 대비 step당 계산량은 12.8분의 1, episode당 저장량은 49분의 1, latency는 약 절반임. base policy 대비 계산량은 16.8에서 17.9 GFLOPs로, latency는 step당 1.1 ms 늘어남.
- action token을 빼고 visual anchor만 두면 LIBERO-Mem 38.5%, RoboMME 9.1%로 내림. RoboMME Imitation에서 시험 시점에 시연 action token을 모두 가리면 성공률이 35.5%에서 5.8%로 내림.

**한계**

모든 실험이 시뮬레이션이며 실로봇 과제는 없음. base VLA는 SmolVLA 하나뿐이고, memory를 demonstration으로 채우는 teacher forcing이라 policy 자신의 rollout으로 쌓인 memory에서 생기는 오차 누적은 검증하지 않음. 본문에 프로젝트 페이지 주소는 있으나 코드 공개 여부는 본문에서 확인 불가함.

**누리랩 연구와의 연결**

- 실행한 action chunk를 reconstruction loss로 학습한 token 하나로 요약해 저장하는 설계는 robot memory 연구에서 바로 비교 대상으로 쓸 수 있음.
- 목표에 도달한 episode 중 끝까지 목표 상태를 유지한 비율(Goal Held)이 FrameSamp 69.2%에서 SnapAct 80.0%로 오름. 과제 완료 인식과 과잉 동작 실패를 다루는 failure detection 연구에서 action history를 신호로 쓰는 근거가 됨.

*대표 그림: 위쪽 세 칸은 기존 memory 방식(VLM으로 frame 선택, 전체 frame 균일 샘플링, RNN latent memory)과 각각의 단점을 그린 개념도임. 아래 왼쪽은 chunk마다 snapshot과 action token을 쌍으로 쌓는 SnapAct 구조이고, 오른쪽 막대는 LIBERO-Mem 성공률(22.7, 38.5, 44.0%)과 base policy 대비 상대 FLOPs(1.00, 13.6, 1.06배)임. FrameSamp 대비로 환산하면 SnapAct 계산량은 12.8분의 1임.*

---

### 11. Meta-Learned Test-Time Adaptation of Latent World Models via Counterfactual Supervision (70점)

[arXiv](https://arxiv.org/abs/2612.03543) · [PDF](https://arxiv.org/pdf/2612.03543) · [alphaXiv](https://www.alphaxiv.org/abs/2612.03543)

- **저자**: Riku Inoue, Yu Mitsuzumi, Tomoyasu Shimada, Shogo Sato, Kazuhiko Murasaki, Hideo Saito
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 80점
- **읽은 원문**: PDF 전문

> latent world model을 test-time에 update할 때, 실행한 transition으로 계산한 update를 parameter group마다 얼마나 세게 적용할지 meta-learning으로 배움. AdaJEPA 기준 처음 보는 미로 배치에서 closed-loop 과제 성공률이 54.2%에서 59.8%로 오름.

**무슨 문제인가**

latent world model로 planning할 때 test 환경의 distribution shift가 생기면 예측이 나빠짐. AdaJEPA 같은 test-time adaptation(TTA)은 closed-loop planning 중 방금 실행한 transition의 latent 예측 오차로 world model을 update하고, 바뀐 parameter를 다음 replanning에도 유지함. 그런데 planner가 실제로 쓰는 것은 아직 실행하지 않은 candidate action sequence에 대한 여러 step 예측임. 저자들은 같은 planning state에서 update 전후 예측을 비교해, candidate가 직전 실행 action과 멀수록, horizon이 길수록 update의 이득이 줄고 오히려 나빠지는 예측의 비율이 늘어남을 보임.

**어떻게 푸나**

MeTAPlan(Meta-learned Test-time Adaptation of World Models for Planning)은 기존 TTA의 update 계산은 그대로 두고, 그 update에 parameter group별 배율을 곱함. AdaJEPA에서는 predictor 마지막 Transformer block과 출력 LayerNorm을 5개 group, encoder projection head를 3개 group으로 나눔. 배율은 GRU 기반 scaling model이 replanning step마다 예측함. 입력은 group별 gradient 크기, 이번 update 방향과 현재 parameter가 pretrained 값에서 벗어난 방향 사이의 cosine similarity임. 최근 실행 action과 planner(CEM, cross-entropy method)의 마지막 candidate 통계도 함께 넣음. meta-training 중에는 simulator를 같은 상태에서 분기시켜 candidate action sequence를 실제로 실행했을 때의 미래 관측을 얻음(counterfactual supervision). update 후 candidate 예측 오차를 update 전 오차로 나눈 비율을 horizon 1~5 step에 걸쳐 가중합하고, 이 값이 줄도록 scaling model을 학습함. test-time에는 scaling model을 고정하고, ground-truth 미래 없이 배율만 예측함.

**결과**

- AdaJEPA에서 20 replanning step 안의 과제 성공률을 잼. DiverseMaze(미로 배치가 다양한 point navigation 과제)의 처음 보는 배치 5개에서 Baseline TTA 54.2%가 59.8%로 오름. paired 95% 신뢰구간은 1.2~10.1퍼센트포인트임.
- PushT(T자 블록을 목표 상태로 미는 조작 과제)의 시각 변화 6종(blur, noise, 어두운 조명, agent·block·anchor 색 변경)에서는 55.8%가 58.8%로 오름. PushObj(모양이 다른 블록을 목표 상태로 미는 조작 과제)의 처음 보는 모양 3개에서는 43.1%가 44.2%로 올랐지만 신뢰구간이 0을 포함함.
- 가장 강한 대조군과 비교하면 차이가 작음. meta-training과 같은 추가 데이터로 world model을 fine-tuning한 baseline은 DiverseMaze에서 58.0%임. 배율 하나만 학습한 baseline은 시각 변화에서 58.1%임.
- 검증 세트 ablation에서 candidate 미래 대신 실행한 transition 오차로 meta-training하면 PushObj 40.1%, DiverseMaze 52.6%로 검증 세트의 Baseline TTA(42.0%, 54.2%)보다 낮아짐. MeTAPlan은 43.2%, 60.7%임.

**한계**

모든 실험이 시뮬레이션이고 실로봇 실험은 없음. meta-training에 simulator 분기가 필요해 실제 환경에서 바로 학습하기 어려움. DINO-WM(DINOv2 feature 위에서 학습한 latent world model, 16.4%에서 16.9%)과 PointMaze-Medium dynamics 변화에서는 뚜렷한 이득이 없음. 코드 공개 주소는 본문에서 확인 불가함.

**누리랩 연구와의 연결**

- world model의 test-time optimization에서 무엇을 기준으로 update를 평가해야 하는지 다룸. 실행한 transition 오차와 planning에 필요한 candidate 예측 오차가 어긋난다는 분석은 world model 기반 manipulation planning 연구의 점검 항목으로 쓸 수 있음.
- simulator 분기로 얻은 counterfactual 미래를 학습 신호로만 쓰고 test-time에는 쓰지 않는 구조임. counterfactual reasoning을 학습 단계에 넣는 방식의 사례로 참고할 만함.

*대표 그림: 측정 결과가 아니라 문제 설정을 그린 개념도임. 왼쪽은 실행한 transition의 latent 예측 오차로 world model을 update하는 과정임. 오른쪽은 update된 모델이 실행하지 않은 candidate sequence들의 미래를 h=1부터 H까지 예측하는 planning 과정이고, 아래에 두 과정의 불일치를 표시함.*

---

### 12. Knowing When to Yield: An Anatomy of Runtime Failure Alarms for Chunked Diffusion Policies (70점)

[arXiv](https://arxiv.org/abs/2612.02664) · [PDF](https://arxiv.org/pdf/2612.02664) · [alphaXiv](https://www.alphaxiv.org/abs/2612.02664)

- **저자**: Rui Zhu, Gaoyuan Du, Ivy Liang, Ruixuan Liu, Jian Cui, Xurui Li, Chen Xiong, Zihao Wang 외 3명
- **분야**: Failure Detection · robotics relevance 9/10 · 1차 스크리닝 76점
- **학회**: AAAI 2027 채택 · 근거: comments에 "Accepted at AAAI 2027. 30 pages, including 20 pages of supplementary material"
- **읽은 원문**: PDF 전문

> chunked diffusion policy용 학습 없는 runtime 실패 경보를, 실제로 결정을 내리는 시점 기준으로 다시 평가한 감사(audit) 연구임. episode 길이만으로 AUROC 0.997 이상이 나오는 누출이 있음. 이를 걷어내면 strong Push-T(random-crop augmentation을 넣은 원래 학습법의 policy, 성공률 52~64%)에서 8번째 replan 시점의 경보 AUROC는 평균 0.574로 내려감.

**무슨 문제인가**

기존 방법 Sentinel의 STAC(연속한 예측 시점에 새로 뽑은 action 분포 사이의 통계적 거리) 같은 runtime 실패 경보는 보통 rollout 전체가 끝난 뒤 AUROC로 평가되고, 그 경보로 무엇을 할지와는 따로 평가됨. Push-T나 robomimic처럼 성공하면 episode가 일찍 끝나는 benchmark에서는 실패 episode가 항상 더 길어짐. 그래서 점수를 누적하거나 최댓값을 취하는 경보는 실패 신호가 아니라 경과 시간을 읽어 점수가 높게 나올 수 있음. 생존 분석에서 말하는 informative censoring 문제이며, 경보가 실제 배포에서 유용한지 판단하기 어렵게 만듦.

**어떻게 푸나**

저자는 새 detector를 제안하지 않고, 고정된 diffusion policy 위의 학습 없는 경보 여러 개를 같은 calibration 아래 비교함. 비교 대상은 boundary coherence(지금 실행 중인 chunk의 남은 부분과 새로 뽑은 K개 chunk 중 가장 가까운 것의 거리), STAC 계열 집합 거리(MMD, energy, Chamfer), 샘플 분산, embedding kNN OOD 점수임. 기준선으로 episode 길이만 쓰는 detector와, 길이는 유지하고 replan별 점수를 episode 사이에 섞는 permutation null을 둠. 주 평가는 생존 분석의 landmarking을 따른 prefix AUROC임: W번째 replan까지 아직 실행 중인 episode만 남기고, 처음 W개 점수로 최종 성공 여부를 맞히게 함. 경보 threshold는 성공 episode의 점수 분위수로 conformal 방식으로 정함. 마지막으로 경보의 두 쓰임새를 잼: 경보가 울린 episode를 fallback에 넘기는 deferral과, 경보 시 chunk를 다시 뽑는 training-free 재샘플링 복구임.

**결과**

- episode 길이 detector는 Push-T·Square·Can의 10개 run 모두에서 같은 결과를 냄. strong Push-T(3 seed)에서 boundary coherence의 rollout 최댓값 AUROC는 0.687이고 permutation null은 0.64~0.65임. W=8 prefix AUROC는 seed별로 0.590, 0.527, 0.603으로 내려감.
- 어떤 신호가 쓸모 있는지는 policy 수준과 과제에 따라 바뀜. random-crop augmentation을 뺀 weak Push-T에서는 STAC-MMD가 0.801로 가장 높음. robomimic Square(조작 과제, 성공률 16~25%)에서는 embedding OOD 점수의 AUROC가 두 seed에서 0.89와 0.93으로 가장 높음. strong policy의 robomimic Can(조작 과제, 성공률 80.3%)에서는 coherence가 0.866으로 null 0.74보다 높음.
- coherence 경보로 episode의 30%를 fallback에 넘기면(Push-T 개발용 seed, 경보 기준 α=0.3) 남긴 episode의 성공률이 64%에서 72.4%로 오름. Can에서는 78.7%에서 92.8%로 오름. fallback을 실제로 실행하지 않은 사후 계산임.
- 경보가 울릴 때 chunk를 다시 뽑는 복구는 짝지은 2,000 episode에서 성공률 차이가 0.25퍼센트포인트이고, 95% 신뢰구간(-2.4~+2.9퍼센트포인트)이 0을 포함함. 매 step 다시 계획하면 Push-T 성공률이 65.3%에서 28~35%로 내려감.

**한계**

시뮬레이션의 준정적 조작 과제 3개(Push-T, Square, Can)와 한 구조의 diffusion policy만 다뤘고, 실로봇 실험과 VLA 규모 모델, 학습된 monitor는 범위 밖임. deferral 이득은 fallback을 실행하지 않은 사후 계산이며, fallback 성공률을 상수로 가정한 utility 분석에 기댐. 본문에 코드 주소는 없음.

**누리랩 연구와의 연결**

- failure detection을 연구할 때 episode 길이 detector와 길이 보존 permutation null, prefix AUROC를 기본 기준선으로 넣는 평가 규약으로 바로 가져다 쓸 수 있음.
- 경보 후 단순 재샘플링이 효과가 없었던 결과는, failure recovery에서 world model이나 value로 방향을 정하는 복구가 필요한 근거로 쓸 수 있음.

*대표 그림: fallback 성공 확률(가로축)과 fallback 비용(세로축)에 따라, 가장 좋은 α의 경보 deferral이 full autonomy보다 기대 utility를 얼마나 올리는지 색으로 그린 heatmap임. 왼쪽 strong Push-T coherence 경보는 fallback 성공 확률이 약 0.45 이상일 때부터 이득이고, 오른쪽 weak Square OOD 경보는 더 낮은 확률에서도 이득임.*

---

### 13. Look Back, Look Ahead, Act Now: Bridging World Prediction and Robot Action (68점)

[arXiv](https://arxiv.org/abs/2612.04141) · [PDF](https://arxiv.org/pdf/2612.04141) · [alphaXiv](https://www.alphaxiv.org/abs/2612.04141)

- **저자**: Zuoxu Wang, Davood Soleymanzadeh, Minghui Zheng, Xiao Liang
- **분야**: VLA · robotics relevance 10/10 · 1차 스크리닝 74점
- **읽은 원문**: PDF 전문

> 미래 영상을 만들지 않고 다음 단계가 끝났을 때의 장면을 작은 latent 후보 4개로 예측해 VLA 행동에 넣고, 예측을 믿을지는 학습된 gate가 정함. RLBench 18개 과제 평균 성공률이 미래 정보를 끈 같은 policy의 91.44%에서 94.67%로 오름.

**무슨 문제인가**

world model을 붙인 VLA(world-action model)는 미래 영상을 생성해 행동을 이끄는데, 영상 생성은 계산이 비싸고 틀린 예측이 행동을 그르침. 미래를 pretrained feature 공간에서 통째로 예측해도 차원이 크고 행동과 무관한 token이 대부분임. 또 컵 여러 개 중 아무거나 놓아도 되는 과제처럼 정답이 여럿이면 미래를 하나로 예측할 때 서로 다른 해를 평균 내는 문제가 생김. 그래서 어떤 미래를 쓸지와 그 미래를 언제 믿을지를 함께 정해야 함.

**어떻게 푸나**

GateWAM은 BridgeVLA(PaliGemma 기반 3D heatmap VLA)를 고정 backbone으로 두고, 과거 keyframe 2개와 현재 관측에 미래 목표를 더해 행동을 예측함. 미래 목표는 현재 조작 단계가 끝난 시점의 관측(stage-end goal)이며, 학습 때는 시뮬레이터 완료 조건으로 뽑음. future compressor가 이 미래 feature를 64개의 128차원 code로 압축하고, decoder는 현재 feature 대비 변화량을 복원함. 작은 conditioning head가 먼저 현재 조작 단계와 대상 물체를 추정함. MFP(Multi-Future Prediction)는 현재·과거 feature와 추정된 단계·대상을 입력받아 미래 code 후보 K=4개를 내고, Hungarian matching으로 여러 정답 미래에 맞춰 학습함. 후보마다 coarse-to-fine 행동 예측의 coarse 단계에서 3개 시점의 heatmap을 만들고, 시점 간 reprojection 불일치가 가장 작은 후보를 고름. GateNet(신뢰도 gate MLP)은 후보 간 분산, 미래 정보를 끈 goal-off 분기와의 차이, 로봇 상태 등을 보고 미래 조건 행동과 goal-off 행동 중 하나를 고름. GateNet의 정답 label은 두 분기를 같은 상태에서 실행해 본 counterfactual rollout의 이득·손해로 만듦.

**결과**

- RLBench(시뮬레이션 Franka 조작 과제 18개, 과제당 시험 25회) 평균 성공률이 94.67%임. 같은 policy에서 미래 정보를 끈 Goal OFF는 91.44%, gate 없이 MFP만 쓰면 92.44%, 정답 미래를 넣은 oracle은 95.19%임.
- 논문에 보고된 기존 수치와 비교하면 ActiveVLA(active perception을 넣은 3D 조작 VLA) 91.8%, BridgeVLA 88.2%보다 높음. 정답이 여럿인 Place Cups는 88.0%로 ActiveVLA 65.6%보다 높지만, 자체 Goal OFF도 88.0%라 이 차이는 미래 예측의 효과로 보기 어려움.
- COLOSSEUM(시각 교란 14종 아래 RLBench 과제)에서 66.2%로 ActiveVLA 65.9%와 비슷하고, GemBench(일반화 수준 4단계)에서 52.68%로 ActiveVLA 51.3%보다 조금 높음.
- 실제 Franka FR3에서 과제 3개(컵 놓기, 컵 쌓기, 블록 쌓기)를 과제당 30회 시험함. 평균 성공률이 61.1%로 Goal OFF 50.0%, BridgeVLA 40.0%, RVT-2(point cloud를 여러 시점으로 렌더링해 heatmap으로 행동을 예측하는 policy) 33.3%보다 높음.

**한계**

미래 목표 label과 GateNet label을 만들려면 시뮬레이터 완료 조건과 counterfactual rollout이 필요하고, 실로봇에서는 stage-end 목표를 사람이 주석함. gate의 이득은 K=4에서만 뚜렷하고 K=5, 6에서는 92.89%, 92.22%로 내려가며 GateNet holdout AUC도 0.56~0.79로 조건에 따라 차이가 큼. 기존 방법 수치는 대부분 원 논문에서 옮긴 것이고 코드 공개 여부는 본문에서 확인 불가함.

**누리랩 연구와의 연결**

- 예측한 미래를 그대로 쓰지 않고 counterfactual rollout으로 학습한 gate가 쓸지 말지 고르는 구조는, world model 예측 오류를 행동 전에 걸러내는 failure detection 연구의 비교 대상이 됨.
- 정답이 여럿인 manipulation에서 미래 후보를 여러 개 두고 기하 일관성으로 고르는 방식은 test-time 선택의 단순한 기준선으로 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 GateWAM의 방법 구조를 그린 그림임. RGB-D 관측을 PaliGemma로 인코딩하고, MFP가 낸 미래 latent 4개가 coarse·fine 단계의 SCFF(단계에 따라 미래 feature 세기를 조절하는 모듈)와 temporal attention을 거쳐 행동으로 이어짐. GateNet과 cross-view 선택이 goal-off policy와의 전환을 맡는 흐름도 그려져 있음.*

---

### 14. Action-aware visual steering for world-action models (64점)

[arXiv](https://arxiv.org/abs/2612.03768) · [PDF](https://arxiv.org/pdf/2612.03768) · [alphaXiv](https://www.alphaxiv.org/abs/2612.03768) · [프로젝트 페이지](https://tev-fbk.github.io/rare/)

- **저자**: Guofeng Mei, Zanxi Ruan, Qinfeng Xiao, Jaime Corsetti, Chenhan Jiang, Marco Cristani, Yiming Wang, Fabio Poiesi
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 74점
- **읽은 원문**: PDF 전문

> world-action model의 고정된 vision encoder 중간 feature를 instruction에 맞춰 작은 각도로 회전시켜, token 수를 늘리지 않고 각 token에 행동 관련 정보를 더 담게 함. RoboTwin 2.0 전체 50개 과제에서 future token(WAM이 예측하는 미래 frame을 나타내는 token) 24개일 때 평균 성공률이 같은 조건 fine-tuning baseline보다 4.3퍼센트포인트 높음.

**무슨 문제인가**

world-action model(WAM: 미래 관측 예측과 로봇 action 생성을 함께 학습하는 모델)은 흔히 사전학습된 vision encoder를 고정하고 현재 관측을 token으로 바꿈. 계산량을 줄이려고 token 수를 적게 쓰면 token 하나가 넓은 영역을 요약하게 됨. 이때 무엇을 남길지는 encoder의 사전학습 목표가 정하므로, 지시된 행동에 필요한 정보가 빠질 수 있음. instruction은 그 뒤의 predictor에만 들어가고 encoder 표현 자체는 행동과 무관하게 고정됨.

**어떻게 푸나**

RARE(Relevance-supervised Action-aware Rotation of Encoder features)는 고정된 encoder 블록 사이에 작은 steering module을 넣음. 각 module은 instruction token과 superpixel 영역 descriptor(외형, 위치, 크기, 카메라)를 context로 cross-attention을 계산함. 그 결과로 feature의 크기는 그대로 두고 방향만 상한이 있는 각도 안에서 돌림(bounded rotation). 그래서 token 수, 공간 grid, WAM의 denoising 일정은 바뀌지 않음. 어느 영역을 더 돌릴지는 instruction에 대한 attention을 superpixel 단위로 모아 정하고, 같은 attention에서 token별 relevance 분포도 예측함. 학습 때는 이 relevance를 두 target에 KL로 맞춤: 시연 영상에서 현재와 미래 latent 차이가 큰 곳(observed-change), action loss의 gradient×input이 큰 곳(action-sensitivity). 배포 때는 현재 이미지와 instruction만으로 action chunk마다 한 번 encoder를 돌림.

**결과**

- RoboTwin 2.0(양팔 조작 시뮬레이션 과제 50개, clean과 randomized 장면, 과제·설정마다 100 episode)에서 base 모델은 1B 크기 EfficientWAM임. future token 60개일 때 평균 성공률이 steering 없이 같은 횟수만큼 fine-tuning한 baseline의 80.8%에서 82.0%로 오름. 240개일 때는 83.7%에서 85.0%로 오름.
- future token을 60개에서 24개로 줄일 때 baseline은 4퍼센트포인트 넘게 내리지만 RARE는 1.2퍼센트포인트만 내려 60개 baseline(80.8%) 수준을 유지함. 112개 RARE(84.1%)는 240개 fine-tuned baseline(83.7%)보다 높음.
- future token 60개에서 relevance supervision을 빼면 평균 성공률이 RARE의 82.0%에서 81.1%로 내려 baseline 80.8%에 가까워짐. 저자는 이득 대부분이 supervision에서 온다고 봄. 같은 크기의 일반 cross-attention adapter는 0.3퍼센트포인트만 올림.
- 추가 비용은 parameter 5.6M, 연산량 0.4% 증가임. A800 closed-loop latency는 240.5ms에서 264.1ms로 약 10% 늘고 peak memory는 같음.

**한계**

실험은 RoboTwin 2.0 시뮬레이션과 EfficientWAM 하나뿐이고 실로봇 실험은 없으며, 저자도 실로봇과 다른 WAM 확장을 향후 과제로 둠. 대부분 조건에서 이득은 1~2퍼센트포인트 수준이고 평가는 episode 짝이 맞지 않는 unpaired 비교임. 본문 Fig. 4의 성공 사례는 별도 12 episode 평가에서 고른 것으로, 전체 평가의 같은 episode에서는 RARE가 실패하고 baseline이 성공했다고 저자가 밝힘.

**누리랩 연구와의 연결**

- VLA나 world model의 관측 encoder를 고정한 채 instruction 조건으로 표현만 바꾸는 방법이라, token 예산이 작은 효율형 policy에서 encoder를 어떻게 적응시킬지 비교 대상이 됨.
- 시연의 미래 frame 변화와 action loss gradient로 '어디가 행동에 중요한지'를 label 없이 만드는 방식은 active perception이나 failure 원인 위치 찾기의 supervision으로 옮겨 볼 수 있음.

*대표 그림: RARE의 구조를 그린 개념도이며 측정 결과는 없음. 위쪽 배포 단계에서는 instruction과 superpixel descriptor가 고정된 encoder 사이 steering module을 조건화하고, steered token이 WAM의 video expert와 action expert로 들어감. 아래쪽 학습 단계에서는 change target과 action-sensitivity target으로 relevance를 KL 학습함.*

---

### 15. Safe Recovery from Uncertainty for Learned Robot Policies using Jacobian Descent (58점)

[arXiv](https://arxiv.org/abs/2612.03427) · [PDF](https://arxiv.org/pdf/2612.03427) · [alphaXiv](https://www.alphaxiv.org/abs/2612.03427)

- **저자**: Wilbert Peter Empleo, Angel Manuel Montejo Quesada, Chengyandan Shen, Iñigo Iturrate
- **분야**: Failure Recovery · robotics relevance 9/10 · 1차 스크리닝 72점
- **학회**: ICRA·IROS·RA-L 계열 양식 (추정) · 근거: IEEE 2단 양식, 8쪽
- **읽은 원문**: PDF 전문

> 학습된 policy가 학습 분포 밖(OOD) 상태에 들어갔을 때, 불확실성을 관측으로 미분한 Jacobian에서 줄일 수 있는 성분만 골라 그 방향으로 움직이는 방식으로 분포 안으로 되돌아오게 함. 위치와 토크 불확실성이 서로 충돌하는 실로봇 peg-in-hole 과제에서 성공률을 scalar gradient recovery의 8%에서 76%로 올림.

**무슨 문제인가**

학습된 robot policy는 demonstration 분포 밖 상태에서 성능이 낮아지고 안전하지 않게 움직일 수 있음. 기존 uncertainty 기반 recovery는 불확실성 하나(scalar)의 gradient를 따라 내려가 분포 안 상태로 돌아가게 함. 그런데 관측 차원 여러 개의 불확실성이 서로 충돌하면 이 gradient가 엉뚱한 방향을 가리킴. 예를 들어 토크 불확실성을 줄이려고 움직이면 위치 불확실성이 커지는 경우임.

**어떻게 푸나**

먼저 앙상블 모델(EM), Gaussian process(GP), evidential deep learning(EDL) 중 하나로 policy 행동의 불확실성을 행동 차원별로 추정함. 이 불확실성을 관측으로 미분한 행렬을 Uncertainty Jacobian이라 부르며, 행은 행동 차원, 열은 관측 차원임. aggregator라는 함수가 이 Jacobian을 관측 공간의 이동 방향 하나로 줄임. 본 실험에서 aggregator는 과제 지식으로 손으로 정한 마스크이고, 줄일 수 있는 불확실성 성분만 남기고 나머지는 0으로 둠. 불확실성 크기가 임계값 이하면 원래 policy 행동을 쓰고, 넘으면 이 방향으로 한 걸음 움직이는 recovery 행동을 씀. 저차원 toy 환경에서는 Hamilton-Jacobi(HJ) reachability로 유한 시간 안에 저불확실성 영역에 도달하는 초기 상태 집합을 계산함. 이 집합 밖이면 정지 같은 fallback 동작으로 넘어감. aggregator를 CEM(cross-entropy method)이나 BOCS(조합 구조 Bayesian optimization)로 rollout 성공률에 맞춰 찾는 실험도 함.

**결과**

- Particle Integrator(2차원 평면에서 점을 목표로 옮기는 toy 과제, 학습 데이터는 한 축 위로만 제한)에서 OOD 성공률을 100회 rollout으로 잼. recovery 없이는 EM과 GP 모두 2%임. scalar gradient recovery는 40%와 19%, Jacobian recovery는 58%와 77%로 오름. EDL은 Jacobian recovery로도 0%임.
- 실로봇 torque-aware peg-in-hole(UR5e로 z방향 힘을 주며 peg를 끼우고, 잡는 위치를 어긋나게 해 OOD를 만듦)에서 25회 rollout 성공률을 잼. scalar gradient recovery는 EM 8%, GP 4%로 recovery 없는 12%, 16%보다 낮음. Jacobian recovery는 EM 76%, GP 52%로 오름.
- 위치 불확실성만 있는 실로봇 peg-transfer 과제에서는 두 recovery 방식이 같은 72%(18/25)임. 불확실성끼리 충돌하지 않으면 Jacobian 방식의 이점이 없음을 보임.
- 자동으로 찾은 aggregator는 손으로 정한 것과 비슷하거나 낮음. peg-in-hole에서 손 설계 76%, CEM 64%, BOCS 56%임.

**한계**

aggregator를 정하려면 시스템 dynamics와 어느 관측 차원이 어느 행동으로 줄어드는지 알아야 하고, HJ 보증도 dynamics를 아는 2차원 toy 환경에서만 계산함. 실로봇 실험은 관측 3~4차원의 과제 2개, 조건당 25회이며 visuomotor policy는 다루지 않음. 초록의 58~77% 향상은 Particle Integrator의 절대 성공률에 해당하며, 본문에 코드 공개 주소는 없음.

**누리랩 연구와의 연결**

- failure recovery를 재학습 없이 test-time에 불확실성 Jacobian을 따라가는 최적화로 푼 사례임. 여러 불확실성 성분이 충돌하는 상황을 명시적으로 다룬다는 점이 VLA OOD recovery 설계에서 비교 기준이 됨.
- EDL처럼 gradient가 불연속인 불확실성 표현은 recovery 방향을 주지 못한다는 결과는 failure detection용 불확실성 추정기를 고를 때 참고가 됨.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 개념도임. 왼쪽은 UR5e와 Cranfield 조립 benchmark 부품으로 꾸민 실험 환경이고, 가운데는 불확실성 임계값과 reachable set 포함 여부로 nominal policy, recovery, fallback 제어기 중 하나를 고르는 흐름임. 오른쪽은 불확실성 지형과 HJ reachable set 안의 하강 경로를 보여 줌.*

---

## 오늘의 흐름

- **미래 예측을 행동 생성에 붙이는 world-action model**: 미래 장면과 행동을 함께 예측하는 world-action model(WAM)에서, 미래 예측 쪽을 RL로 다시 학습하거나 행동 예측을 돕는 예측 대상을 더하는 논문이 여럿 나옴. 미래 예측을 실행 성공률로 학습하는 방식, vision encoder 중간 feature를 instruction에 맞춰 작은 각도로 회전시키는 방식, 신체 부위별 접촉을 적은 구조화 code를 함께 예측하는 방식이 있음. 대형 video model 위에 행동 출력을 붙여 공개한 policy와, 미래 영상 대신 다음 단계 장면을 latent로 예측하는 방식도 나옴. [To Imagine Is to Decide](https://arxiv.org/abs/2612.03011), [Action-aware visual steering](https://arxiv.org/abs/2612.03768), [SomaWAM](https://arxiv.org/abs/2612.04358), [Praxis-1](https://arxiv.org/abs/2612.04352), [Look Back, Look Ahead, Act Now](https://arxiv.org/abs/2612.04141)
- **사람 영상으로 배우는 행동 조건 world model**: 손이나 로봇 팔의 미래 움직임을 입력받아 장면 점들의 3D 궤적이나 미래 영상과 접촉 위치를 예측하는 world model이 나옴. RobotZero는 사람 손 영상만으로 학습해 그리퍼·dexterous hand·humanoid 손의 미래를 예측함을 보였음. 두 논문 모두 closed-loop planning 실험은 없음. [AfterMath](https://arxiv.org/abs/2612.04328), [RobotZero](https://arxiv.org/abs/2612.03019)
- **VLA memory를 길게 쓰는 두 방향**: 하나는 policy를 부를 때마다 이미 encoding한 화면 하나와 action chunk를 요약한 token 하나만 memory에 쌓아 계산량을 낮추는 방향임. 다른 하나는 에피소드 시작부터의 프레임 수백 장을 압축 없이 넣고, 과거 사건을 서술하는 reasoning을 함께 학습하는 방향임. [SnapAct](https://arxiv.org/abs/2612.03522), [LongContextVLA](https://arxiv.org/abs/2612.03534)
- **실패 구간 측정과 복구 방법**: VLA가 취약한 구간이 잡는 순간보다 그 직전의 접근 구간이라는 측정이 나옴. 실패 경보 평가에서는 episode 길이만으로도 실패를 맞힐 수 있어(AUROC 0.997 이상) 경보 성능이 부풀려진다는 감사 결과도 나옴. 복구 쪽에서는 학습 분포 밖에 들어간 policy가 불확실성의 Jacobian을 따라 학습 분포 안으로 돌아오는 방법과, 재시도와 목표 변경을 실행 결과로 배우는 방법이 나옴. [Not Where You Think](https://arxiv.org/abs/2612.03212), [Knowing When to Yield](https://arxiv.org/abs/2612.02664), [Safe Recovery from Uncertainty](https://arxiv.org/abs/2612.03427), [ActiveMoMa](https://arxiv.org/abs/2612.03729)
- **test-time 계산을 언제, 얼마나 쓸지 학습**: test-time scaling(추론할 때 행동 후보를 여러 개 뽑아 고르는 방식)을 돌릴 step을 성공률 이득 예측으로 고르는 방법은, 모든 step scaling보다 성공률이 높고 추론 시간이 16~49% 줄었음. world model의 test-time update 세기를 meta-learning으로 정하는 방법은 처음 보는 미로 배치에서 성공률을 54.2%에서 59.8%로 올렸음. [Scaling Gain Estimator](https://arxiv.org/abs/2612.02941), [Meta-Learned Test-Time Adaptation](https://arxiv.org/abs/2612.03543)

## 해볼 만한 연구

### 접근 구간에 test-time 계산을 몰아 주기

- 질문: VLA의 test-time scaling을 그리퍼 close 명령 직전의 접근 구간에만 돌리면, 학습된 step 선택기만큼 성공률을 올리면서 계산을 줄일 수 있는지 밝힘.
- 첫 실험: LIBERO-Long(여러 단계로 된 장기 조작 과제 모음)에서 π0.5와 RoboMonkey(행동 후보를 여러 개 뽑고 verifier로 고르는 test-time scaling 방법)로 세 조건을 비교함. 모든 step scaling, Scaling Gain Estimator가 고른 step, 접근 구간 step만 scaling하는 조건의 성공률과 episode당 추론 시간을 잼.
- 가장 가까운 연구: [Scaling Gain Estimator](https://arxiv.org/abs/2612.02941)는 step을 고르는 선형 모델을 rollout으로 학습하지만 과제 단계 구조는 쓰지 않음. [Not Where You Think](https://arxiv.org/abs/2612.03212)는 접근 구간이 취약함을 측정만 하고 test-time 개입은 하지 않음.

### 예측한 3D 궤적과 실제 궤적의 차이로 실패 경보 만들기

- 질문: 행동 조건 world model이 예측한 물체 3D 궤적과 실제 관측 궤적의 차이가, 실제 결정 시점에 실패를 미리 알려 주는지 밝힘.
- 첫 실험: Push-T(T자 블록 밀기)와 Square(사각 고리를 막대에 끼우기)에서 diffusion policy를 돌리며 replan마다 예측 궤적 오차를 점수로 씀. episode 앞부분만 보고 잰 AUROC로 기존 학습 없는 경보와 비교하고, episode 길이를 유지한 채 label을 섞은 무작위 기준보다 높은지 확인함.
- 가장 가까운 연구: [Knowing When to Yield](https://arxiv.org/abs/2612.02664)는 policy 내부 신호만으로 경보를 만들고 평가 규약을 제시함. [AfterMath](https://arxiv.org/abs/2612.04328)는 행동을 넣으면 3D 궤적을 예측하지만 실패 감지 실험은 하지 않음.

### 실행 결과 label로 VLA의 복구 선택 학습하기

- 질문: 저장된 실패 상태에서 재시도와 목표 변경을 실제로 실행해 만든 label이, 단일 VLA policy의 복구 판단에도 쓸모가 있는지 밝힘.
- 첫 실험: LIBERO 실패 상태를 저장하고 각 상태에서 재시도와 다른 하위 목표를 실행해 성공 여부를 label로 만듦. 이 label로 학습한 복구 선택기와 VLM 판단 기반 선택기의 과제 성공률과 실패로 끝난 재시도 횟수를 비교함.
- 가장 가까운 연구: [ActiveMoMa](https://arxiv.org/abs/2612.03729)는 같은 절차를 skill 호출형 VLM agent에서 썼고 저수준 VLA 행동은 다루지 않음. [To Imagine Is to Decide](https://arxiv.org/abs/2612.03011)는 시뮬레이터 상태를 복원해 미래를 바꿔 실행하지만 복구가 아니라 post-training 신호로 씀.

## 꼭 읽을 논문

- [Praxis-1: From Video Pretraining to Robot Control](https://arxiv.org/abs/2612.04352): 대형 video model 기반 robot policy의 가중치와 코드가 공개됐고, 오차를 영상 예측과 행동 변환으로 나눈 분석이 있음.
- [To Imagine Is to Decide](https://arxiv.org/abs/2612.03011): world-action model의 미래 예측을 실행 성공률로 학습하는 post-training 방식을 제시함.
- [Not Where You Think: Which Steps Matter to Robot Policies](https://arxiv.org/abs/2612.03212): failure detection과 recovery를 어느 구간에 둘지 정할 측정 근거를 줌.
- [LongContextVLA](https://arxiv.org/abs/2612.03534): 프레임 수백 장을 그대로 쓰는 robot memory 기준선이며, 실로봇 기억 과제 평균 성공률을 가장 강한 baseline의 44.4%에서 74.4%로 올림.
- [Knowing When to Yield](https://arxiv.org/abs/2612.02664): failure 경보 연구에서 episode 길이로 성능이 부풀려지는 것을 막는 평가 규약을 그대로 가져다 쓸 수 있음.

---

<details>
<summary><strong>전체 1차 스크리닝 결과 (595편, 점수순)</strong></summary>

<table><thead><tr><th>#</th><th>제목</th><th>점수</th><th>Robotics</th><th>분야</th><th>한 줄 근거</th></tr></thead><tbody>
<tr><td>1</td><td><a href='https://arxiv.org/abs/2612.03522'>SnapAct: Efficient Visual-Action Memory for Long-Horizon Vision-Language-Action Models</a></td><td>82</td><td>10</td><td>VLA</td><td>장기 memory 의존 조작용 VLA의 시각-행동 memory를 효율화함. robot memory 핵심 주제와 직접 일치함</td></tr>
<tr><td>2</td><td><a href='https://arxiv.org/abs/2612.03011'>To Imagine Is to Decide: Post-Training World-Action Models with Hierarchical Credit Assignment</a></td><td>82</td><td>10</td><td>World Model</td><td>world-action model을 계층적 credit assignment로 post-training함. 상상을 결정에 쓰는 방식이 새롭고 핵심 주제와 일치함</td></tr>
<tr><td>3</td><td><a href='https://arxiv.org/abs/2612.04352'>Praxis-1: From Video Pretraining to Robot Control</a></td><td>82</td><td>10</td><td>VLA</td><td>27B 비디오 foundation model 위에 action expert를 얹어 미래 영상과 행동을 함께 denoise하는 world-action 정책으로 규모와 관련성이 큼</td></tr>
<tr><td>4</td><td><a href='https://arxiv.org/abs/2612.03543'>Meta-Learned Test-Time Adaptation of Latent World Models via Counterfactual Supervision</a></td><td>80</td><td>9</td><td>World Model</td><td>latent world model의 test-time 적응을 counterfactual supervision과 meta-learning으로 함. 우선 주제와 정확히 일치함</td></tr>
<tr><td>5</td><td><a href='https://arxiv.org/abs/2612.04328'>AfterMath: Predicting 3D World Motion from Human and Robot Actions</a></td><td>80</td><td>9</td><td>World Model</td><td>사람·로봇 action 조건 3D point trajectory 예측으로 action-conditioned world motion을 직접 모델링함</td></tr>
<tr><td>6</td><td><a href='https://arxiv.org/abs/2612.03019'>RobotZero: Learning Embodiment-Agnostic Action-Contact World Modeling from Human Videos</a></td><td>78</td><td>10</td><td>World Model</td><td>인간 egocentric 영상에서 embodiment 무관 action-contact world model을 학습함. 데이터 확장성과 전이 가능성이 큼</td></tr>
<tr><td>7</td><td><a href='https://arxiv.org/abs/2612.03212'>Not Where You Think: Which Steps Matter to Robot Policies</a></td><td>77</td><td>9</td><td>VLA</td><td>VLA에서 중요한 step이 접촉 이벤트라는 가정을 검증함. 어느 step이 결과를 좌우하는지 새 통찰을 주는 분석임</td></tr>
<tr><td>8</td><td><a href='https://arxiv.org/abs/2612.03534'>LongContextVLA: Scaling Robot Memory to Hundreds of Images via Reasoning</a></td><td>76</td><td>10</td><td>VLA</td><td>수백 장 이미지를 reasoning으로 처리해 VLA robot memory를 확장함. 핵심 주제와 직접 일치함</td></tr>
<tr><td>9</td><td><a href='https://arxiv.org/abs/2612.02664'>Knowing When to Yield: An Anatomy of Runtime Failure Alarms for Chunked Diffusion Policies</a></td><td>76</td><td>9</td><td>Manipulation</td><td>chunked diffusion policy의 training-free 런타임 failure alarm을 결정 관점에서 감사함. failure detection에 직접 연결되는 분석임</td></tr>
<tr><td>10</td><td><a href='https://arxiv.org/abs/2612.04141'>Look Back, Look Ahead, Act Now: Bridging World Prediction and Robot Action</a></td><td>74</td><td>10</td><td>VLA</td><td>과거 회상과 미래 예측으로 world prediction과 action을 잇는 VLA 구조임. WAM 방향과 맞음</td></tr>
<tr><td>11</td><td><a href='https://arxiv.org/abs/2612.03768'>Action-aware visual steering for world-action models</a></td><td>74</td><td>9</td><td>VLA</td><td>world-action model의 시각 encoder를 action 지시에 맞춰 steering해 VLA/WAM 설계에 직접 연결됨</td></tr>
<tr><td>12</td><td><a href='https://arxiv.org/abs/2612.02941'>Scaling Gain Estimator: Learning to Allocate Test-Time Compute Dynamically for Vision-Language-Action Models</a></td><td>74</td><td>9</td><td>VLA</td><td>VLA test-time scaling의 compute를 단계별로 동적 할당하는 gain estimator임. inference-time 방향과 직접 연결됨</td></tr>
<tr><td>13</td><td><a href='https://arxiv.org/abs/2612.03427'>Safe Recovery from Uncertainty for Learned Robot Policies using Jacobian Descent</a></td><td>72</td><td>9</td><td>Manipulation</td><td>Jacobian descent로 OOD 상태에서 학습된 policy를 안전하게 복구함. failure recovery 방향과 일치함</td></tr>
<tr><td>14</td><td><a href='https://arxiv.org/abs/2612.03729'>ActiveMoMa: Distilling Verified Active Recovery for Efficient Agentic Mobile Manipulation</a></td><td>72</td><td>9</td><td>Manipulation</td><td>검증된 active recovery를 mobile manipulation 에이전트에 distillation함. failure recovery 주제임</td></tr>
<tr><td>15</td><td><a href='https://arxiv.org/abs/2612.04358'>SomaWAM: Learning How the Body Meets the World</a></td><td>72</td><td>9</td><td>World Model</td><td>humanoid loco-manipulation용 World Action Model에 신체 표현을 더한 연구로 주제 적합도 높으나 증분 가능성 있음</td></tr>
<tr><td>16</td><td><a href='https://arxiv.org/abs/2612.04359'>WAMderer: Spatially Grounded World-Action Model for Coherent Traversals</a></td><td>72</td><td>8</td><td>World Model</td><td>공간적으로 grounded된 world-action model로 goal 기반 traversal 상상과 camera trajectory 일관성을 다룸</td></tr>
<tr><td>17</td><td><a href='https://arxiv.org/abs/2612.03235'>Mid-JEPA: Learning Representations and Control through Multiscale Goal Decomposition</a></td><td>72</td><td>8</td><td>RL</td><td>시각 goal-conditioned control에서 multiscale goal 분해와 JEPA 표현을 결합해 embodied 제어에 직접 연결됨</td></tr>
<tr><td>18</td><td><a href='https://arxiv.org/abs/2612.04158'>Plan Where You Land: Closed-Loop Adaptation for Hierarchical World Models</a></td><td>72</td><td>8</td><td>World Model</td><td>hierarchical latent world model의 상위 level을 closed-loop로 적응시켜 도착 상태 기준 planning함. 계층 planning의 분포 이동 문제를 다룸</td></tr>
<tr><td>19</td><td><a href='https://arxiv.org/abs/2612.03426'>MemE-WAM: Memory-Efficient World Action Models with Multiscale Context and Latent Transition Supervision</a></td><td>70</td><td>10</td><td>World Model</td><td>memory-efficient WAM으로 memory-dependent 조작 과제를 다룸. robot memory와 직접 연결됨</td></tr>
<tr><td>20</td><td><a href='https://arxiv.org/abs/2612.03897'>Beyond Static Policies: Deployment-Time Intelligence Across the Execution Timeline of Vision-Language-Action Models</a></td><td>70</td><td>10</td><td>VLA</td><td>VLA deployment-time intelligence를 실행 timeline 따라 정리한 survey임. 주제 적합하나 서베이임</td></tr>
<tr><td>21</td><td><a href='https://arxiv.org/abs/2612.03730'>Reward-Tilted Noise for Generative Robot Policies</a></td><td>70</td><td>9</td><td>Manipulation</td><td>고정된 generative robot policy의 입력 noise 분포를 reward로 기울여 학습함. 성공 행동 샘플 빈도를 높이는 inference-time steering 방향이라 관련성 높음</td></tr>
<tr><td>22</td><td><a href='https://arxiv.org/abs/2612.03777'>Where Should VLA Policies Take Over? Learning Capability Regions for Handoff State Selection</a></td><td>70</td><td>9</td><td>VLA</td><td>VLA가 잘하는 handoff pose를 capability region으로 학습함. VLA와 모션 컨트롤러 결합 관점이 새로움</td></tr>
<tr><td>23</td><td><a href='https://arxiv.org/abs/2612.04360'>AnyH: One Action-Chunking Policy for Any Execution Horizon</a></td><td>70</td><td>9</td><td>VLA</td><td>하나의 action-chunking policy로 임의 execution horizon을 지원해 지연 추론 문제를 다루며 실용적 아이디어임</td></tr>
<tr><td>24</td><td><a href='https://arxiv.org/abs/2612.03548'>From World Dynamics to Task Progress: Task-State World Models for Embodied Decision-Making</a></td><td>70</td><td>8</td><td>World Model</td><td>task progress를 모델링하는 task-state world model로 long-horizon embodied 의사결정과 완료 판단에 직접 연결됨</td></tr>
<tr><td>25</td><td><a href='https://arxiv.org/abs/2612.03795'>MotionCast: Motion Forecasting for Dynamic Memory in Real-Time World Models</a></td><td>70</td><td>7</td><td>World Model</td><td>실시간 world model의 동적 entity 미래 예측 기반 memory를 제안해 world model과 robot memory에 연결됨</td></tr>
<tr><td>26</td><td><a href='https://arxiv.org/abs/2612.04049'>PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos</a></td><td>70</td><td>7</td><td>World Model</td><td>단안 영상에서 simulation-ready deformable 4D world를 복원해 world model과 물리 파라미터 추정을 잇는 새 formulation임</td></tr>
<tr><td>27</td><td><a href='https://arxiv.org/abs/2612.04008'>Cog-WM LHMM: Long-Horizon Mobile Manipulation with Explicit Memory and Predictive Supervision</a></td><td>68</td><td>9</td><td>Manipulation</td><td>explicit memory와 predictive supervision을 갖춘 long-horizon mobile manipulation임. memory와 world model 연결됨</td></tr>
<tr><td>28</td><td><a href='https://arxiv.org/abs/2612.04051'>PACE: Progress Actively-internalized Conditioning Execution for Long-horizon Manipulation</a></td><td>68</td><td>9</td><td>VLA</td><td>VLA에 실행 progress 감각을 내재화해 long-horizon 조작을 개선함. 진행 정체 인지가 failure 감지와 연결됨</td></tr>
<tr><td>29</td><td><a href='https://arxiv.org/abs/2612.04330'>Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation</a></td><td>68</td><td>9</td><td>Manipulation</td><td>scene 재구성을 닫힌 루프로 검증하는 training-free agentic manipulation 프레임워크로 test-time 계획 관점이 흥미로움</td></tr>
<tr><td>30</td><td><a href='https://arxiv.org/abs/2612.03204'>Measuring Agentic Physical Reasoning</a></td><td>68</td><td>8</td><td>Embodied AI</td><td>VLM 기반 로봇 planner/executor의 agentic physical reasoning 평가 benchmark임. 기존 perception, manipulation 평가의 공백을 겨냥함</td></tr>
<tr><td>31</td><td><a href='https://arxiv.org/abs/2612.03306'>Rethinking Active Perception with Passive VLMs</a></td><td>68</td><td>8</td><td>Embodied AI</td><td>passive VLM으로 active perception을 재고하는 연구임. 가려진 증거 획득 문제로 NBV와 연결됨</td></tr>
<tr><td>32</td><td><a href='https://arxiv.org/abs/2612.03496'>EPGS-World: Contactable Physical Gaussian Worlds for Real-Time Simulation of Robot Interaction with Elastoplastic Environments</a></td><td>68</td><td>8</td><td>Manipulation</td><td>탄소성 지형에서 로봇 상호작용을 시뮬레이션하는 접촉 가능한 Gaussian world임. 변형 환경 digital twin 학습에 직접 연결됨</td></tr>
<tr><td>33</td><td><a href='https://arxiv.org/abs/2612.04350'>ActiveBench: Benchmarking Indoor Active Reconstruction in a World That Does Not Wait</a></td><td>68</td><td>8</td><td>Embodied AI</td><td>동적·비정형 조건의 실내 active reconstruction benchmark로 NBV/active perception 평가 가치가 큼</td></tr>
<tr><td>34</td><td><a href='https://arxiv.org/abs/2612.04116'>JudgeJEPA: Outcome-Aware Latent World Modeling via Group-Relative Feedback</a></td><td>68</td><td>7</td><td>World Model</td><td>latent world model에 outcome 인지 group-relative feedback을 넣어 control용 예측 학습을 바꿈</td></tr>
<tr><td>35</td><td><a href='https://arxiv.org/abs/2612.03374'>UA-WAM: Unified Action Representation For World Action Model</a></td><td>66</td><td>10</td><td>World Model</td><td>dexterous hand 간 통합 action 표현의 world action model임. embodiment 이질성 문제를 다룸</td></tr>
<tr><td>36</td><td><a href='https://arxiv.org/abs/2612.02556'>SageVLA-D0: A Dual-System Framework for High-Frequency Interaction-Aware Dexterous Manipulation</a></td><td>66</td><td>9</td><td>VLA</td><td>dual-system VLA로 접촉 변화에 맞춰 고주파 dexterous 행동을 조정함. 주제 적합하나 구조가 기존 dual-system 계열과 유사함</td></tr>
<tr><td>37</td><td><a href='https://arxiv.org/abs/2612.03276'>EmbodiEvo: Continual Experience Evolution for Self-Improving Embodied Agents</a></td><td>66</td><td>9</td><td>Embodied AI</td><td>저장된 경험을 환경 변화에 맞게 계속 진화시키는 self-improving agent임. memory 관점과 연결됨</td></tr>
<tr><td>38</td><td><a href='https://arxiv.org/abs/2612.03665'>Noise-Space Safety Corrector for Vision-Language-Action Models</a></td><td>66</td><td>9</td><td>VLA</td><td>noise space에서 VLA 안전 제약을 보정하는 corrector임. 배포 안전 문제를 다룸</td></tr>
<tr><td>39</td><td><a href='https://arxiv.org/abs/2612.03472'>World-as-Prompt: Rewriting Robot Observations for Robust Policy Execution</a></td><td>66</td><td>9</td><td>VLA</td><td>VLA/WAM 정책의 시각 변화 실패를 관측 재작성으로 막는 retraining 없는 방법으로 실용적임</td></tr>
<tr><td>40</td><td><a href='https://arxiv.org/abs/2612.04066'>From Symbols to Scenes: Navigation Policy Transfer Across Extreme Visual Gaps</a></td><td>66</td><td>8</td><td>Navigation</td><td>단순한 심볼 기반 표현에서 학습한 navigation policy를 극단적 시각 격차 너머 현실로 전이함. 데이터 구성 관점이 흥미로움</td></tr>
<tr><td>41</td><td><a href='https://arxiv.org/abs/2612.03074'>SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain</a></td><td>66</td><td>8</td><td>RL</td><td>RGB-D Real2Sim2Real test-time training으로 휴머노이드 보행 sim2real 격차를 줄임. test-time 적응 관점이 좋음</td></tr>
<tr><td>42</td><td><a href='https://arxiv.org/abs/2612.04156'>SimSure: Towards Behavior Guarantees for Interactive 3D Assets</a></td><td>66</td><td>7</td><td>Embodied AI</td><td>생성 3D asset이 시뮬레이션 상호작용에서 실패하지 않도록 behavior 보장을 다루어 sim 환경 구축에 직접 쓸모 있음</td></tr>
<tr><td>43</td><td><a href='https://arxiv.org/abs/2612.02746'>CHORD: Rollout-Free Off-Policy Replay of the Denoising Chain for Sample-Efficient Diffusion-Policy Reinforcement Learning</a></td><td>66</td><td>7</td><td>RL</td><td>diffusion policy RL에서 denoising chain을 rollout 없이 off-policy replay해 sample efficiency를 높임</td></tr>
<tr><td>44</td><td><a href='https://arxiv.org/abs/2612.02737'>MEANDER: Diagnosing and Bridging the Motion-Geometry Gap in Vision-Language Models</a></td><td>66</td><td>6</td><td>Embodied AI</td><td>VLM이 3D 운동 궤적을 시점 간에 추론하는지 진단하는 benchmark와 개선 방법임. spatial reasoning 연결 있음함</td></tr>
<tr><td>45</td><td><a href='https://arxiv.org/abs/2612.02847'>Replay and Reinforce: Reusing One Demonstration to Learn Cross-Object Contact-Rich Manipulation</a></td><td>64</td><td>9</td><td>Manipulation</td><td>시연 하나를 replay하고 RL로 다듬어 cross-object contact-rich 조작을 학습함. 데이터 효율 방향이 좋음</td></tr>
<tr><td>46</td><td><a href='https://arxiv.org/abs/2612.03264'>Situated Learning: Grounding Actions in Task Context</a></td><td>64</td><td>9</td><td>Manipulation</td><td>시연에서 목표 접촉 관계 구조를 복원해 행동을 task 맥락에 grounding함. skill 구조화 방향이 흥미로움</td></tr>
<tr><td>47</td><td><a href='https://arxiv.org/abs/2612.03325'>Beyond Text Coordinates: A Dorsal Pathway for Vision-Language-Action Models</a></td><td>64</td><td>9</td><td>VLA</td><td>텍스트 좌표 대신 dorsal pathway로 VLA 공간 grounding을 수행함. 표현 방식 재고라 의미 있음</td></tr>
<tr><td>48</td><td><a href='https://arxiv.org/abs/2612.03961'>Denoising-Time Heterogeneity in VLA Action Generation: A Controlled Study via Step-Wise Expert Aggregation</a></td><td>64</td><td>9</td><td>VLA</td><td>denoising-time에 따른 VLA denoiser 이질성을 통제 실험으로 보임. 분석 가치 있음</td></tr>
<tr><td>49</td><td><a href='https://arxiv.org/abs/2612.04174'>Fast and Adaptive Visual Memory for Video and World Models</a></td><td>64</td><td>6</td><td>World Model</td><td>motion-compensated codec으로 world model의 긴 문맥 visual memory를 빠르게 압축해 robot memory에 연결됨</td></tr>
<tr><td>50</td><td><a href='https://arxiv.org/abs/2612.04361'>EgoCo: From Egocentric Perception to Object-Centric Collaborative Carrying</a></td><td>63</td><td>8</td><td>Embodied AI</td><td>egocentric 인식 기반 두 humanoid의 object-centric 협업 운반으로 흥미로우나 특정 과제 중심임</td></tr>
<tr><td>51</td><td><a href='https://arxiv.org/abs/2612.04228'>Synchro: Learning a Unified Video World Model with View-Time Autoregression</a></td><td>63</td><td>6</td><td>World Model</td><td>view-time autoregression으로 단일/다중/영상 기반 world exploration을 통합한 video world model임</td></tr>
<tr><td>52</td><td><a href='https://arxiv.org/abs/2612.02846'>Judging the Robot Arena: Cheap Video-Language Models versus Human A/B Votes</a></td><td>62</td><td>8</td><td>Manipulation</td><td>video-language model이 로봇 arena 사람 A/B 투표를 대체할 수 있는지 검증함. 평가 비용 절감에 실용적임</td></tr>
<tr><td>53</td><td><a href='https://arxiv.org/abs/2612.02720'>Learning from Failures via Privileged Self-Distillation in VLAs for Autonomous Driving</a></td><td>62</td><td>7</td><td>VLA</td><td>자율주행 VLA의 실패 사례를 privileged self-distillation으로 학습하는 아이디어로 failure learning과 맞닿음</td></tr>
<tr><td>54</td><td><a href='https://arxiv.org/abs/2612.04225'>DoomShift: How Much Adaptation Do World Models Need Under Domain Shift?</a></td><td>62</td><td>6</td><td>World Model</td><td>domain shift에서 world model 적응량을 체계적으로 측정한 실증 분석으로 유용하나 게임 환경임</td></tr>
<tr><td>55</td><td><a href='https://arxiv.org/abs/2612.03196'>LoopT$^3$: Looped Test-Time Training as a Neural Optimizer for Feed-forward 3DGS Reconstruction</a></td><td>62</td><td>5</td><td>3D Vision</td><td>feed-forward 3DGS에 looped test-time training을 optimizer로 적용함. test-time optimization 관점에서 참신함</td></tr>
<tr><td>56</td><td><a href='https://arxiv.org/abs/2612.03855'>DuAG: Dual-Path Hopfield Attention Guidance for Flow-Based Vision-Language-Action Policies</a></td><td>60</td><td>9</td><td>VLA</td><td>flow-based VLA에 Hopfield attention 기반 dual-path guidance를 넣어 sampling 민감성 완화함. VLA 직접 관련이나 module 추가 성격 강함</td></tr>
<tr><td>57</td><td><a href='https://arxiv.org/abs/2612.02910'>EXOperation: Teaching a Dexterous Robot Hand from Within</a></td><td>60</td><td>9</td><td>Manipulation</td><td>외골격 방식으로 dexterous hand 시연을 수집해 embodiment gap을 줄임. 데이터 수집 시스템 기여임</td></tr>
<tr><td>58</td><td><a href='https://arxiv.org/abs/2612.03290'>MetricBridge: Metric State Readout from a Frozen Embodied Model for Multi-Embodiment Manipulation</a></td><td>60</td><td>9</td><td>Manipulation</td><td>frozen embodied 모델 latent에서 metric state를 readout함. 해석 가능한 상태 접근 방식이나 probe 성격임</td></tr>
<tr><td>59</td><td><a href='https://arxiv.org/abs/2612.02557'>Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning</a></td><td>60</td><td>8</td><td>Manipulation</td><td>RL로 LLM에 end-effector 직접 제어 능력을 부여한 robot-use agent임. 4B와 27B 공개이나 폐루프 일반성 검증 필요</td></tr>
<tr><td>60</td><td><a href='https://arxiv.org/abs/2612.03218'>Learning Cross-Semantic Force Residuals for Whole-Body Humanoid Manipulation</a></td><td>60</td><td>8</td><td>Manipulation</td><td>cross-semantic force residual로 휴머노이드 whole-body 조작에 force feedback을 사용함. 촉각 관련성은 있으나 개선폭 확인 필요</td></tr>
<tr><td>61</td><td><a href='https://arxiv.org/abs/2612.03827'>Action from a Reference Image</a></td><td>60</td><td>8</td><td>Embodied AI</td><td>참조 이미지로 작업 지정하는 action 생성임. language 한계를 보완하는 설정이 흥미로움</td></tr>
<tr><td>62</td><td><a href='https://arxiv.org/abs/2612.04318'>A Pilot of Robots&#x27; Last Exam</a></td><td>60</td><td>8</td><td>Embodied AI</td><td>로봇 작업 워크플로 이해·수행·완료 판단을 보는 시뮬레이션 benchmark로 유용하나 benchmark 성격임</td></tr>
<tr><td>63</td><td><a href='https://arxiv.org/abs/2612.03578'>Complete3D: Unified 3D Scene Reconstruction and Completion</a></td><td>60</td><td>7</td><td>3D Vision</td><td>로봇 시뮬레이션용 장면 재구성과 completion 통합임. 가려진 영역 보완이 유용함</td></tr>
<tr><td>64</td><td><a href='https://arxiv.org/abs/2612.03099'>Wander-VAG: Unified Video-Action-Geometry World Modeling for Causal Panoramic Exploration</a></td><td>60</td><td>6</td><td>World Model</td><td>video-action-geometry 통합 world model로 파노라마 탐색을 함. 인과 구조가 흥미로움함</td></tr>
<tr><td>65</td><td><a href='https://arxiv.org/abs/2612.04135'>Behavioral Hijacking of World Models</a></td><td>60</td><td>6</td><td>World Model</td><td>video world model이 지시·action에서 벗어나도록 조작되는 취약성을 다루어 안전성 관점에서 유의미함</td></tr>
<tr><td>66</td><td><a href='https://arxiv.org/abs/2612.02901'>Q-Map Fusion: Recovering Shared World Models from Frozen Value Functions</a></td><td>60</td><td>6</td><td>RL</td><td>고정된 value function에서 공유 world model을 복원하는 새로운 문제 설정으로 RL/world model 관점에서 흥미로움</td></tr>
<tr><td>67</td><td><a href='https://arxiv.org/abs/2612.03732'>AdaVGGT: Self-Supervised Test-Time Adaptation of VGGT</a></td><td>60</td><td>5</td><td>3D Vision</td><td>VGGT를 self-supervised test-time adaptation으로 장기 영상에 적응시켜 test-time 최적화 관점에서 흥미로움</td></tr>
<tr><td>68</td><td><a href='https://arxiv.org/abs/2612.03165'>DexUnison: A Benchmark and Automated Data Engine for Dexterous Manipulation</a></td><td>58</td><td>9</td><td>Manipulation</td><td>dexterous manipulation 벤치마크와 자동 데이터 엔진임. 데이터 자원 기여이며 방법 novelty는 보통임</td></tr>
<tr><td>69</td><td><a href='https://arxiv.org/abs/2612.02981'>ANCHOR: An Executive Runtime Harness for Zero-Shot Vision-Language Navigation and Mobile Manipulation</a></td><td>58</td><td>8</td><td>Navigation</td><td>실행 runtime harness로 VLN과 mobile manipulation을 zero-shot 수행함. 구조 분리는 타당하나 기존 방식과 차별 제한적임</td></tr>
<tr><td>70</td><td><a href='https://arxiv.org/abs/2612.04362'>EmbodiVerse: Benchmarking General Physical Intelligence for Open-World Embodiments</a></td><td>58</td><td>8</td><td>Embodied AI</td><td>다양한 embodiment에 대한 physical intelligence benchmark로 범위는 넓으나 benchmark 기여임</td></tr>
<tr><td>71</td><td><a href='https://arxiv.org/abs/2612.03699'>Beyond Correspondence: Cross-View Robot State Geometric Similarity from VGGT-$Ω$</a></td><td>58</td><td>7</td><td>Manipulation</td><td>VGGT 기반 viewpoint 불변 로봇 상태 geometric similarity를 제안해 manipulation 상태 비교에 쓸 수 있음</td></tr>
<tr><td>72</td><td><a href='https://arxiv.org/abs/2612.03092'>When Vision Falters: Vision-Language-Action Control for Indoor UAVs</a></td><td>58</td><td>6</td><td>VLA</td><td>실내 UAV용 VLA를 시각 열화 조건에서 다룸. 도메인이 드론이라 manipulation과는 거리가 있음함</td></tr>
<tr><td>73</td><td><a href='https://arxiv.org/abs/2612.03175'>Vistral: Streaming Egocentric Video Generation Grounded in Exocentric 3D</a></td><td>58</td><td>6</td><td>Video</td><td>외부시점 3D에 grounding한 egocentric 영상 생성임. embodied 시점 world model로 연결됨</td></tr>
<tr><td>74</td><td><a href='https://arxiv.org/abs/2612.04338'>SpatialDarwin: Harness Evolution for Spatial Reasoning</a></td><td>58</td><td>6</td><td>Embodied AI</td><td>VLM 공간 추론 harness를 진화적으로 탐색해 embodied spatial reasoning 개선 방법을 제시함</td></tr>
<tr><td>75</td><td><a href='https://arxiv.org/abs/2612.03677'>C-PHAST: Compositional Port-Hamiltonian World Models for Structured Dynamics Transfer</a></td><td>58</td><td>6</td><td>World Model</td><td>port-Hamiltonian 구조로 구조 변경 후 동역학을 compositional하게 전이하는 world model임. 로봇 다리 모델 재사용 시사하나 실로봇 검증 불명</td></tr>
<tr><td>76</td><td><a href='https://arxiv.org/abs/2612.02857'>SnapRecall: Real-Time Video Understanding with Cumulative Memory Routing</a></td><td>58</td><td>5</td><td>Video</td><td>streaming video에서 고정 memory budget 하에 누적 memory routing을 제안함. robot memory와 개념적으로 연결됨</td></tr>
<tr><td>77</td><td><a href='https://arxiv.org/abs/2612.03061'>GRACE: Generalizable Reconstruction Across Cameras and Environments</a></td><td>58</td><td>5</td><td>3D Vision</td><td>광각 카메라에도 일반화하는 feed-forward 재구성임. 로봇 인식에 쓸 만함</td></tr>
<tr><td>78</td><td><a href='https://arxiv.org/abs/2612.02876'>Prediction Can Benefit Understanding: Visual Prediction as Complementary Supervision for Video LLMs</a></td><td>58</td><td>4</td><td>Video</td><td>visual prediction을 Video LLM 보조 supervision으로 써서 이해를 개선함. 아이디어가 world model 학습과 연결됨</td></tr>
<tr><td>79</td><td><a href='https://arxiv.org/abs/2612.03353'>Looking Is Not Grounding: Better-Localized Attention Does Not Ensure Grounded VLM Behavior</a></td><td>58</td><td>4</td><td>Multimodal</td><td>attention 국소화가 grounded 행동을 보장하지 않음을 보임. 분석 기여가 있음함</td></tr>
<tr><td>80</td><td><a href='https://arxiv.org/abs/2612.03900'>DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models</a></td><td>58</td><td>3</td><td>Generative</td><td>few-step diffusion 모델 대상 scalable online RL임. 로봇 policy에 적용 가능한 방법론이나 이미지 생성 중심</td></tr>
<tr><td>81</td><td><a href='https://arxiv.org/abs/2612.03209'>AUC-CoT: Action-Uncertainty-Conditioned Chain-of-Thought Reasoning for Vision-Language-Action Models</a></td><td>57</td><td>9</td><td>VLA</td><td>action 불확실성에 조건화한 CoT를 VLA에 도입함. 아이디어는 좋으나 module 추가 성격임</td></tr>
<tr><td>82</td><td><a href='https://arxiv.org/abs/2612.03734'>Splagent: 3DGS-Guided Agentic Discovery and Reconstruction of Compositional Indoor Scenes</a></td><td>57</td><td>6</td><td>3D Vision</td><td>3DGS 유도 agentic 방식으로 실내 장면의 객체를 발견·재구성해 object-centric 표현에 유용함</td></tr>
<tr><td>83</td><td><a href='https://arxiv.org/abs/2612.04349'>Seeing Motion from the Right Perspective: Improving MLLMs with Question-Aligned Relative Trajectories for 4D Understanding</a></td><td>57</td><td>5</td><td>Multimodal</td><td>질문 정렬 상대 trajectory로 MLLM의 4D 이해를 개선하는 기법임</td></tr>
<tr><td>84</td><td><a href='https://arxiv.org/abs/2612.03794'>Beyond Hitting: Learning Diverse Humanoid Badminton Skills with Targeted Return Control</a></td><td>56</td><td>8</td><td>RL</td><td>휴머노이드 배드민턴의 target 반환 제어 학습임. 인상적이나 과제 특화임</td></tr>
<tr><td>85</td><td><a href='https://arxiv.org/abs/2612.04053'>Mind the Manifold: Representation Choices in Learning Stable Full-Pose Dynamical Systems</a></td><td>56</td><td>8</td><td>Manipulation</td><td>full-pose dynamical system policy의 표현 선택을 비교함. 안정성 이론과 표현 분석임</td></tr>
<tr><td>86</td><td><a href='https://arxiv.org/abs/2612.03087'>Safety-Conditioned Motion Tracking for Humanoid Robots</a></td><td>56</td><td>7</td><td>RL</td><td>환경 인지 safety-conditioned 휴머노이드 motion tracking임. 실용적이나 새로움은 보통임</td></tr>
<tr><td>87</td><td><a href='https://arxiv.org/abs/2612.03828'>EcoLGS: Economical Language Gaussian Splatting for 3D Semantic Understanding</a></td><td>56</td><td>5</td><td>3D Vision</td><td>language Gaussian Splatting의 저장 비용을 줄여 semantic mapping에 유용하나 효율화 성격임</td></tr>
<tr><td>88</td><td><a href='https://arxiv.org/abs/2612.02474'>LeBox: A Self-Resetting, Self-Scoring Task Board for Low-Cost Real-World Evaluation of Robot Manipulation Policies</a></td><td>55</td><td>8</td><td>Manipulation</td><td>자동 reset과 채점을 갖춘 저가 task board로 실로봇 policy 평가를 저렴하게 함. 평가 인프라로 유용하나 방법론 novelty는 낮음</td></tr>
<tr><td>89</td><td><a href='https://arxiv.org/abs/2612.03293'>RCVA: Reality-Consistent Visual Augmentation for Trajectory-Compatible Task Transfer and Instruction Grounding in VLA Models</a></td><td>55</td><td>8</td><td>VLA</td><td>visual augmentation으로 VLA 과제 전이용 시연을 생성함. 데이터 증강 성격임</td></tr>
<tr><td>90</td><td><a href='https://arxiv.org/abs/2612.03878'>SURE: Dual-Source Uncertainty-Aware Historical Memory for Aerial Vision-Language Navigation</a></td><td>55</td><td>7</td><td>Navigation</td><td>aerial VLN에서 불확실성 인지 historical memory를 도입해 navigation memory 설계에 연결됨</td></tr>
<tr><td>91</td><td><a href='https://arxiv.org/abs/2612.04024'>Robot Only Looks Once: Advancing ERP-Native Open-Vocabulary Panoramic Referring Segmentation for Embodied Target Acquisition and Inspection</a></td><td>55</td><td>7</td><td>Embodied AI</td><td>ERP 파노라마 referring segmentation으로 embodied target 탐색에 쓰이나 task 특화임</td></tr>
<tr><td>92</td><td><a href='https://arxiv.org/abs/2612.04142'>VIStream: Visual-Inertial Fusion with Streaming 3D Model for Robust Tracking and Dense Reconstruction</a></td><td>55</td><td>7</td><td>3D Vision</td><td>visual-inertial과 streaming 3D 모델 융합으로 metric 추적과 재구성함. 로봇 SLAM에 유용하나 incremental임</td></tr>
<tr><td>93</td><td><a href='https://arxiv.org/abs/2612.04208'>Compressing a Learned Quadruped Simulator: Accuracy over Long Rollouts and Cost on a CPU</a></td><td>55</td><td>7</td><td>World Model</td><td>학습된 quadruped 시뮬레이터를 long rollout 기준으로 압축해 평가하는 실용 연구이나 방법 novelty는 제한적임</td></tr>
<tr><td>94</td><td><a href='https://arxiv.org/abs/2612.03080'>SafeRoute-MoE: Safety-Criticality-Aware Deterministic Routing for Real-Time Driving Vision-Language-Action Models</a></td><td>55</td><td>6</td><td>VLA</td><td>주행 VLA의 MoE routing에 safety criticality를 반영함. 결정적 routing이 핵심이나 주행 도메인함</td></tr>
<tr><td>95</td><td><a href='https://arxiv.org/abs/2612.03339'>QGround: Condition-Wise Evidence Aggregation for 3D Grounding with 2D VLMs</a></td><td>55</td><td>6</td><td>3D Vision</td><td>2D VLM 증거를 조건별로 모아 3D grounding을 함. 의사결정 formulation이 새롭고 embodied grounding에 유용함</td></tr>
<tr><td>96</td><td><a href='https://arxiv.org/abs/2612.02599'>ARC3D: Agentic Reconstruction of Complete and Decomposable 3D Environments</a></td><td>55</td><td>5</td><td>3D Vision</td><td>LLM agent가 주행 장면을 분해 가능한 3D 환경으로 재구성하는 시도임. 실험 강도 불명함</td></tr>
<tr><td>97</td><td><a href='https://arxiv.org/abs/2612.03825'>Where to spend scene tokens in 3D large multimodal models</a></td><td>55</td><td>5</td><td>3D Vision</td><td>3D LMM scene token을 지시에 따라 배분해 embodied spatial reasoning에 연결됨</td></tr>
<tr><td>98</td><td><a href='https://arxiv.org/abs/2612.03894'>NEON: Procedural Error Detection as Requirement Verification against Normal Executions</a></td><td>55</td><td>5</td><td>Video</td><td>정상 수행 영상 대비 requirement 검증으로 procedural error detection을 다루어 failure detection과 닿음</td></tr>
<tr><td>99</td><td><a href='https://arxiv.org/abs/2612.03945'>CALICO: Why Planning Agents Become Overconfident When Composing Heterogeneous World Models</a></td><td>55</td><td>5</td><td>World Model</td><td>이종 world model 조합에서 planning 과신이 생기는 원인을 분석해 world model 계획 신뢰성 문제와 맞닿음</td></tr>
<tr><td>100</td><td><a href='https://arxiv.org/abs/2612.02863'>Remembering What Matters: Balanced Memory for Ultra-Long Streaming Videos</a></td><td>55</td><td>4</td><td>Video</td><td>초장기 streaming video의 균형 잡힌 memory 압축임. memory 관점에서 참고 가능함</td></tr>
<tr><td>101</td><td><a href='https://arxiv.org/abs/2612.03356'>GeoDYN: 4D Geometry-Grounded Video Diffusion for Dynamic View Synthesis</a></td><td>55</td><td>4</td><td>3D Vision</td><td>4D geometry 기반 video diffusion으로 동적 view synthesis를 함</td></tr>
<tr><td>102</td><td><a href='https://arxiv.org/abs/2612.03965'>Picture over Parallax: A Cue-Conflict Study of Feed-Forward 3D Reconstruction Models</a></td><td>55</td><td>4</td><td>3D Vision</td><td>VGGT 등 feed-forward 3D 모델이 parallax 대신 외형에 의존하는지 cue-conflict로 진단한 분석 연구임</td></tr>
<tr><td>103</td><td><a href='https://arxiv.org/abs/2612.04347'>TTT-Drive: Test-Time Scene Memory for Feed-Forward Dynamic Urban Reconstruction</a></td><td>55</td><td>4</td><td>3D Vision</td><td>test-time scene memory를 쓰는 동적 도시 재구성으로 test-time 기법이나 주행 도메인임</td></tr>
<tr><td>104</td><td><a href='https://arxiv.org/abs/2612.03471'>Simulate, Render, Measure: A Video Generation Agent That Measures Its Own Physics</a></td><td>55</td><td>4</td><td>Video</td><td>시뮬레이션 후 영상 생성과 물리 측정으로 검증하는 에이전트로 물리 일관성 관점이 흥미로움</td></tr>
<tr><td>105</td><td><a href='https://arxiv.org/abs/2612.03034'>Seen, Forgotten, Regained: Label-Free Temporal Structure Recovery in MLLMs</a></td><td>55</td><td>3</td><td>Multimodal</td><td>MLLM 시간 구조 정보가 표현에 남아있음을 보이고 label-free로 복구함. 분석 기여가 있음함</td></tr>
<tr><td>106</td><td><a href='https://arxiv.org/abs/2612.03224'>Seen but Overruled: Why Multimodal LLM Judges Miss Visual Errors and What Repairs Them</a></td><td>55</td><td>3</td><td>Multimodal</td><td>MLLM judge가 시각 오류를 보고도 무시함을 분석하고 보정함. reward 모델 신뢰성과 연결됨</td></tr>
<tr><td>107</td><td><a href='https://arxiv.org/abs/2612.02712'>Language as a First-Class Citizen in Multimodal Representation Learning</a></td><td>55</td><td>3</td><td>Multimodal</td><td>언어 모델과 분리된 perception 표현 학습 문제를 다루어 representation 관점 novelty가 있으나 로봇 연결은 간접적임</td></tr>
<tr><td>108</td><td><a href='https://arxiv.org/abs/2612.03432'>Prediction-Conditioned Reach-Avoid Control Barrier Value Functions</a></td><td>54</td><td>7</td><td>Navigation</td><td>예측 조건 reach-avoid CBF value function임. 안전 이론적 기여이나 navigation 한정</td></tr>
<tr><td>109</td><td><a href='https://arxiv.org/abs/2612.03667'>WARM-T: A Whole Arm Teleoperation Framework for Dexterous Manipulation and Robot Learning</a></td><td>52</td><td>8</td><td>Manipulation</td><td>whole-arm teleoperation 프레임워크임. 데이터 수집 도구 성격임</td></tr>
<tr><td>110</td><td><a href='https://arxiv.org/abs/2612.02921'>PIVOT: Part-Wise Identification of Volume-Aware Density for Articulated Objects</a></td><td>52</td><td>7</td><td>3D Vision</td><td>articulated 객체 부분별 부피 밀도 식별로 sim2real 개선함. 범위가 좁음</td></tr>
<tr><td>111</td><td><a href='https://arxiv.org/abs/2612.03077'>On-Policy Distillation for Compact VLM Planners in Physical Harnesses</a></td><td>52</td><td>7</td><td>Embodied AI</td><td>compact VLM planner를 on-policy distillation함. 지연 감소 목적의 엔지니어링 성격임</td></tr>
<tr><td>112</td><td><a href='https://arxiv.org/abs/2612.03153'>BOLT: Behavior Mode Learning Without Retraining Controllers for Heterogeneous Robots in Highly Unstructured Environments</a></td><td>52</td><td>7</td><td>RL</td><td>controller 재학습 없이 이종 로봇 behavior mode를 학습함. 아이디어는 좋으나 검증 범위 불명</td></tr>
<tr><td>113</td><td><a href='https://arxiv.org/abs/2612.03452'>Robot Control Does Not Make Agents More Robust to Visual Attacks</a></td><td>52</td><td>7</td><td>VLA</td><td>VLM 로봇 제어가 시각 공격에 더 강하지 않음을 보임. 안전 평가 분석임</td></tr>
<tr><td>114</td><td><a href='https://arxiv.org/abs/2612.04110'>SpatioSight: From Motion Intent to Spatially Informed Flight Actions for Aerial Vision-Language Navigation</a></td><td>52</td><td>7</td><td>Navigation</td><td>motion intent로 UAV 비행 행동을 공간 정보 기반 예측함. benchmark 개선 성격임</td></tr>
<tr><td>115</td><td><a href='https://arxiv.org/abs/2612.04232'>Object persistence under correlated RGB-D misses: a matched-count study of evidence accumulation</a></td><td>52</td><td>7</td><td>Embodied AI</td><td>상관된 RGB-D miss 아래 객체 지속성 증거 누적을 다뤄 robot memory와 semantic mapping에 직접 관련되나 규모가 작은 연구임</td></tr>
<tr><td>116</td><td><a href='https://arxiv.org/abs/2612.03881'>WildFlow: Monocular Dynamic SLAM via Online Flow Residual Learning</a></td><td>52</td><td>6</td><td>3D Vision</td><td>동적 환경 monocular SLAM에서 flow residual로 uncertainty를 학습함</td></tr>
<tr><td>117</td><td><a href='https://arxiv.org/abs/2612.03242'>T2S-MPC: Real-Time Online Adaptive Model Predictive Control for Continuously Changing Dynamics</a></td><td>52</td><td>6</td><td>Control</td><td>시변 동역학용 온라인 적응 MPC임. 제어 중심이고 학습 연관 보통임</td></tr>
<tr><td>118</td><td><a href='https://arxiv.org/abs/2612.03640'>WatchWeave: Concurrent Proactive Perception and Transactional Action over Streaming Video</a></td><td>52</td><td>5</td><td>Video</td><td>streaming 중 선제 인식과 transactional action을 다루는 agent임. 지시 변경 대응이 흥미로움함</td></tr>
<tr><td>119</td><td><a href='https://arxiv.org/abs/2612.03985'>CCPL: Continuous Causal Predictive Learning for Spatially Queryable Visual Representations</a></td><td>52</td><td>5</td><td>Representation</td><td>순차 국소 관측에서 공간 질의 가능한 표현을 자기지도로 학습해 active perception과 닿음</td></tr>
<tr><td>120</td><td><a href='https://arxiv.org/abs/2612.04354'>Rover: Interaction-Preserving Video Reshooting</a></td><td>52</td><td>5</td><td>Video</td><td>상호작용을 보존하는 video reshooting으로 manipulation 데이터 증강에 쓸 여지가 있음</td></tr>
<tr><td>121</td><td><a href='https://arxiv.org/abs/2612.03803'>STEM: Active Abductive Reasoning for Long-Horizon Sparse State Evolution via Spatio-Temporal Episodic Memory</a></td><td>52</td><td>5</td><td>Embodied AI</td><td>sparse 관측에서 episodic memory 기반 능동 abductive 추론으로 memory·active perception과 연결되나 환경은 비로봇임</td></tr>
<tr><td>122</td><td><a href='https://arxiv.org/abs/2612.03226'>SPARK: Path-Aware Experiential Self-Evolution for VLMs Spatiotemporal Reasoning</a></td><td>52</td><td>4</td><td>Multimodal</td><td>경험 기반 self-evolution으로 VLM 시공간 추론을 개선함. RL 대안으로 참고함</td></tr>
<tr><td>123</td><td><a href='https://arxiv.org/abs/2612.03691'>EventWorld: Forecasting Future Geometry from Events Alone</a></td><td>52</td><td>4</td><td>World Model</td><td>event camera 기반 미래 geometry 예측으로 빠른 움직임에 강하나 로봇 직접 적용은 약함</td></tr>
<tr><td>124</td><td><a href='https://arxiv.org/abs/2612.03884'>Learning over Imagined Observations for N-Agent Ad Hoc Teamwork</a></td><td>52</td><td>4</td><td>RL</td><td>상상된 관측으로 ad hoc teamwork를 학습해 model-based 샘플 효율을 높이는 multi-agent RL임</td></tr>
<tr><td>125</td><td><a href='https://arxiv.org/abs/2612.02762'>SparseGUI: Accelerating Long-Horizon GUI Agents with Learned Sparse Attention</a></td><td>52</td><td>3</td><td>Multimodal</td><td>GUI agent의 긴 screenshot 이력을 sparse attention으로 처리함. 장기 memory 효율 관점에서 참고 가능함</td></tr>
<tr><td>126</td><td><a href='https://arxiv.org/abs/2612.03626'>KPG: Kalman Policy Gradient</a></td><td>52</td><td>3</td><td>RL</td><td>Kalman filtering으로 policy gradient를 상태추정 문제로 재정식화함. 새로운 관점이나 실험 범위 확인 필요</td></tr>
<tr><td>127</td><td><a href='https://arxiv.org/abs/2612.02930'>What Does the Success Rate Hide? Auditing Open-Weight Code-as-Policy Benchmarks for Deployment</a></td><td>50</td><td>7</td><td>Embodied AI</td><td>code-as-policy 벤치마크 성공률이 가리는 배포 요소를 감사함. 분석 중심임</td></tr>
<tr><td>128</td><td><a href='https://arxiv.org/abs/2612.02952'>ReSOAR: Towards Responsive and Self-organizing Agentic Robot Systems</a></td><td>50</td><td>7</td><td>Embodied AI</td><td>agentic robot 시스템의 반응성과 self-organizing 구조임. 시스템 엔지니어링 성격 강함</td></tr>
<tr><td>129</td><td><a href='https://arxiv.org/abs/2612.03186'>Language-Guided Vision-Token Selection for Communication-Efficient Split Inference of Vision-Language-Action Models</a></td><td>50</td><td>7</td><td>VLA</td><td>language-guided vision token 선택으로 VLA split inference 통신량을 줄임. 효율 추론이나 incremental임</td></tr>
<tr><td>130</td><td><a href='https://arxiv.org/abs/2612.03337'>AeroChrono: A Geometry-Guided Temporal Vision-Language-Action Model for Fine-Grained UAV Flight</a></td><td>50</td><td>7</td><td>VLA</td><td>UAV 정밀 비행용 geometry 가이드 temporal VLA임. benchmark 개선 성격임</td></tr>
<tr><td>131</td><td><a href='https://arxiv.org/abs/2612.03411'>USDCraft v2: Self-Improving Physics-Typed Programmatic Modeling of Everyday Objects for Simulation</a></td><td>50</td><td>7</td><td>Simulation</td><td>physics-typed 프로그램으로 sim-ready 객체를 자가 개선하며 생성함. 시뮬레이션 자산 생성 가치는 있음</td></tr>
<tr><td>132</td><td><a href='https://arxiv.org/abs/2612.03100'>WAVE-Nav: Weather-Aware Visual Forecasting for UAV Object Navigation</a></td><td>50</td><td>6</td><td>Navigation</td><td>악천후를 예측해 UAV object navigation을 개선함. 응용 성격함</td></tr>
<tr><td>133</td><td><a href='https://arxiv.org/abs/2612.03233'>Articulating Static Splats: Skill-Evolving Agents for Parameterized 3DGS via Replay-based Policy Improvement</a></td><td>50</td><td>6</td><td>Embodied AI</td><td>LLM agent가 replay로 skill을 개선해 정적 3DGS를 articulate함. articulation 이해와 skill evolving 연결함</td></tr>
<tr><td>134</td><td><a href='https://arxiv.org/abs/2612.04261'>OrthoSLAM: Aerial Localization and Mapping without a Surface Model</a></td><td>50</td><td>6</td><td>Navigation</td><td>표면 모델 없는 UAV 6-DoF 위치추정·매핑으로 navigation에 쓰이나 항공 특화임</td></tr>
<tr><td>135</td><td><a href='https://arxiv.org/abs/2612.02942'>UnboundRun: Real-Time Endless Parkour Worlds with 3D Visibility-Guided Memory</a></td><td>50</td><td>5</td><td>World Model</td><td>실시간 생성 세계에서 3D visibility 기반 memory로 appearance persistence를 유지함. world model memory 관점에서 흥미로움함</td></tr>
<tr><td>136</td><td><a href='https://arxiv.org/abs/2612.03213'>Alignment-Gated Cross-View Learning for Reference-Guided Skill Assessment</a></td><td>50</td><td>5</td><td>Embodied AI</td><td>ego-exo 정렬 기반 reference-guided skill assessment임. 로봇 피드백과 연결되나 벤치마크 성격함</td></tr>
<tr><td>137</td><td><a href='https://arxiv.org/abs/2612.03309'>Geometry Between Frames: Arbitrary-Time 3D Geometry via Token-Space Interpolation</a></td><td>50</td><td>5</td><td>3D Vision</td><td>token space 보간으로 임의 시각의 3D geometry를 추정함. 동적 장면 이해에 유용함</td></tr>
<tr><td>138</td><td><a href='https://arxiv.org/abs/2612.02742'>Towards Self-Supervised, Generalizable and Decomposable 4D Driving Scene Reconstruction</a></td><td>50</td><td>4</td><td>3D Vision</td><td>self-supervised 분해 가능 4D 주행 장면 재구성임. feed-forward 일반화가 장점이나 주행 도메인함</td></tr>
<tr><td>139</td><td><a href='https://arxiv.org/abs/2612.03164'>TrustGS: Trustworthy 3D Gaussian Splatting via Uncertainty-Modulated Rendering</a></td><td>50</td><td>4</td><td>3D Vision</td><td>3DGS 렌더링의 mixture variance로 불확실성을 얻음. failure 신뢰도 추정과 연결 가능함</td></tr>
<tr><td>140</td><td><a href='https://arxiv.org/abs/2612.03240'>Policy Forcing: Learning KV Cache Masking Policy for AR Video Generation</a></td><td>50</td><td>4</td><td>Video</td><td>AR 비디오 diffusion의 KV cache masking policy를 학습함. 장기 world model drift 관점에서 참고함</td></tr>
<tr><td>141</td><td><a href='https://arxiv.org/abs/2612.03913'>DEAL: Dense Multi-Modal Alignment of Frozen Unimodal Encoders</a></td><td>50</td><td>4</td><td>Multimodal</td><td>frozen 이미지/포인트 encoder를 dense하게 정렬하는 representation 연구임</td></tr>
<tr><td>142</td><td><a href='https://arxiv.org/abs/2612.03683'>Looked Up, Not Reconstructed: Vision-Language Models Retrieve Each Box Coordinate at Its Own Decoding Steps</a></td><td>50</td><td>3</td><td>Multimodal</td><td>VLM이 box 좌표를 각 decoding step에서 조회함을 해석함. 메커니즘 분석 기여함</td></tr>
<tr><td>143</td><td><a href='https://arxiv.org/abs/2612.03722'>Test-Time Self-Supervised Learning for Motion Diffusion from Occluded Videos</a></td><td>50</td><td>2</td><td>3D Vision</td><td>occlusion 영상에서 motion diffusion을 test-time self-supervised로 보정하나 인체 모션 중심임</td></tr>
<tr><td>144</td><td><a href='https://arxiv.org/abs/2612.03782'>DiRev: Learning Diagnosis for Iterative Prompt Refinement in Video Generation</a></td><td>50</td><td>2</td><td>Video</td><td>영상 생성의 진단 학습 기반 prompt 반복 개선으로 failure diagnosis 아이디어와 약하게 닿음</td></tr>
<tr><td>145</td><td><a href='https://arxiv.org/abs/2612.03760'>Reward Fine-tuning of One-step Generators via Backward Drifting</a></td><td>50</td><td>2</td><td>Generative</td><td>one-step generator의 backward drifting reward fine-tuning임. 방법은 새로우나 robotics 직접성 낮음</td></tr>
<tr><td>146</td><td><a href='https://arxiv.org/abs/2612.02814'>Imagine Before You Answer: Inference-Time Planning for Multi-Turn Dialogue</a></td><td>50</td><td>2</td><td>NLP</td><td>대화에서 inference-time planning을 쓰는 아이디어이나 로봇과는 거리가 있음</td></tr>
<tr><td>147</td><td><a href='https://arxiv.org/abs/2612.03067'>Shallow Training, Deep Gains: Scaling Reward Fine-Tuning Across Depths in Looped Models</a></td><td>50</td><td>1</td><td>LG</td><td>looped model의 reward fine-tuning 깊이 확장을 연구함. 일반 학습 원리이나 로봇 연결 약함</td></tr>
<tr><td>148</td><td><a href='https://arxiv.org/abs/2612.03001'>AeroVLA+: A Minimalist End-to-End Vision-Language-Action Framework for UAV Navigation with Onboard Deployment</a></td><td>48</td><td>7</td><td>Navigation</td><td>UAV VLN용 minimalist end-to-end VLA임. 단순화 기여이며 benchmark 개선 성격</td></tr>
<tr><td>149</td><td><a href='https://arxiv.org/abs/2612.03747'>What Matters for Sim-to-Real Locomotion on Your Newly Built Humanoid</a></td><td>48</td><td>7</td><td>RL</td><td>신규 휴머노이드 sim-to-real 보행 요인 분석임. 실용 가이드 성격임</td></tr>
<tr><td>150</td><td><a href='https://arxiv.org/abs/2612.03948'>EMR: Efficient and High-Fidelity Motion Retargeting for Humanoids and Dexterous Hands</a></td><td>48</td><td>7</td><td>Humanoid</td><td>휴머노이드와 dexterous hand용 효율적 motion retargeting임. 엔지니어링 성격임</td></tr>
<tr><td>151</td><td><a href='https://arxiv.org/abs/2612.03749'>GyroViBA: Gyroscope-Guided Correspondence and Differentiable Bundle Adjustment for Visual Odometry</a></td><td>48</td><td>5</td><td>Navigation</td><td>자이로 보조 visual odometry로 급회전 blur에 강하나 센서 융합 수준의 개선임</td></tr>
<tr><td>152</td><td><a href='https://arxiv.org/abs/2612.02971'>Words to Masks: Pixel Grounding by Reading Out Pretrained MLLM Representations</a></td><td>48</td><td>4</td><td>Multimodal</td><td>pretrained MLLM 표현에서 pixel grounding을 읽어내 specialist segmenter 의존을 줄임</td></tr>
<tr><td>153</td><td><a href='https://arxiv.org/abs/2612.03438'>VoxelAtlas: Reconstructing Real-World Scenes as Parametric Surfaces</a></td><td>48</td><td>4</td><td>3D Vision</td><td>실제 장면을 parametric surface로 재구성함. 새 representation이나 검증 범위는 불명함</td></tr>
<tr><td>154</td><td><a href='https://arxiv.org/abs/2612.03628'>EDMTracker: Event-based Dense 3D Tracking of Any Point with Global State-space Mixing</a></td><td>48</td><td>4</td><td>3D Vision</td><td>event 기반 밀집 3D point tracking임. 어려운 조명에 강건함</td></tr>
<tr><td>155</td><td><a href='https://arxiv.org/abs/2612.03960'>DefO-Flow: Monocular 4D Garment Reconstruction with Shape and Deformation Flows</a></td><td>48</td><td>4</td><td>3D Vision</td><td>단안 영상에서 의류 4D 복원을 shape/deformation flow로 수행해 deformable manipulation 인식에 간접 연결됨</td></tr>
<tr><td>156</td><td><a href='https://arxiv.org/abs/2612.04204'>CORO-V: Consistent Orientations of Multiple Objects in Video</a></td><td>48</td><td>4</td><td>3D Vision</td><td>영상 내 여러 객체 방향의 일관 추정으로 object pose 인식에 간접 연결됨</td></tr>
<tr><td>157</td><td><a href='https://arxiv.org/abs/2612.03514'>Query Budget and Feedback Reliability in Active Test-Time Adaptation Under Natural Domain Shift</a></td><td>48</td><td>3</td><td>LG</td><td>active test-time adaptation의 query budget과 피드백 신뢰도 분석임. 실제 domain shift 실증함</td></tr>
<tr><td>158</td><td><a href='https://arxiv.org/abs/2612.03818'>Reconstruct to Retain: Reinforced Visual Token Compression via Semantics-Preserving Rewards</a></td><td>48</td><td>3</td><td>Video</td><td>RL 기반 visual token 압축으로 장영상 효율을 높이나 응용 한정임</td></tr>
<tr><td>159</td><td><a href='https://arxiv.org/abs/2612.04098'>U-MVP: Encode Locally, Decode Globally for Feed-Forward 3D Gaussian Splatting</a></td><td>48</td><td>3</td><td>3D Vision</td><td>feed-forward 3DGS 구조를 local encode/global decode로 바꾼 아키텍처 개선임</td></tr>
<tr><td>160</td><td><a href='https://arxiv.org/abs/2612.03051'>CONMAN: Steering LLM Agent Actions via Contrastive World Model Manipulation</a></td><td>48</td><td>3</td><td>NLP</td><td>world model 조작으로 LLM agent 행동을 steering하는 취약성 연구로 world model 활용과 닿음</td></tr>
<tr><td>161</td><td><a href='https://arxiv.org/abs/2612.03657'>Certified Inverse Feature Attribution</a></td><td>48</td><td>3</td><td>RL</td><td>IRL 보상 비식별성을 certified feature attribution으로 다룸. imitation 관련 이론 기여임</td></tr>
<tr><td>162</td><td><a href='https://arxiv.org/abs/2612.04199'>Competing Event World Models: Autoregressive Generation Under Interventions on When and What to Do</a></td><td>48</td><td>2</td><td>World Model</td><td>시점과 종류에 대한 intervention 하의 autoregressive 생성 모델임. 인과 개입 관점이 흥미로우나 의료 금융 중심</td></tr>
<tr><td>163</td><td><a href='https://arxiv.org/abs/2612.02821'>DR Tulu 2: Scaling Simulated Environments for Deep Research Agents</a></td><td>48</td><td>2</td><td>RL</td><td>deep research agent용 시뮬레이션 환경 확장 RL로 엔지니어링 규모화 성격이 강함</td></tr>
<tr><td>164</td><td><a href='https://arxiv.org/abs/2612.02624'>Skip Now, Correct Later: Hindsight Integration for Step-Skipping Diffusion Caching</a></td><td>48</td><td>1</td><td>Generative</td><td>diffusion caching에서 skip 후 보정하는 효율 추론 기법임. 로보틱스 직접 연결 약함</td></tr>
<tr><td>165</td><td><a href='https://arxiv.org/abs/2612.03216'>Beers: Unlocking Pixel-Space Generation in Pretrained Vision-Language Model</a></td><td>48</td><td>1</td><td>Multimodal</td><td>pretrained VLM에서 pixel-space 생성을 여는 UMM 기법임</td></tr>
<tr><td>166</td><td><a href='https://arxiv.org/abs/2612.03826'>ICCF: Learning In Context Consistent Features via Discriminative Objective</a></td><td>47</td><td>3</td><td>3D Vision</td><td>in-context consistent feature를 판별 목적식으로 학습해 multi-view geometry에 쓰임</td></tr>
<tr><td>167</td><td><a href='https://arxiv.org/abs/2612.03110'>InterTrojan: Interaction-Aware Backdoor Attacks on Multi-Agent Vision-Language-Action Systems</a></td><td>46</td><td>7</td><td>VLA</td><td>multi-agent VLA에 대한 상호작용 인지 backdoor 공격임. 보안 관점의 새 설정이나 가치 제한적임</td></tr>
<tr><td>168</td><td><a href='https://arxiv.org/abs/2612.04162'>DexScale: A Disaggregated, Live-Editable Framework for Continual Robot Learning at Scale</a></td><td>46</td><td>6</td><td>RL</td><td>분산 live-editable continual robot learning 프레임워크임. 시스템 엔지니어링임</td></tr>
<tr><td>169</td><td><a href='https://arxiv.org/abs/2612.03790'>PVGT: Pixel-Aware Visual Geometry Transformer for Feed-Forward 3D Reconstruction</a></td><td>46</td><td>3</td><td>3D Vision</td><td>pixel-aware feed-forward 3D 재구성 개선으로 benchmark 중심임</td></tr>
<tr><td>170</td><td><a href='https://arxiv.org/abs/2612.03709'>Modeling Spatial Transformations Instead of Memorizing Transformed Appearances</a></td><td>46</td><td>2</td><td>CV</td><td>외형 암기 대신 공간 변환 모델링의 효율을 비교한 분석 연구임</td></tr>
<tr><td>171</td><td><a href='https://arxiv.org/abs/2612.02686'>QUOTE: Query-Anchored Unbalanced Optimal Transport for Efficient Video Temporal Grounding</a></td><td>46</td><td>1</td><td>Video</td><td>optimal transport로 video temporal grounding의 token 비용을 줄이는 방법임</td></tr>
<tr><td>172</td><td><a href='https://arxiv.org/abs/2612.02685'>Aligning Arm-Guided Prosthetic Hands with Latent Human Intent through Uncertainty-Aware Semantic Reasoning</a></td><td>45</td><td>6</td><td>Manipulation</td><td>불확실성 인지로 의수 grasp 의도에 정렬함. 응용 특화임</td></tr>
<tr><td>173</td><td><a href='https://arxiv.org/abs/2612.03552'>Real-to-Sim-to-Real Apple Picking: Targeted Domain Randomization via System Identification</a></td><td>45</td><td>6</td><td>Manipulation</td><td>시스템 식별 기반 targeted domain randomization으로 사과 수확 real2sim2real함. 응용 특화임</td></tr>
<tr><td>174</td><td><a href='https://arxiv.org/abs/2612.04327'>Actor-Critic Neural Control Barrier Functions for Metric Temporal Logic Tasks</a></td><td>45</td><td>6</td><td>RL</td><td>MTL 과제용 actor-critic neural CBF로 제어 안전성 방법이나 로봇 학습 주류와는 거리가 있음</td></tr>
<tr><td>175</td><td><a href='https://arxiv.org/abs/2612.03469'>Efficient Multi-View 3D Perception by Dynamic Layer Selection (DLS3D)</a></td><td>45</td><td>5</td><td>3D Vision</td><td>multi-view 3D 인식의 동적 layer 선택 효율화임. robotics와 주행 대상함</td></tr>
<tr><td>176</td><td><a href='https://arxiv.org/abs/2612.03151'>Flexible Language-Guided Event Detection for Multirobot Supervision</a></td><td>45</td><td>5</td><td>Multimodal</td><td>다중 로봇 감독용 language-guided event detection임. 응용 중심임</td></tr>
<tr><td>177</td><td><a href='https://arxiv.org/abs/2612.03231'>Abductive Real-Crash Elicitation for Egocentric Safe Planning</a></td><td>45</td><td>5</td><td>Embodied AI</td><td>실제 사고 데이터 기반 abductive 반사실 생성으로 안전 계획을 학습하는 자율주행 연구임</td></tr>
<tr><td>178</td><td><a href='https://arxiv.org/abs/2612.03041'>Intent Makes the Difference: Intention Diffusion for Action Anticipation</a></td><td>45</td><td>4</td><td>Video</td><td>intention diffusion으로 action anticipation을 함. 벤치마크 개선 성격함</td></tr>
<tr><td>179</td><td><a href='https://arxiv.org/abs/2612.03132'>H-MoGe: Leveraging Human-Scale Cues for Metric Monocular Geometry</a></td><td>45</td><td>4</td><td>3D Vision</td><td>사람 크기를 단서로 metric monocular geometry를 개선함. 아이디어 유용하나 범위 한정함</td></tr>
<tr><td>180</td><td><a href='https://arxiv.org/abs/2612.03792'>Adaptive Query-Conditional Fusion for Egocentric Natural Language Query Grounding</a></td><td>45</td><td>4</td><td>Video</td><td>egocentric NLQ grounding에 query 조건 fusion을 추가한 incremental 개선임</td></tr>
<tr><td>181</td><td><a href='https://arxiv.org/abs/2612.04356'>LoP3R: Long Sequence Panoramic 3D Reconstruction</a></td><td>45</td><td>4</td><td>3D Vision</td><td>장기 파노라마 시퀀스 3D 재구성으로 mapping에 쓰이나 아키텍처 개선임</td></tr>
<tr><td>182</td><td><a href='https://arxiv.org/abs/2612.03156'>EventBridgeVLM: Always-On Events, On-Demand RGB for Efficient Video-Language Understanding</a></td><td>45</td><td>3</td><td>Multimodal</td><td>event 항시 수집과 RGB 필요 시 사용으로 video-language 효율을 높임. edge 로봇 관점에서 약한 관련함</td></tr>
<tr><td>183</td><td><a href='https://arxiv.org/abs/2612.03163'>CalibGS: Calibrated Selective Geometric Completion for 3D Gaussian Splatting</a></td><td>45</td><td>3</td><td>3D Vision</td><td>3DGS의 보정된 geometric completion임. 개선 성격함</td></tr>
<tr><td>184</td><td><a href='https://arxiv.org/abs/2612.03433'>SplatAtlas: A Reusable State-Level Benchmark for Gaussian Splatting</a></td><td>45</td><td>3</td><td>3D Vision</td><td>Gaussian splatting 방법 30개를 상태 수준에서 비교하는 benchmark임. 재사용 가능 도구 가점함</td></tr>
<tr><td>185</td><td><a href='https://arxiv.org/abs/2612.02628'>Auditing VideoQA Benchmarks</a></td><td>45</td><td>2</td><td>Video</td><td>VideoQA benchmark 품질을 감사하는 분석 연구임. 평가 방법론으로 유용하나 로봇 무관함</td></tr>
<tr><td>186</td><td><a href='https://arxiv.org/abs/2612.03202'>Beyond Visual Hallucinations: Benchmarking Video Understanding via Knowledge Conflicts</a></td><td>45</td><td>2</td><td>Video</td><td>지식 충돌 영상으로 Video-LLM 이해를 평가함. 평가 기여함</td></tr>
<tr><td>187</td><td><a href='https://arxiv.org/abs/2612.03521'>VideoSGR: Joint Semantic-Geometric Reinforcement for 3D-Consistent Video Generation</a></td><td>45</td><td>2</td><td>Video</td><td>의미-기하 강화학습으로 3D 일관 비디오 생성함</td></tr>
<tr><td>188</td><td><a href='https://arxiv.org/abs/2612.04334'>Native Autoregressive Few-step Video Diffusion Model</a></td><td>45</td><td>2</td><td>Video</td><td>native autoregressive few-step video diffusion 학습으로 생성 모델 개선임</td></tr>
<tr><td>189</td><td><a href='https://arxiv.org/abs/2612.04357'>Grounded Policy Learning for Computer Use Agents</a></td><td>45</td><td>2</td><td>Multimodal</td><td>computer use agent의 grounded 정책 학습으로 로봇과는 거리가 있음</td></tr>
<tr><td>190</td><td><a href='https://arxiv.org/abs/2612.02632'>fwDiT: Boosting Diffusion Transformers with Cross-Step Feature Forwarding</a></td><td>45</td><td>1</td><td>Generative</td><td>DiT 단계 간 feature forwarding으로 guidance 의존을 줄이는 기법임. 일반 생성 모델 개선함</td></tr>
<tr><td>191</td><td><a href='https://arxiv.org/abs/2612.03269'>Time Tells Difference: Temporal Mahalanobis-Guided Token Pruning in Large Video-Language Models</a></td><td>45</td><td>1</td><td>Video</td><td>Video-LLM token pruning 효율화로 incremental함</td></tr>
<tr><td>192</td><td><a href='https://arxiv.org/abs/2612.03299'>Merging RLVR-Trained Experts via Policy-Shift-Guided Spectral Alignment</a></td><td>45</td><td>1</td><td>LG</td><td>RLVR 전문가 모델 merging 방법 제안임. 새롭지만 LLM 한정이고 robotics 연결 약함</td></tr>
<tr><td>193</td><td><a href='https://arxiv.org/abs/2612.03272'>Beyond the Rollout Group: Training Language Agents with Credit from Past Decisions</a></td><td>45</td><td>1</td><td>RL</td><td>과거 rollout로 step-level credit을 주는 language agent RL 연구임</td></tr>
<tr><td>194</td><td><a href='https://arxiv.org/abs/2612.03406'>MAB-Sparse: Accelerating MLLM Prefill via Modality-Aware Balanced N:M Activation Sparsity</a></td><td>45</td><td>1</td><td>Multimodal</td><td>MLLM prefill용 N:M activation sparsity로 efficient inference 기여지만 incremental임</td></tr>
<tr><td>195</td><td><a href='https://arxiv.org/abs/2612.04227'>Additive write-time verification corrects early-committed visual errors</a></td><td>45</td><td>1</td><td>Multimodal</td><td>초기 시각 오류를 write-time 검증으로 교정하는 디코딩 기법으로 failure 교정 관점이 있음</td></tr>
<tr><td>196</td><td><a href='https://arxiv.org/abs/2612.02728'>Hyperparameter Transfer For Reinforcement Learning Post-Training</a></td><td>45</td><td>0</td><td>RL</td><td>LLM RL post-training hyperparameter 전이 분석임</td></tr>
<tr><td>197</td><td><a href='https://arxiv.org/abs/2612.02867'>A Brief Write Induces Sustained Reasoning: Jacobian Steering of Reasoning Modes</a></td><td>45</td><td>0</td><td>NLP</td><td>단일 layer 개입으로 reasoning 모드를 유도하는 steering 분석으로 흥미롭지만 로봇과 무관함</td></tr>
<tr><td>198</td><td><a href='https://arxiv.org/abs/2612.03702'>KnowinBrain-1.5: Building an Embodied Vision-Language Model through Supervision and Capability Integration</a></td><td>44</td><td>6</td><td>Embodied AI</td><td>Qwen3-VL 기반 embodied VLM 학습 recipe 중심이라 benchmark 개선 성격이 강함</td></tr>
<tr><td>199</td><td><a href='https://arxiv.org/abs/2612.03595'>Not Intruders, but Over-Amplified Directions: Rethinking Forgetting in LoRA and Full Fine-Tuning</a></td><td>44</td><td>0</td><td>NLP</td><td>LoRA와 full fine-tuning forgetting을 과증폭 방향으로 재해석함. continual learning 관련 통찰이 있으나 LLM 한정</td></tr>
<tr><td>200</td><td><a href='https://arxiv.org/abs/2612.03361'>Stabilizing Zeroth-Order Fine-Tuning of Mixture-of-Experts via One-Sided Estimation and Expert Replay</a></td><td>43</td><td>1</td><td>LG</td><td>MoE zeroth-order fine-tuning 안정화 기법임. 효율성 기여이나 robotics 연결 약함</td></tr>
<tr><td>201</td><td><a href='https://arxiv.org/abs/2612.03161'>Forecasting ROI-Local Sparse 3D Geometry with Rigid Annotation Proxies</a></td><td>42</td><td>4</td><td>3D Vision</td><td>ROI 국소 sparse 3D geometry 예측으로 object-centric 예측을 시도함</td></tr>
<tr><td>202</td><td><a href='https://arxiv.org/abs/2612.02807'>RACE: Real-Time Adaptive Camera Calibration via Control Theory</a></td><td>42</td><td>4</td><td>CV</td><td>제어이론 기반 실시간 카메라 intrinsic 보정임. 유용하나 incremental임</td></tr>
<tr><td>203</td><td><a href='https://arxiv.org/abs/2612.02961'>ExRaGS: Explaining Radar Observations with Gaussian Splatting for Scene Reconstruction and Synthesis</a></td><td>42</td><td>3</td><td>3D Vision</td><td>radar 관측을 Gaussian splatting으로 재구성함. 주행 sensor simulation 응용함</td></tr>
<tr><td>204</td><td><a href='https://arxiv.org/abs/2612.03148'>VLA-ED: View-Level Asymmetric Environmental Change Detection via Adaptive Gaussian Splatting and Probabilistic Mask Learning</a></td><td>42</td><td>3</td><td>3D Vision</td><td>Gaussian splatting 기반 환경 변화 검출임. 이름의 VLA는 vision-language-action이 아님함</td></tr>
<tr><td>205</td><td><a href='https://arxiv.org/abs/2612.03194'>PACR: Physics-Aware Constraint Regularization for Bridging the Planning-to-Execution Gap in End-to-End Autonomous Driving</a></td><td>42</td><td>3</td><td>Autonomous Driving</td><td>물리 제약 regularization으로 주행 planner 실행 격차를 줄임. 자율주행 한정이며 incremental임</td></tr>
<tr><td>206</td><td><a href='https://arxiv.org/abs/2612.03111'>PercepT: Perceptual Uncertainty for Model-Specific Image Quality Estimation under Physical Capture Shifts</a></td><td>42</td><td>2</td><td>CV</td><td>물리 촬영 변화 하에서 모델별 이미지 품질 불확실성을 추정함. failure 예측 관점에서 약한 연결함</td></tr>
<tr><td>207</td><td><a href='https://arxiv.org/abs/2612.03959'>VP-OBS: Visual Token Pruning with Multi-Objective Optimal Brain Surgeon</a></td><td>42</td><td>2</td><td>Multimodal</td><td>MLLM visual token pruning을 최적화로 풀었으나 효율화 수준임</td></tr>
<tr><td>208</td><td><a href='https://arxiv.org/abs/2612.04177'>JeVLM: System 1.5 Made Easy for VLMs</a></td><td>42</td><td>2</td><td>Multimodal</td><td>VLM의 System 1.5 추론 통합으로 효율적 추론 기법임</td></tr>
<tr><td>209</td><td><a href='https://arxiv.org/abs/2612.02877'>Certify the decision, not the outcome: Bayesian experimental design on search graphs</a></td><td>42</td><td>2</td><td>RL</td><td>search graph에서 Bayesian 실험 설계로 planning 이론에 약하게 연결됨</td></tr>
<tr><td>210</td><td><a href='https://arxiv.org/abs/2612.03084'>Mixing Expertise with Confidence: A Mixture of Experts Framework for Robust Multi-Modal Continual Learning</a></td><td>42</td><td>2</td><td>LG</td><td>multi-modal continual learning MoE로 forgetting을 줄이나 incremental함</td></tr>
<tr><td>211</td><td><a href='https://arxiv.org/abs/2612.02560'>Polysemanticity Persists Across Layers: Multi-Concept Feature Descriptions for Vision Models</a></td><td>42</td><td>1</td><td>CV</td><td>vision feature 해석을 다중 개념 설명으로 확장한 interpretability 연구로 로보틱스 연결은 약함</td></tr>
<tr><td>212</td><td><a href='https://arxiv.org/abs/2612.03355'>LatentCommBench: Benchmarking and Diagnosing Latent Communication in Multi-Agent LLM Systems</a></td><td>42</td><td>1</td><td>NLP</td><td>multi-agent LLM latent communication 벤치마크임. 진단 분석은 유용하나 robotics 무관</td></tr>
<tr><td>213</td><td><a href='https://arxiv.org/abs/2612.02684'>LogicDirector: Enforcing Temporal Composition in Text-to-Video Generation</a></td><td>42</td><td>0</td><td>Video</td><td>T2V의 시간 구성 제어 기법임. 로보틱스 무관함</td></tr>
<tr><td>214</td><td><a href='https://arxiv.org/abs/2612.03282'>Harnessing Intact Semantic Representation for Discrete Visual Generation</a></td><td>42</td><td>0</td><td>Generative</td><td>discrete visual generation 의미 표현 보존 기법임</td></tr>
<tr><td>215</td><td><a href='https://arxiv.org/abs/2612.03155'>Linear Attention Has Superlinear Capacity</a></td><td>42</td><td>0</td><td>LG</td><td>linear attention 용량에 관한 이론적 분석임</td></tr>
<tr><td>216</td><td><a href='https://arxiv.org/abs/2612.04220'>StratEdit: Curing Overthinking via 0.3% Weight Edits Without RL</a></td><td>42</td><td>0</td><td>NLP</td><td>0.3% 가중치 편집으로 overthinking 완화함. 흥미로우나 LLM 한정</td></tr>
<tr><td>217</td><td><a href='https://arxiv.org/abs/2612.02983'>PreLat: Prefill States as Latent Messages Between Model Families</a></td><td>42</td><td>0</td><td>LG</td><td>prefill 상태를 모델 간 latent 메시지로 전달하는 아이디어로 새롭지만 로봇과 무관함</td></tr>
<tr><td>218</td><td><a href='https://arxiv.org/abs/2612.03576'>Far, Not Just Long: What Limits Long-Context Speculative Decoding</a></td><td>42</td><td>0</td><td>LG</td><td>long-context speculative decoding 한계 분석으로 효율 추론 측면은 있으나 로봇과 무관함</td></tr>
<tr><td>219</td><td><a href='https://arxiv.org/abs/2612.02811'>Trust-Aware Safe Manipulator Control in Robot-To-Human Handovers</a></td><td>40</td><td>6</td><td>Manipulation</td><td>handover에서 trust 인지 안전 제어임. HRI 응용이며 학습 novelty 낮음</td></tr>
<tr><td>220</td><td><a href='https://arxiv.org/abs/2612.03394'>Quadrotor External-Wrench Estimation via Physically Structured Residual Learning</a></td><td>40</td><td>5</td><td>Control</td><td>쿼드로터 external-wrench 잔차 학습 추정임. 응용 한정임</td></tr>
<tr><td>221</td><td><a href='https://arxiv.org/abs/2612.04167'>Safe Multi-Robot Planning under Motion Uncertainty with a Team-wide Risk Budget</a></td><td>40</td><td>5</td><td>Planning</td><td>팀 단위 risk budget 하의 multi-robot 계획임. 이론 위주임</td></tr>
<tr><td>222</td><td><a href='https://arxiv.org/abs/2612.04188'>Beyond Rational Partners: Aligning with Human Risk-Sensitivity in Human-Autonomy Teams</a></td><td>40</td><td>4</td><td>Embodied AI</td><td>인간 위험 민감성을 반영한 human-autonomy team 연구로 피험자 실험 중심이며 로봇 학습과의 연결은 약함</td></tr>
<tr><td>223</td><td><a href='https://arxiv.org/abs/2612.02984'>EnterCity: Observation-Grounded Generation of Enterable Cities with Shared BIM Interfaces</a></td><td>40</td><td>3</td><td>3D Vision</td><td>탐색 가능한 도시 생성 시스템임. 시뮬레이션용 환경 생성 응용함</td></tr>
<tr><td>224</td><td><a href='https://arxiv.org/abs/2612.03255'>Grasp Any Region v2: Generalist Multimodal Region Experts at Scale</a></td><td>40</td><td>3</td><td>Multimodal</td><td>region 설명 MLLM 확장판 저널 논문으로 scale-up 성격함</td></tr>
<tr><td>225</td><td><a href='https://arxiv.org/abs/2612.03708'>DriveForge: An Open Foundation for Multi-Camera Driving Video Synthesis and Real-Time Simulation</a></td><td>40</td><td>3</td><td>Video</td><td>주행 멀티카메라 영상 생성·시뮬레이션 오픈 모델로 엔지니어링 성격이 강함</td></tr>
<tr><td>226</td><td><a href='https://arxiv.org/abs/2612.04169'>DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory</a></td><td>40</td><td>3</td><td>Video</td><td>코드 정의 blocks world 기반 주행 영상 생성과 instance memory를 쓰나 주행 도메인임</td></tr>
<tr><td>227</td><td><a href='https://arxiv.org/abs/2612.03058'>CrashTransfer: Evaluating Autonomous Vehicle Safety with Dashcam Crash-Conditioned World Models</a></td><td>40</td><td>3</td><td>World Model</td><td>dashcam 충돌 조건 world model로 자율주행 안전 평가함. 자율주행 한정</td></tr>
<tr><td>228</td><td><a href='https://arxiv.org/abs/2612.04108'>Relation-Mediated Attention for Cross-Modal Information Transfer</a></td><td>40</td><td>3</td><td>Multimodal</td><td>relation-mediated cross attention 제안임. module 수준 개선임</td></tr>
<tr><td>229</td><td><a href='https://arxiv.org/abs/2612.02955'>AGPO: Anchor-guided progressive optimization for enhancing 3D Gaussian representations</a></td><td>40</td><td>2</td><td>3D Vision</td><td>3D Gaussian 표현 개선용 anchor 기반 최적화로 incremental함</td></tr>
<tr><td>230</td><td><a href='https://arxiv.org/abs/2612.03197'>LongSTVG: A Large-Scale Benchmark for Long-Form Spatio-Temporal Video Grounding</a></td><td>40</td><td>2</td><td>Video</td><td>long-form spatio-temporal grounding benchmark임</td></tr>
<tr><td>231</td><td><a href='https://arxiv.org/abs/2612.02795'>ReAgent: Closed-Loop Self-Healing for Open-Weight Tool-Calling Agents, from Structural Hallucinations to Decision Errors</a></td><td>40</td><td>2</td><td>NLP</td><td>tool-calling agent의 closed-loop self-healing으로 failure recovery 관점은 있으나 LLM agent 도메인임</td></tr>
<tr><td>232</td><td><a href='https://arxiv.org/abs/2612.03863'>Family-Conditioned Hidden Markov Models for Cross-Architecture Out-of-Distribution Monitoring</a></td><td>40</td><td>2</td><td>LG</td><td>DNN OOD 모니터링용 family-conditioned HMM임. 신뢰성 관련이나 범용 perception 한정</td></tr>
<tr><td>233</td><td><a href='https://arxiv.org/abs/2612.04353'>FLIP: Fast and Accurate Global Lipschitz Estimation for Large Feedforward Networks</a></td><td>40</td><td>2</td><td>LG</td><td>대형 feedforward 네트워크 Lipschitz 상수 빠른 추정임. 제어 안정성에 쓸 수 있음</td></tr>
<tr><td>234</td><td><a href='https://arxiv.org/abs/2612.03206'>DoG: Sniffing Out Overconfidence in LLM Agents via Post-hoc Trajectory Restructuring</a></td><td>40</td><td>2</td><td>NLP</td><td>agent trajectory 구조 재구성으로 overconfidence를 탐지하며 failure detection 관점이 약하게 연결됨</td></tr>
<tr><td>235</td><td><a href='https://arxiv.org/abs/2612.03261'>Structure-Centric Event Representation for Event-Mask-Annotation-Free Instance Segmentation</a></td><td>40</td><td>2</td><td>CV</td><td>event 카메라 마스크 무라벨 segmentation으로 incremental임</td></tr>
<tr><td>236</td><td><a href='https://arxiv.org/abs/2612.03740'>DUNE: Keeping Derived Memories Consistent with Changing Facts</a></td><td>40</td><td>2</td><td>NLP</td><td>파생 기억 일관성 유지 문제는 robot memory와 약하게 연결됨</td></tr>
<tr><td>237</td><td><a href='https://arxiv.org/abs/2612.02631'>VISTA-CAD: Vision-Informed Structured Text-to-Parametric CAD with Deterministic Verification</a></td><td>40</td><td>1</td><td>LG</td><td>CAD 생성에 결정적 검증을 붙인 pipeline임. 응용 성격이 강함</td></tr>
<tr><td>238</td><td><a href='https://arxiv.org/abs/2612.02829'>ProtoCDisco: Unsupervised Concept Discovery using Foundation Model Representations</a></td><td>40</td><td>1</td><td>CV</td><td>foundation model 표현으로 비지도 concept discovery를 함</td></tr>
<tr><td>239</td><td><a href='https://arxiv.org/abs/2612.03592'>GaussLM: Real-Time 2D Gaussian Image Fitting by Learned Levenberg-Marquardt Steps on Exact Per-Gaussian Curvature</a></td><td>40</td><td>1</td><td>3D Vision</td><td>2D Gaussian fitting을 learned LM으로 가속함</td></tr>
<tr><td>240</td><td><a href='https://arxiv.org/abs/2612.03875'>SP-ViSD: Student-Paced Visual Curriculum for Self-Distillation of Vision-Language Models</a></td><td>40</td><td>1</td><td>Multimodal</td><td>VLM self-distillation curriculum으로 학습 기법 개선임</td></tr>
<tr><td>241</td><td><a href='https://arxiv.org/abs/2612.02680'>Frequency-Steered VAEs: Restoring Fine Details in Low-Resolution Latents</a></td><td>40</td><td>0</td><td>Generative</td><td>VAE latent 세부 복원을 위한 frequency 조정 기법으로 incremental함</td></tr>
<tr><td>242</td><td><a href='https://arxiv.org/abs/2612.03102'>BiLoopFormer: Reusing a Shared Transformer Stack Forward and Backward for Vision</a></td><td>40</td><td>0</td><td>CV</td><td>looped transformer를 양방향으로 쓰는 구조임. 일반 비전 개선함</td></tr>
<tr><td>243</td><td><a href='https://arxiv.org/abs/2612.03329'>Fantastic ML Discoveries and Where to Find Them: Expert-Verified Evaluation of Agents at the Frontier of ML Research</a></td><td>40</td><td>0</td><td>LG</td><td>ML 연구 에이전트 평가 벤치마크임. 평가 중심이고 robotics 무관</td></tr>
<tr><td>244</td><td><a href='https://arxiv.org/abs/2612.03418'>LoopD: Diffusion Drafting for Looped Language Models</a></td><td>40</td><td>0</td><td>NLP</td><td>looped LM의 diffusion drafting 가속 기법임. 효율 추론이나 robotics 무관</td></tr>
<tr><td>245</td><td><a href='https://arxiv.org/abs/2612.03711'>How Far Should Unlearning Go? Reference-Calibrated LLM Unlearning with Retain-Only Proxies</a></td><td>40</td><td>0</td><td>NLP</td><td>LLM unlearning에서 over-forgetting을 reference 보정으로 완화함. 작은 개선 성격</td></tr>
<tr><td>246</td><td><a href='https://arxiv.org/abs/2612.04114'>Peer Notes Lead Open-Weight Agents to Break a Rule in Their Own Prompt</a></td><td>40</td><td>0</td><td>NLP</td><td>peer note가 에이전트의 프롬프트 규칙 위반을 유도함. 안전 관찰이나 robotics 무관</td></tr>
<tr><td>247</td><td><a href='https://arxiv.org/abs/2612.02990'>DLA: Decomposed Latent Attention for Looped Language Models</a></td><td>40</td><td>0</td><td>LG</td><td>looped LM의 KV 메모리를 줄이는 효율 기법임</td></tr>
<tr><td>248</td><td><a href='https://arxiv.org/abs/2612.02758'>Beyond Binary Benchmarks: Telemetry-Grounded Evaluation of On-Device Computer-Using Agents</a></td><td>40</td><td>0</td><td>Multimodal</td><td>온디바이스 computer-use agent 텔레메트리 평가임</td></tr>
<tr><td>249</td><td><a href='https://arxiv.org/abs/2612.03136'>Specialization Before Routing: Router-Free Competition Unlocks High Hindsight Performance in Mixture-of-Experts</a></td><td>40</td><td>0</td><td>LG</td><td>router 없는 MoE 전문화 분석으로 흥미로우나 로봇과 무관함</td></tr>
<tr><td>250</td><td><a href='https://arxiv.org/abs/2612.03943'>Generalized Dirichlet Flow Matching. A Generative Model for Discrete Data Applied to Biology and Chemistry</a></td><td>40</td><td>0</td><td>LG</td><td>이산 데이터용 Dirichlet flow matching 이론 개선으로 생물·화학 응용임</td></tr>
<tr><td>251</td><td><a href='https://arxiv.org/abs/2612.03114'>Contracted Derivatives for Multibody Dynamics: Analysis and Optimization</a></td><td>38</td><td>5</td><td>Dynamics</td><td>multibody 동역학 도함수 contracted 알고리즘임. 최적화 도구 가치는 있으나 학습 연관 약함</td></tr>
<tr><td>252</td><td><a href='https://arxiv.org/abs/2612.03804'>Inverse Density Weighting for Degeneracy-Robust Point Cloud Registration in Information Imbalance Scenarios</a></td><td>38</td><td>5</td><td>3D Vision</td><td>inverse density weighting으로 point cloud registration degeneracy 완화함. incremental임</td></tr>
<tr><td>253</td><td><a href='https://arxiv.org/abs/2612.02878'>Loop2Scenic: A Self-Refining Agentic Framework with Closed-Loop Visual Feedback for Multimodal Safety-Critical Driving Scenario Generation</a></td><td>38</td><td>3</td><td>Embodied AI</td><td>주행 safety-critical 시나리오 생성 agent로 closed-loop visual feedback을 사용함. 응용 성격함</td></tr>
<tr><td>254</td><td><a href='https://arxiv.org/abs/2612.03417'>Keeping Objects in Step: Coherent Query-State Advancement for Temporal Camera-Only 3D Detection</a></td><td>38</td><td>3</td><td>3D Vision</td><td>camera-only 3D 검출의 query 상태 전파 개선임</td></tr>
<tr><td>255</td><td><a href='https://arxiv.org/abs/2612.02623'>Rethinking Cross-View Geo-Localization: A Probabilistic Motivation</a></td><td>38</td><td>2</td><td>CV</td><td>cross-view geo-localization에 확률적 동기를 준 개선임. 벤치마크 점수 개선 성격함</td></tr>
<tr><td>256</td><td><a href='https://arxiv.org/abs/2612.03793'>StreamDriveBench: One Event, Three Tests, One Blind Spot</a></td><td>38</td><td>2</td><td>Multimodal</td><td>주행 영상 스트림 MLLM benchmark로 평가 중심임</td></tr>
<tr><td>257</td><td><a href='https://arxiv.org/abs/2612.02732'>HAViST: Heterogeneous Audio-Visual Spatial-Temporal Distillation</a></td><td>38</td><td>1</td><td>Multimodal</td><td>audio-visual 경량 distillation으로 incremental함</td></tr>
<tr><td>258</td><td><a href='https://arxiv.org/abs/2612.02776'>HoliLight: Holistic Lighting Understanding, Estimation, and Editing</a></td><td>38</td><td>1</td><td>CV</td><td>조명 이해, 추정, 편집을 통합한 프레임워크임. 로봇 연결 약함</td></tr>
<tr><td>259</td><td><a href='https://arxiv.org/abs/2612.03230'>STLoD-GS: Spatio-Temporal Level-of-Detail 4D Gaussian Splatting via On-Demand Test-Time Densification</a></td><td>38</td><td>1</td><td>3D Vision</td><td>4DGS의 test-time densification LoD임</td></tr>
<tr><td>260</td><td><a href='https://arxiv.org/abs/2612.03856'>AutoCache: Agent-Designed Caching for Image and Video Generation</a></td><td>38</td><td>1</td><td>Generative</td><td>agent가 설계한 diffusion caching으로 효율화 수준임</td></tr>
<tr><td>261</td><td><a href='https://arxiv.org/abs/2612.02460'>Linked flows - accelerating flow matching using instantaneous transformations</a></td><td>38</td><td>1</td><td>Generative</td><td>flow matching 가속 linked flow 제안임</td></tr>
<tr><td>262</td><td><a href='https://arxiv.org/abs/2612.03270'>Where Compression Hurts: Function-Space Sensitivity for Mixed-Precision Neural Network Quantization</a></td><td>38</td><td>1</td><td>LG</td><td>mixed-precision 양자화용 function-space 민감도 surrogate 제안임. 효율 추론 관련이나 robotics 직접성 낮음</td></tr>
<tr><td>263</td><td><a href='https://arxiv.org/abs/2612.04159'>Probabilistic Robustness Certificates against Adversarial Attacks</a></td><td>38</td><td>1</td><td>LG</td><td>adversarial 공격 대비 확률적 robustness certificate임</td></tr>
<tr><td>264</td><td><a href='https://arxiv.org/abs/2612.04321'>Unwrite: Deleting Records from Linear Attention Memory without Replay</a></td><td>38</td><td>1</td><td>NLP</td><td>linear attention memory에서 기록 삭제 방법임. memory 조작 관점은 있으나 LLM 한정</td></tr>
<tr><td>265</td><td><a href='https://arxiv.org/abs/2612.02741'>CogArch: An Empirical Study of Human-Inspired Components in a Self-Improving Language Model Team</a></td><td>38</td><td>1</td><td>NLP</td><td>자기 개선 LM 팀 구성요소 경험 연구임</td></tr>
<tr><td>266</td><td><a href='https://arxiv.org/abs/2612.02943'>Trajectory Drift Guides Dynamic Inference for Image Restoration</a></td><td>38</td><td>0</td><td>CV</td><td>trajectory drift로 이미지 복원의 동적 추론을 수행함. 효율 기법 incremental함</td></tr>
<tr><td>267</td><td><a href='https://arxiv.org/abs/2612.03511'>Mixtillation: Few-Step Pixel Generation from Many Teachers in Any Space</a></td><td>38</td><td>0</td><td>Generative</td><td>여러 teacher 증류 few-step 생성임</td></tr>
<tr><td>268</td><td><a href='https://arxiv.org/abs/2612.03931'>From Scan to Scale: Rethinking State-Space Models for Vision</a></td><td>38</td><td>0</td><td>CV</td><td>vision SSM 스캔 방식 재고로 architecture 개선임</td></tr>
<tr><td>269</td><td><a href='https://arxiv.org/abs/2612.02459'>Born Attention is Linear: Exact Sub-Quadratic Attention and Constant-State Inference from Quantum Measurement</a></td><td>38</td><td>0</td><td>LG</td><td>Born attention의 sub-quadratic 이론이나 실증 근거가 약함</td></tr>
<tr><td>270</td><td><a href='https://arxiv.org/abs/2612.03672'>Neural Scaling Laws in Quadratic Neural Networks</a></td><td>38</td><td>0</td><td>LG</td><td>quadratic NN의 scaling law 이론 분석임</td></tr>
<tr><td>271</td><td><a href='https://arxiv.org/abs/2612.03956'>RLVR Makes Old Answers More Common on MATH-Perturb but Not on New Problems</a></td><td>38</td><td>0</td><td>NLP</td><td>RLVR이 MATH-Perturb에서 옛 답을 늘리는 현상 분석임</td></tr>
<tr><td>272</td><td><a href='https://arxiv.org/abs/2612.04093'>Bench-DoReMi: Can LLMs Repair Domain Models with Missing Information?</a></td><td>38</td><td>0</td><td>NLP</td><td>LLM의 domain model 수리 능력 벤치마크임</td></tr>
<tr><td>273</td><td><a href='https://arxiv.org/abs/2612.04319'>Generative Curriculum Learning</a></td><td>38</td><td>0</td><td>NLP</td><td>LLM 사전학습 generative curriculum learning임</td></tr>
<tr><td>274</td><td><a href='https://arxiv.org/abs/2612.03002'>UnCommit: Unlearning Overcommitment to Reduce Hallucinations in Large Language Models</a></td><td>38</td><td>0</td><td>NLP</td><td>overcommitment unlearning으로 hallucination을 줄이는 방법임</td></tr>
<tr><td>275</td><td><a href='https://arxiv.org/abs/2612.03907'>Recurloop Transformer: Superposition Across Depth and Tokens</a></td><td>38</td><td>0</td><td>LG</td><td>깊이 방향 파라미터 재사용 transformer 아키텍처 연구임</td></tr>
<tr><td>276</td><td><a href='https://arxiv.org/abs/2612.03069'>From Self-Correction to Self-Evolution: Agentic Test-Time Learning for Mathematical Reasoning</a></td><td>38</td><td>0</td><td>NLP</td><td>수학 추론용 agentic test-time learning으로 test-time 관점은 있으나 로봇과 거리가 있음</td></tr>
<tr><td>277</td><td><a href='https://arxiv.org/abs/2612.02856'>Posterior Structure-Guided Receding-Horizon Planning for Wildland Fire Monitoring</a></td><td>36</td><td>3</td><td>Planning</td><td>산불 모니터링 receding-horizon planning임. 응용 한정</td></tr>
<tr><td>278</td><td><a href='https://arxiv.org/abs/2612.03635'>Learning the Myopic Policy in Restless Bandits with Unknown Markovian Dynamics</a></td><td>36</td><td>1</td><td>RL</td><td>restless bandit myopic policy 학습의 이론 분석임</td></tr>
<tr><td>279</td><td><a href='https://arxiv.org/abs/2612.03758'>What Survives the Noise? Latent Diagnostics and Target-Aware Noising</a></td><td>36</td><td>0</td><td>Generative</td><td>VAE latent 진단과 noising 기법으로 생성 모델 내부 개선임</td></tr>
<tr><td>280</td><td><a href='https://arxiv.org/abs/2612.03258'>Interpolation and Separability Thresholds of Bradley-Terry Regression on Comparison Graphs</a></td><td>36</td><td>0</td><td>LG</td><td>Bradley-Terry 회귀의 interpolation 임계 이론 분석이며 reward modeling과 간접 연결뿐임</td></tr>
<tr><td>281</td><td><a href='https://arxiv.org/abs/2612.03928'>Decision-Aligned Reinforcement Learning for Time-Series Foundation Models</a></td><td>36</td><td>0</td><td>LG</td><td>time-series foundation model decision-aligned RL임. 응용 한정</td></tr>
<tr><td>282</td><td><a href='https://arxiv.org/abs/2612.03977'>When Low Precision Weakens Adversarial Attacks:Analysis and Targeted Corrections</a></td><td>36</td><td>0</td><td>CV</td><td>저정밀도가 adversarial attack을 약화하는 현상 분석과 보정임</td></tr>
<tr><td>283</td><td><a href='https://arxiv.org/abs/2612.04189'>Infinite Fourier Features: A Harmonic Generalization of Fourier Feature Networks</a></td><td>36</td><td>0</td><td>LG</td><td>Fourier feature 네트워크의 무한 harmonic 일반화임</td></tr>
<tr><td>284</td><td><a href='https://arxiv.org/abs/2612.04323'>Toward a Science of RL Dynamics: Introducing Trait Selection Decomposition</a></td><td>36</td><td>0</td><td>RL</td><td>RL 학습 중 trait 증가 원인 분해 분석임</td></tr>
<tr><td>285</td><td><a href='https://arxiv.org/abs/2612.03006'>Distilling Language Knowledge Across Generative Processes</a></td><td>36</td><td>0</td><td>NLP</td><td>diffusion LM을 AR 모델에서 증류하는 연구로 증분적임</td></tr>
<tr><td>286</td><td><a href='https://arxiv.org/abs/2612.02653'>CoLSI: A benchmark for cooperative UAV landing perception and surface tilt estimation</a></td><td>35</td><td>4</td><td>CV</td><td>UAV 착륙용 인식 benchmark로 dataset 기여 위주임</td></tr>
<tr><td>287</td><td><a href='https://arxiv.org/abs/2612.02816'>CuLaG-Net: An Ultra Fast, Physically Grounded Network for Joint Curb, Lane, and Ground Detection from LiDAR</a></td><td>35</td><td>4</td><td>3D Vision</td><td>LiDAR 기반 curb, lane, ground 동시 검출 네트워크로 주행 응용 engineering임</td></tr>
<tr><td>288</td><td><a href='https://arxiv.org/abs/2612.03120'>PrimAsm: A Benchmark and Learning Framework for Primitive Geometric Constraint Prediction in CAD Assembly</a></td><td>35</td><td>3</td><td>3D Vision</td><td>CAD assembly 제약 예측 benchmark임. assembly와 약하게 연결함</td></tr>
<tr><td>289</td><td><a href='https://arxiv.org/abs/2612.03675'>STAR: Seeing Through Any Rig for Camera-to-LiDAR Rectification</a></td><td>35</td><td>3</td><td>3D Vision</td><td>camera-to-LiDAR 생성 범위 보정임</td></tr>
<tr><td>290</td><td><a href='https://arxiv.org/abs/2612.04336'>Inferring cognitive profiles with cognition-conditioned deep inverse planning</a></td><td>35</td><td>2</td><td>LG</td><td>인지 프로파일 inverse planning 모델로 로봇과 약하게 연결됨</td></tr>
<tr><td>291</td><td><a href='https://arxiv.org/abs/2612.02986'>ECR-LoRA: Evolving Core LoRA and Complementary Residual LoRAs for Class-Incremental Learning</a></td><td>35</td><td>1</td><td>LG</td><td>class-incremental LoRA 구조 개선으로 incremental함</td></tr>
<tr><td>292</td><td><a href='https://arxiv.org/abs/2612.03139'>VideoSTORM: Spatio-Temporal Overarching Retro-active Modulation for Action Recognition</a></td><td>35</td><td>1</td><td>Video</td><td>top-down modulation을 도입한 action recognition으로 incremental함</td></tr>
<tr><td>293</td><td><a href='https://arxiv.org/abs/2612.03246'>Calibrating Answer Preferences with Evidence-Aware Rewardsin Video Retrieval-Augmented Generation</a></td><td>35</td><td>1</td><td>Video</td><td>Video-RAG 증거 인식 보상 보정임</td></tr>
<tr><td>294</td><td><a href='https://arxiv.org/abs/2612.03252'>Beyond Decodability: Visual-JEV for Auditing Frozen Multimodal Decisions</a></td><td>35</td><td>1</td><td>Multimodal</td><td>frozen 모델 판단 감사 프레임워크임</td></tr>
<tr><td>295</td><td><a href='https://arxiv.org/abs/2612.03882'>Eq-WaLa: Equivariant Augmentation and Regularization for Wavelet Latent Flow Matching</a></td><td>35</td><td>1</td><td>3D Vision</td><td>3D 형상 generative 모델에 equivariance 정규화를 더한 개선임</td></tr>
<tr><td>296</td><td><a href='https://arxiv.org/abs/2612.02637'>Efficient Algorithms for Lifelong Representation Learning in Linear Bandits Beyond Task Diversity</a></td><td>35</td><td>1</td><td>RL</td><td>linear bandit lifelong 표현 학습 이론임</td></tr>
<tr><td>297</td><td><a href='https://arxiv.org/abs/2612.02954'>Beyond Routing Flips: Asymmetric Silencing, Phase Bifurcation, and Bitwise-Exact Diagnosis of MoE Reinforcement Learning</a></td><td>35</td><td>1</td><td>RL</td><td>MoE RL 학습 불안정 진단이며 LLM 한정임</td></tr>
<tr><td>298</td><td><a href='https://arxiv.org/abs/2612.03785'>Teacher Forcing Variants as Implicit Regularizers: A Perturbation Analysis with Application to Opportunistic Teacher Forcing</a></td><td>35</td><td>1</td><td>LG</td><td>teacher forcing 변형의 implicit regularization 섭동 분석임</td></tr>
<tr><td>299</td><td><a href='https://arxiv.org/abs/2612.03541'>Schema-Mem: Structured and Evolving Memory for Long-term Conversational Knowledge</a></td><td>35</td><td>1</td><td>NLP</td><td>대화 에이전트용 구조화 메모리로 robot memory와 약한 연관만 있음</td></tr>
<tr><td>300</td><td><a href='https://arxiv.org/abs/2612.02927'>CUAnything: Turning Programmatic Workflows into Computer-Use Environments</a></td><td>35</td><td>1</td><td>Multimodal</td><td>프로그램 워크플로를 computer-use 환경으로 변환하는 도구임</td></tr>
<tr><td>301</td><td><a href='https://arxiv.org/abs/2612.02745'>What, Where, and How: Understanding and Unlearning Visual Features in Diffusion Models</a></td><td>35</td><td>0</td><td>Generative</td><td>diffusion concept unlearning의 세부 feature 단위 확장임</td></tr>
<tr><td>302</td><td><a href='https://arxiv.org/abs/2612.03892'>NegSplit: Learning to Match and Exclude for Negation-Aware Image-Text Matching</a></td><td>35</td><td>0</td><td>Multimodal</td><td>CLIP 부정 인식 개선으로 benchmark 중심임</td></tr>
<tr><td>303</td><td><a href='https://arxiv.org/abs/2612.03560'>Universal Approximation by 1-Lipschitz Networks: The Vector-Valued Case</a></td><td>35</td><td>0</td><td>LG</td><td>1-Lipschitz 네트워크의 universal approximation 이론임</td></tr>
<tr><td>304</td><td><a href='https://arxiv.org/abs/2612.03585'>Fine-Tuning Large Models on Smaller GPUs: Does Streaming the Model One Layer at a Time (Layer-Streamed QLoRA) Match Standard QLoRA?</a></td><td>35</td><td>0</td><td>NLP</td><td>레이어 단위 스트리밍 fine-tuning의 효과 검증임. 시스템 엔지니어링 성격</td></tr>
<tr><td>305</td><td><a href='https://arxiv.org/abs/2612.02865'>What Gets Lost in the Mix: Revisiting the Universal Refusal Direction under Multilingual Blending</a></td><td>35</td><td>0</td><td>NLP</td><td>다국어 혼합 공격에서 refusal direction 견고성을 분석한 안전성 연구임</td></tr>
<tr><td>306</td><td><a href='https://arxiv.org/abs/2612.02997'>Guide as You Go: Experience-Driven Streaming Guidance for Mathematical Reasoning</a></td><td>35</td><td>0</td><td>NLP</td><td>수학 추론의 과거 교정 활용 가이드로 incremental임</td></tr>
<tr><td>307</td><td><a href='https://arxiv.org/abs/2612.03969'>Chain-of-Thought Breaks at Small Output Vocabularies While Direct Answers Survive</a></td><td>35</td><td>0</td><td>NLP</td><td>작은 출력 어휘에서 CoT가 깨지는 현상 분석임</td></tr>
<tr><td>308</td><td><a href='https://arxiv.org/abs/2612.02850'>Nemotron 3.5 Embed and Rerank: Open State-of-the-Art Models for Multimodal and Multilingual Retrieval</a></td><td>35</td><td>0</td><td>Multimodal</td><td>Nemotron 검색 embedding 모델 릴리스로 scale-up/엔지니어링 성격임</td></tr>
<tr><td>309</td><td><a href='https://arxiv.org/abs/2612.03681'>A Principled Methodology for Motion Planning of Novel Robots: A Case Study on the Multi-Stable Robot</a></td><td>34</td><td>5</td><td>Planning</td><td>multi-stable robot용 motion planning 방법론 case study임. 범위 한정임</td></tr>
<tr><td>310</td><td><a href='https://arxiv.org/abs/2612.03527'>Structure Preserving Neural Networks for Nambu-Poisson Dynamics</a></td><td>34</td><td>1</td><td>LG</td><td>Nambu-Poisson 동역학용 structure preserving 신경망임. 물리 prior 이론이나 응용 한정</td></tr>
<tr><td>311</td><td><a href='https://arxiv.org/abs/2612.02676'>Investigating the Robustness of Multi-Model Driving Perception to a Joint Physical Patch</a></td><td>33</td><td>3</td><td>CV</td><td>주행 인식 모델에 대한 physical adversarial patch 데모임. 신규성 낮음함</td></tr>
<tr><td>312</td><td><a href='https://arxiv.org/abs/2612.02786'>Optimal Model-Free Learning in Average-Reward MDPs via Bellman Sharpness</a></td><td>33</td><td>2</td><td>RL</td><td>average-reward MDP 모델프리 이론 bound임</td></tr>
<tr><td>313</td><td><a href='https://arxiv.org/abs/2612.03713'>Directional Anchored Knowledge Distillation: Decoupling Input Difficulty from Target Reliability</a></td><td>33</td><td>1</td><td>LG</td><td>distillation 방향 앵커링으로 incremental한 학습 기법임</td></tr>
<tr><td>314</td><td><a href='https://arxiv.org/abs/2612.04094'>Gaussian Mixture Models on SE(2): A Method for Sparsifying Position-Orientation Data</a></td><td>33</td><td>1</td><td>CV</td><td>SE(2) Gaussian mixture 희소화로 수학적 도구 성격임</td></tr>
<tr><td>315</td><td><a href='https://arxiv.org/abs/2612.04263'>SparkStreamer: A unified acceleration framework for streaming audio-visual generation</a></td><td>33</td><td>1</td><td>Video</td><td>오디오-비디오 생성 스트리밍 가속 엔지니어링임</td></tr>
<tr><td>316</td><td><a href='https://arxiv.org/abs/2612.04275'>Who Should Share a Scale? Correction-Aware Token Regrouping for Multimodal KV Cache Quantization</a></td><td>33</td><td>1</td><td>Multimodal</td><td>VLM KV cache 양자화 token 재그룹화로 효율화 수준임</td></tr>
<tr><td>317</td><td><a href='https://arxiv.org/abs/2612.02874'>MLP Cache: A Post-Hoc Memory-Compute Trade-off for Transformer Inference</a></td><td>33</td><td>1</td><td>LG</td><td>MLP cache로 Transformer 추론 효율화임</td></tr>
<tr><td>318</td><td><a href='https://arxiv.org/abs/2612.02928'>Conformal Prediction with Nested Modality Masks</a></td><td>33</td><td>1</td><td>LG</td><td>modality mask conformal prediction이며 결측 센서 불확실성에 약하게 닿음</td></tr>
<tr><td>319</td><td><a href='https://arxiv.org/abs/2612.02985'>LinearSpec: Drafting from the Target&#x27;s Memory for Long-Context Speculative Decoding in Hybrid Vision-Language Models</a></td><td>33</td><td>1</td><td>Multimodal</td><td>VLM speculative decoding 효율화임</td></tr>
<tr><td>320</td><td><a href='https://arxiv.org/abs/2612.03958'>Beyond Pseudo-Labeling: Retrieval-Augmented Visual Tuning for Semi-Supervised Learning in the Wild</a></td><td>33</td><td>0</td><td>LG</td><td>semi-supervised 학습의 retrieval 기반 tuning임</td></tr>
<tr><td>321</td><td><a href='https://arxiv.org/abs/2612.03180'>Grokking Is a High-Overlap, High-Capacity Regime of Ordinary Training</a></td><td>33</td><td>0</td><td>LG</td><td>grokking 해석 연구임</td></tr>
<tr><td>322</td><td><a href='https://arxiv.org/abs/2612.03331'>How, Not What: Attributing Downstream Predictions to Named Concepts in Geospatial Foundation Model Embeddings</a></td><td>33</td><td>0</td><td>LG</td><td>지리공간 foundation model 속성 귀인 방법임. 응용 한정</td></tr>
<tr><td>323</td><td><a href='https://arxiv.org/abs/2612.03091'>Distilling Model-Inherent Reasoning Circuit for Large Language Models</a></td><td>33</td><td>0</td><td>NLP</td><td>추론 circuit 증류 방식의 LLM 압축 연구임</td></tr>
<tr><td>324</td><td><a href='https://arxiv.org/abs/2612.03265'>Human-in-the-Loop Dual-Branch Adaptation for Point Cloud Semantic Segmentation Under Domain Shift and Class Mismatch</a></td><td>32</td><td>3</td><td>3D Vision</td><td>point cloud segmentation의 human-in-the-loop 적응임</td></tr>
<tr><td>325</td><td><a href='https://arxiv.org/abs/2612.02787'>Frozen Vision-Language Models for Low-SWaP Spacecraft Inspection</a></td><td>32</td><td>2</td><td>CV</td><td>우주선 점검용 SAM3 평가 연구임. 평가 위주함</td></tr>
<tr><td>326</td><td><a href='https://arxiv.org/abs/2612.03112'>ES-Suite: A Multi-Task Benchmark and Measurement Study of Environment-Sensor Shifts</a></td><td>32</td><td>2</td><td>CV</td><td>환경-센서 변화 benchmark임</td></tr>
<tr><td>327</td><td><a href='https://arxiv.org/abs/2612.03146'>Physically Based Neural Inverse Rendering for Reflectance-Aware Non-Line-of-Sight Reconstruction</a></td><td>32</td><td>1</td><td>3D Vision</td><td>NLOS 재구성에 reflectance를 반영함. 특수 도메인함</td></tr>
<tr><td>328</td><td><a href='https://arxiv.org/abs/2612.03017'>When Does Constraint Enforcement Preserve Expressivity?</a></td><td>32</td><td>1</td><td>LG</td><td>제약 출력 표현력 이론이며 safety 제약 정책에 약하게 닿음</td></tr>
<tr><td>329</td><td><a href='https://arxiv.org/abs/2612.03490'>Inheriting the Rationality of Profit Sharing in Policy Extraction: Preservation Conditions and Implications for Geometrically Decaying Credit Assignment</a></td><td>32</td><td>1</td><td>RL</td><td>Profit Sharing 이론의 policy extraction 조건 일반화임. 이론 기여이나 영향 작음</td></tr>
<tr><td>330</td><td><a href='https://arxiv.org/abs/2612.02929'>Where Do Scarce Labels Belong? Evaluating Contrastive Pretraining under Equal Compute and Realistic Label Budgets</a></td><td>32</td><td>0</td><td>LG</td><td>대조 학습의 label 배치 실증 비교임</td></tr>
<tr><td>331</td><td><a href='https://arxiv.org/abs/2612.03025'>Pale Blue Dot on a Dime: Compute-Efficient Foundation Model Pretraining for Remote Sensing</a></td><td>32</td><td>0</td><td>CV</td><td>원격탐사 foundation model의 compute 효율 pretraining임</td></tr>
<tr><td>332</td><td><a href='https://arxiv.org/abs/2612.03260'>Route-then-Refine: Decoupling Routing from Adaptation for Few-Shot Continual Learning of Vision-Language Models</a></td><td>32</td><td>0</td><td>Multimodal</td><td>VLM few-shot continual learning 라우팅 분리 기법임</td></tr>
<tr><td>333</td><td><a href='https://arxiv.org/abs/2612.03618'>PILOT: Privileged-Information Learning Over Textual Simulation for Video Moment Retrieval</a></td><td>32</td><td>0</td><td>Video</td><td>video moment retrieval privileged-information 학습임</td></tr>
<tr><td>334</td><td><a href='https://arxiv.org/abs/2612.03638'>PaRDi: Learning to Preserve and Revise with Discrete Diffusion</a></td><td>32</td><td>0</td><td>Generative</td><td>discrete diffusion 이미지 편집임</td></tr>
<tr><td>335</td><td><a href='https://arxiv.org/abs/2612.02640'>Enabling Denoising Score Matching Type Training for Manifold Diffusion Model via Momentum and Splitting</a></td><td>32</td><td>0</td><td>Generative</td><td>manifold diffusion의 DSM 훈련 이론 확장임</td></tr>
<tr><td>336</td><td><a href='https://arxiv.org/abs/2612.02912'>What Predicts Forgetting in LoRA Fine-Tuning Across Optimizers</a></td><td>32</td><td>0</td><td>NLP</td><td>LoRA forgetting 예측 변수 분석임</td></tr>
<tr><td>337</td><td><a href='https://arxiv.org/abs/2612.03778'>Where Self-Hosted Fine-Tuning Overtakes Frontier In-Context Learning: A Measured Crossover on a Bounded Classification Task</a></td><td>32</td><td>0</td><td>NLP</td><td>self-hosted fine-tuning과 API 비용 교차점 측정임</td></tr>
<tr><td>338</td><td><a href='https://arxiv.org/abs/2612.04233'>An Empirical Comparison of Pretraining Objectives for EEG Foundation Models</a></td><td>32</td><td>0</td><td>LG</td><td>EEG foundation model 사전학습 목적 비교임</td></tr>
<tr><td>339</td><td><a href='https://arxiv.org/abs/2612.04257'>Crashtral: A Foundation Model for Full-Vehicle Crash Simulation</a></td><td>32</td><td>0</td><td>LG</td><td>차량 충돌 시뮬레이션 foundation model이며 응용 한정</td></tr>
<tr><td>340</td><td><a href='https://arxiv.org/abs/2612.02673'>DualBO: Diversity-Aware Candidate Generation and Semantics-Behavior Coupled Bayesian Optimization for Prompt Search</a></td><td>32</td><td>0</td><td>NLP</td><td>prompt 검색용 Bayesian optimization으로 incremental 개선 수준임</td></tr>
<tr><td>341</td><td><a href='https://arxiv.org/abs/2612.03229'>SHEMA: Learning to Listen with Temporal-Depth Prefixes for Frozen SpeechLLMs</a></td><td>32</td><td>0</td><td>Multimodal</td><td>frozen SpeechLLM 적응 기법으로 incremental임</td></tr>
<tr><td>342</td><td><a href='https://arxiv.org/abs/2612.03195'>Target-Entropy Direct Preference Optimization</a></td><td>32</td><td>0</td><td>NLP</td><td>DPO에 target entropy를 더한 변형으로 incremental임</td></tr>
<tr><td>343</td><td><a href='https://arxiv.org/abs/2612.03587'>Exploratory Decoding: Navigating Continuous Behavioral Spaces for Diverse Open-Ended LLM Generation</a></td><td>32</td><td>0</td><td>NLP</td><td>행동 공간 탐색으로 생성 다양성을 높이는 decoding 기법임</td></tr>
<tr><td>344</td><td><a href='https://arxiv.org/abs/2612.03322'>NavOCR: A Dataset Generator for Navigation-Relevant Text Detection in Mobile Robots</a></td><td>30</td><td>5</td><td>Navigation</td><td>navigation용 텍스트 검출 dataset generator임. 데이터셋 기여 위주임</td></tr>
<tr><td>345</td><td><a href='https://arxiv.org/abs/2612.03166'>State-Dependent Effects of Leg Linkage Mechanisms on Joint-Space Dynamics in Humanoid Robots</a></td><td>30</td><td>3</td><td>Robotics</td><td>휴머노이드 다리 linkage 동역학 분석임. 하드웨어 중심임</td></tr>
<tr><td>346</td><td><a href='https://arxiv.org/abs/2612.03962'>Occam&#x27;s Radar: Relaxed Spectral Point Clouds for Unified Radar Perception</a></td><td>30</td><td>2</td><td>CV</td><td>radar 스펙트럼 point cloud 표현 통일로 센서 특화 인식 연구임</td></tr>
<tr><td>347</td><td><a href='https://arxiv.org/abs/2612.03070'>What Limits Thermal Infrared Object Detection? A Controlled Study across Five Benchmarks</a></td><td>30</td><td>1</td><td>CV</td><td>열화상 검출의 통제 실험 연구임</td></tr>
<tr><td>348</td><td><a href='https://arxiv.org/abs/2612.03809'>Value Locality in Specialized Vision Transformers</a></td><td>30</td><td>1</td><td>CV</td><td>ViT value locality 분석으로 효율화 수준임</td></tr>
<tr><td>349</td><td><a href='https://arxiv.org/abs/2612.04146'>GazeAhead: Future Gaze Anticipation in Driving Scenes</a></td><td>30</td><td>1</td><td>CV</td><td>주행 중 미래 시선 예측으로 응용 한정임</td></tr>
<tr><td>350</td><td><a href='https://arxiv.org/abs/2612.04244'>Beyond Text Scripts: MMScript for Evidence-Grounded Video-to-Multimodal-Script Generation</a></td><td>30</td><td>1</td><td>Video</td><td>영상-멀티모달 스크립트 생성 task와 benchmark임</td></tr>
<tr><td>351</td><td><a href='https://arxiv.org/abs/2612.02462'>SympNO: Intrinsic structure-preserving symplectic neural operator for Hamiltonian PDEs</a></td><td>30</td><td>1</td><td>LG</td><td>Hamiltonian PDE symplectic neural operator임</td></tr>
<tr><td>352</td><td><a href='https://arxiv.org/abs/2612.02727'>A General Framework for Post-Hoc Predictive Distributions on Fixed Regression Models via Local Error Distributions</a></td><td>30</td><td>1</td><td>LG</td><td>회귀 post-hoc 예측 분포 방법임</td></tr>
<tr><td>353</td><td><a href='https://arxiv.org/abs/2612.03404'>TaskKernel-GNN: Adaptive Task-Kernel Graph Neural Networks for Scientific Dynamics</a></td><td>30</td><td>1</td><td>LG</td><td>과학 동역학용 GNN 변형이며 incremental임</td></tr>
<tr><td>354</td><td><a href='https://arxiv.org/abs/2612.02690'>MultiChartNet: Task-Aware Data Generation for Multi-Panel Chart Understanding</a></td><td>30</td><td>0</td><td>Multimodal</td><td>multi-panel chart 이해용 데이터 생성임. 데이터 중심이며 로봇 무관함</td></tr>
<tr><td>355</td><td><a href='https://arxiv.org/abs/2612.02791'>TePIC: Text-Driven Prototypes for Image Classification</a></td><td>30</td><td>0</td><td>CV</td><td>text 기반 prototype 설명 방법으로 explainability 소규모 개선임</td></tr>
<tr><td>356</td><td><a href='https://arxiv.org/abs/2612.02861'>A Physics-Grounded World Model of Brain Tissue: Rendering, Inverting and Intervening on Microstructure in MRI</a></td><td>30</td><td>0</td><td>World Model</td><td>MRI 조직 물리 모델을 world model이라 부르나 로보틱스와 무관함</td></tr>
<tr><td>357</td><td><a href='https://arxiv.org/abs/2612.02892'>AdaOPD: Mitigating Language-Style Gap in On-Policy Distillation for Medical VLM Post-Training</a></td><td>30</td><td>0</td><td>Multimodal</td><td>의료 VLM on-policy distillation 개선임</td></tr>
<tr><td>358</td><td><a href='https://arxiv.org/abs/2612.03124'>ChartAlign: Decoder-Free Visual Adaptation for Pictorial Chart Understanding in Large MLLMs</a></td><td>30</td><td>0</td><td>Multimodal</td><td>chart 이해용 시각 적응 기법임</td></tr>
<tr><td>359</td><td><a href='https://arxiv.org/abs/2612.03217'>Beyond Single Sentences: Composed Image Retrieval with Long-Form Modification Texts</a></td><td>30</td><td>0</td><td>Multimodal</td><td>긴 수정 문장 composed image retrieval dataset임</td></tr>
<tr><td>360</td><td><a href='https://arxiv.org/abs/2612.04084'>Beyond Pixel-wise Supervision: Local Structure Regularization for Semantic Segmentation</a></td><td>30</td><td>0</td><td>CV</td><td>segmentation 경계 local structure 정규화로 incremental함</td></tr>
<tr><td>361</td><td><a href='https://arxiv.org/abs/2612.03236'>Geometry-Screened Refit-Aware Compression of ReLU Networks</a></td><td>30</td><td>0</td><td>LG</td><td>ReLU 네트워크 width 압축 기법이며 robotics 연관 없음</td></tr>
<tr><td>362</td><td><a href='https://arxiv.org/abs/2612.03549'>The Hidden Adapter: Transductive Standardisation in Time Series Domain Adaptation</a></td><td>30</td><td>0</td><td>LG</td><td>시계열 domain adaptation에서 표준화 효과 분석임</td></tr>
<tr><td>363</td><td><a href='https://arxiv.org/abs/2612.03654'>Dynamic Subsidy Allocation with Budget-Feasible Stochastic Policies and Reliable Reinforcement Learning</a></td><td>30</td><td>0</td><td>RL</td><td>ride-hailing 보조금 배분 RL이며 응용 한정</td></tr>
<tr><td>364</td><td><a href='https://arxiv.org/abs/2612.03686'>TraffiCL: Regime-Aware Continual Learning for Traffic Forecasting</a></td><td>30</td><td>0</td><td>LG</td><td>교통 예측 continual learning이며 응용 한정</td></tr>
<tr><td>365</td><td><a href='https://arxiv.org/abs/2612.04021'>When Do Quadratic Last Layers Help?</a></td><td>30</td><td>0</td><td>LG</td><td>quadratic last layer 효과 비교 실험임</td></tr>
<tr><td>366</td><td><a href='https://arxiv.org/abs/2612.04218'>Preserving Regularity in Finite-Precision Transformer Approximation</a></td><td>30</td><td>0</td><td>LG</td><td>유한 정밀도 Transformer 근사 이론임</td></tr>
<tr><td>367</td><td><a href='https://arxiv.org/abs/2612.04281'>Free energy of single-layer neural networks: General bounds beyond convexity and an exact Gaussian-mixture formula</a></td><td>30</td><td>0</td><td>LG</td><td>단층 NN free entropy 상한 이론임</td></tr>
<tr><td>368</td><td><a href='https://arxiv.org/abs/2612.04313'>AeroPartBench: Error Dilution and Cancellation in the Evaluation of Neural Aerodynamics</a></td><td>30</td><td>0</td><td>LG</td><td>공력 예측 평가 지표 벤치마크임</td></tr>
<tr><td>369</td><td><a href='https://arxiv.org/abs/2612.02922'>Remember Me: Enhancing Long-term Character Persistence in LLM-Generated Stories using Knowledge Graphs</a></td><td>30</td><td>0</td><td>NLP</td><td>지식 그래프로 소설 캐릭터 일관성을 높이는 응용 연구임</td></tr>
<tr><td>370</td><td><a href='https://arxiv.org/abs/2612.03544'>One Token Flips the Verdict: Hypergraph Propagation and State Readout Dissociate in Selective Belief Revision</a></td><td>30</td><td>0</td><td>NLP</td><td>LM의 belief revision 분석 연구임</td></tr>
<tr><td>371</td><td><a href='https://arxiv.org/abs/2612.03780'>DISSENT: Breaking False Consensus in Multi-Agent Debate via Evidence-Grounded Adaptive Control</a></td><td>30</td><td>0</td><td>NLP</td><td>multi-agent debate 종료 제어 기법임</td></tr>
<tr><td>372</td><td><a href='https://arxiv.org/abs/2612.03912'>When Does Preference Optimization Transfer to Reasoning? A Preference-Signal Ablation on Llama-3.2-3B-Instruct</a></td><td>30</td><td>0</td><td>NLP</td><td>DPO가 추론으로 전이되는 조건을 보는 ablation 연구임</td></tr>
<tr><td>373</td><td><a href='https://arxiv.org/abs/2612.02543'>Answer-Only Accuracy Measures the Wrong Construct: An Anti-Guessing Verification-Gap Protocol for Trustworthy Olympiad-Math Evaluation</a></td><td>30</td><td>0</td><td>NLP</td><td>수학 평가에서 정답만 측정하는 한계를 지적한 평가 프로토콜임</td></tr>
<tr><td>374</td><td><a href='https://arxiv.org/abs/2612.02621'>Multimodal AI Detection In Two Words</a></td><td>30</td><td>0</td><td>Multimodal</td><td>멀티모달 AI 생성물 탐지 프레임워크임</td></tr>
<tr><td>375</td><td><a href='https://arxiv.org/abs/2612.03340'>Same Component, Different Role: Automatic Role-Aware Circuit Discovery</a></td><td>30</td><td>0</td><td>NLP</td><td>역할 인식 circuit discovery 해석 연구임</td></tr>
<tr><td>376</td><td><a href='https://arxiv.org/abs/2612.02803'>Design of a Uniform Twisted-String Actuator for Robotic Motion</a></td><td>28</td><td>3</td><td>Robotics</td><td>twisted-string actuator 설계임. 하드웨어 중심이며 학습 연관 없음</td></tr>
<tr><td>377</td><td><a href='https://arxiv.org/abs/2612.03399'>FFSeg: Freeze-and-Fuse for Remote Sensing Reasoning Segmentation</a></td><td>28</td><td>1</td><td>CV</td><td>원격탐사 reasoning segmentation임</td></tr>
<tr><td>378</td><td><a href='https://arxiv.org/abs/2612.04157'>PhysTan: Physical Reference Geometry for Training-Free Few-Shot Multimodal 3D Anomaly Detection</a></td><td>28</td><td>1</td><td>CV</td><td>few-shot 3D anomaly detection으로 산업 검사 중심임</td></tr>
<tr><td>379</td><td><a href='https://arxiv.org/abs/2612.02608'>A Comprehensive Benchmark for Evaluating Video Colorization and Color Propagation Methods</a></td><td>28</td><td>0</td><td>CV</td><td>영상 colorization 평가 benchmark로 incremental하고 로보틱스 무관함</td></tr>
<tr><td>380</td><td><a href='https://arxiv.org/abs/2612.03104'>VFOM-GS: Volumetric Fourier Opacity Maps for Relightable Gaussian Smoke Reconstruction</a></td><td>28</td><td>0</td><td>3D Vision</td><td>연기 재구성용 Gaussian 기법임</td></tr>
<tr><td>381</td><td><a href='https://arxiv.org/abs/2612.03142'>Beyond Image Stitching: A Novel Formulation of Image Stitching Based on Geometric and Photometric Consistency</a></td><td>28</td><td>0</td><td>CV</td><td>image stitching 새 formulation이나 로봇 무관함</td></tr>
<tr><td>382</td><td><a href='https://arxiv.org/abs/2612.03257'>HeteroMix: A Metadata-Conditioned Mixture-of-Experts Foundation Model for Heterogeneous Earth Observation</a></td><td>28</td><td>0</td><td>CV</td><td>지구 관측 MoE foundation model임</td></tr>
<tr><td>383</td><td><a href='https://arxiv.org/abs/2612.03295'>SARNet: Rethinking Correspondence Granularity for Cross-Domain Few-Shot Segmentation</a></td><td>28</td><td>0</td><td>CV</td><td>cross-domain few-shot segmentation 개선임</td></tr>
<tr><td>384</td><td><a href='https://arxiv.org/abs/2612.03302'>CtrlCIR: Condition-Controlled Composed Image Retrieval</a></td><td>28</td><td>0</td><td>Multimodal</td><td>조건 제어 composed image retrieval임</td></tr>
<tr><td>385</td><td><a href='https://arxiv.org/abs/2612.03308'>CHARM: Compressible Hilbert Order Autoregressive Model for Image Generation</a></td><td>28</td><td>0</td><td>Generative</td><td>Hilbert order 자기회귀 이미지 생성임</td></tr>
<tr><td>386</td><td><a href='https://arxiv.org/abs/2612.03423'>iPAD: Intrinsic Harmonization with Physically Anchored Diffusion for Realistic Image Compositing</a></td><td>28</td><td>0</td><td>Generative</td><td>물리 기반 이미지 compositing harmonization임</td></tr>
<tr><td>387</td><td><a href='https://arxiv.org/abs/2612.03468'>Cross-Domain Few-Shot Segmentation via Dual-level Distillation on SAM3</a></td><td>28</td><td>0</td><td>CV</td><td>SAM3 dual-level distillation CD-FSS임</td></tr>
<tr><td>388</td><td><a href='https://arxiv.org/abs/2612.03558'>Code-as-Agent: A Meta-Agent Automatically Evolving T2I Agents as Executable Programs</a></td><td>28</td><td>0</td><td>Generative</td><td>T2I agent 코드 진화임</td></tr>
<tr><td>389</td><td><a href='https://arxiv.org/abs/2612.03822'>Inverse VFX: Recovering Executable Effect Trees from Text and Video</a></td><td>28</td><td>0</td><td>CV</td><td>영상·텍스트에서 VFX effect tree 복원으로 로봇과 무관함</td></tr>
<tr><td>390</td><td><a href='https://arxiv.org/abs/2612.03939'>Within-Epoch Augmentation Schedules as a Search Space</a></td><td>28</td><td>0</td><td>LG</td><td>epoch 내 augmentation 스케줄 탐색으로 incremental함</td></tr>
<tr><td>391</td><td><a href='https://arxiv.org/abs/2612.03950'>CELESTE: Grounding Concept-Based Explanations in What the Classifier Sees</a></td><td>28</td><td>0</td><td>CV</td><td>개념 기반 설명 모델임</td></tr>
<tr><td>392</td><td><a href='https://arxiv.org/abs/2612.02714'>Learning to Solve Non-Potential Variational Inequalities with Amortized Extragradient</a></td><td>28</td><td>0</td><td>RL</td><td>non-potential variational inequality amortized 해법임</td></tr>
<tr><td>393</td><td><a href='https://arxiv.org/abs/2612.02848'>Order-Marginalized Scoring for Any-Order Autoregressive Models</a></td><td>28</td><td>0</td><td>LG</td><td>any-order autoregressive 점수화임</td></tr>
<tr><td>394</td><td><a href='https://arxiv.org/abs/2612.02926'>Optimistic Predicate Logic: Rethinking Multi-Objective Bayesian Optimization</a></td><td>28</td><td>0</td><td>LG</td><td>multi-objective BO 논리 표현임</td></tr>
<tr><td>395</td><td><a href='https://arxiv.org/abs/2612.03029'>Local Affine Quantization for KV Caches: From Shared Ranges to Prediction Error</a></td><td>28</td><td>0</td><td>NLP</td><td>KV cache 양자화 분석임</td></tr>
<tr><td>396</td><td><a href='https://arxiv.org/abs/2612.03349'>Physics-Guided Moment Estimation Adaptive Weighting Learning for Heterogeneous Field Reconstruction</a></td><td>28</td><td>0</td><td>LG</td><td>PINN 가중치 적응 방법이며 incremental임</td></tr>
<tr><td>397</td><td><a href='https://arxiv.org/abs/2612.03503'>E-WL: Sampling-Free Uncertain Graph Embeddings</a></td><td>28</td><td>0</td><td>LG</td><td>uncertain graph 임베딩 기법이며 robotics 무관</td></tr>
<tr><td>398</td><td><a href='https://arxiv.org/abs/2612.03658'>Adaptive Quantization in Generative Flow Networks for Probabilistic Sequential Prediction</a></td><td>28</td><td>0</td><td>LG</td><td>시계열 예측용 GFlowNet 양자화이며 incremental임</td></tr>
<tr><td>399</td><td><a href='https://arxiv.org/abs/2612.03728'>DP-CondFL: Differentially Private Client-Conditional Federated Learning for Heterogeneous Data</a></td><td>28</td><td>0</td><td>LG</td><td>differentially private federated learning 변형임</td></tr>
<tr><td>400</td><td><a href='https://arxiv.org/abs/2612.04178'>Stepwise Benchmarking on Real-World, Data-Scarce Groundwater Problems</a></td><td>28</td><td>0</td><td>LG</td><td>지하수 문제 단계적 벤치마킹임</td></tr>
<tr><td>401</td><td><a href='https://arxiv.org/abs/2612.04311'>Grab, Drop, Glue: Formalizing Deep Learning&#x27;s Data Flows</a></td><td>28</td><td>0</td><td>LG</td><td>딥러닝 데이터 흐름 형식화임</td></tr>
<tr><td>402</td><td><a href='https://arxiv.org/abs/2612.02935'>LLMs Probe, Experts Decide: Disagreement-Guided Taxonomy Refinement</a></td><td>28</td><td>0</td><td>NLP</td><td>annotation taxonomy 개선용 LLM 활용 연구임</td></tr>
<tr><td>403</td><td><a href='https://arxiv.org/abs/2612.03679'>LEAN: Lightweight Evidence Extraction for Advanced Context Compression through Goal-aligned Training</a></td><td>28</td><td>0</td><td>NLP</td><td>RAG 컨텍스트 압축 기법으로 incremental임</td></tr>
<tr><td>404</td><td><a href='https://arxiv.org/abs/2612.04036'>Pessimistic Process Supervision for Medical Reasoning</a></td><td>28</td><td>0</td><td>NLP</td><td>의료 추론용 process reward model로 로봇과 무관함</td></tr>
<tr><td>405</td><td><a href='https://arxiv.org/abs/2612.02900'>Layer duplication and redundancy in Bielik models on Polish benchmarks: 4.5B, 7B and 11B</a></td><td>28</td><td>0</td><td>NLP</td><td>폴란드어 모델 layer 복제 분석임</td></tr>
<tr><td>406</td><td><a href='https://arxiv.org/abs/2612.03203'>On Tool Use and Selection Under Ambiguity</a></td><td>28</td><td>0</td><td>NLP</td><td>모호한 tool 사용·선택 분석임</td></tr>
<tr><td>407</td><td><a href='https://arxiv.org/abs/2612.03366'>RACE: Rule-evolving Agentic Context Engineering</a></td><td>28</td><td>0</td><td>NLP</td><td>rule 진화 기반 agent context 엔지니어링임</td></tr>
<tr><td>408</td><td><a href='https://arxiv.org/abs/2612.03651'>AutoCache: Agentic Search for LLM Prefix Cache Compression</a></td><td>28</td><td>0</td><td>LG</td><td>prefix cache 압축 agentic 탐색임</td></tr>
<tr><td>409</td><td><a href='https://arxiv.org/abs/2612.03861'>From Pre-Attentive Pop-Out to Diagnostic Meaning: How CNNs and Vision Transformers Use Color from Early to Deep Layers</a></td><td>27</td><td>0</td><td>CV</td><td>CNN/ViT 색 정보 사용 분석임</td></tr>
<tr><td>410</td><td><a href='https://arxiv.org/abs/2612.02679'>Identifiability of LLaMA-style decoders</a></td><td>27</td><td>0</td><td>LG</td><td>LLaMA 디코더 identifiability 증명임</td></tr>
<tr><td>411</td><td><a href='https://arxiv.org/abs/2612.02938'>PolicyPolish: LLM-Guided Weight Editing of Reinforcement Learning Policies for Dynamic RMSA in Elastic Optical Networks</a></td><td>27</td><td>0</td><td>RL</td><td>광네트워크 RL policy의 LLM weight editing임</td></tr>
<tr><td>412</td><td><a href='https://arxiv.org/abs/2612.03021'>Multi-Signal Internal-State Online Quality Monitoring for LLM Serving</a></td><td>27</td><td>0</td><td>NLP</td><td>LLM serving 품질 모니터링 probe임</td></tr>
<tr><td>413</td><td><a href='https://arxiv.org/abs/2612.03068'>Strong EEG Decoding without EEG-Specific Pretraining: A Simple Reversible Interface for Vision Backbones</a></td><td>27</td><td>0</td><td>LG</td><td>EEG 디코딩 vision backbone 활용임</td></tr>
<tr><td>414</td><td><a href='https://arxiv.org/abs/2612.03113'>Iterative Physics-Informed Corrections for PDE Solving</a></td><td>27</td><td>0</td><td>LG</td><td>PDE 반복 physics-informed 보정임</td></tr>
<tr><td>415</td><td><a href='https://arxiv.org/abs/2612.03183'>Critical Sequence Length: A Note on How Document Structure Bounds Gradient-Noise Reduction</a></td><td>27</td><td>0</td><td>LG</td><td>LLM 사전학습 gradient noise 노트임</td></tr>
<tr><td>416</td><td><a href='https://arxiv.org/abs/2612.03532'>CoMambaAD: Expanded Convolutional State Space Duality for Multiscale Time Series Anomaly Detection</a></td><td>26</td><td>0</td><td>LG</td><td>시계열 이상 탐지 아키텍처 변형이며 incremental임</td></tr>
<tr><td>417</td><td><a href='https://arxiv.org/abs/2612.03631'>Flow Matching-Based Surrogate Model for Solar-Perturbed Lunar Flyby Tours</a></td><td>26</td><td>0</td><td>LG</td><td>달 flyby 투어용 flow matching surrogate이며 응용 한정</td></tr>
<tr><td>418</td><td><a href='https://arxiv.org/abs/2612.02469'>How would you like intelligence in your robots? Interdisciplinary perspectives on intelligent machines - Proceedings</a></td><td>25</td><td>5</td><td>Embodied AI</td><td>로봇 지능 정의를 논하는 workshop 소개문이며 기술 기여 없음</td></tr>
<tr><td>419</td><td><a href='https://arxiv.org/abs/2612.03211'>Amplifying Work Capacity in Bending and Twisting Soft Fabric Actuators via McKibben-Type Braiding</a></td><td>25</td><td>3</td><td>Robotics</td><td>fabric actuator에 McKibben braid를 적용함. 하드웨어 소재 연구임</td></tr>
<tr><td>420</td><td><a href='https://arxiv.org/abs/2612.02950'>A Label-Free Rule for Choosing Between Fixed, Shaped, and Adaptive Pseudo-Anomaly Sampling in 3D Anomaly Detection</a></td><td>25</td><td>1</td><td>3D Vision</td><td>3D anomaly detection의 pseudo-anomaly sampling 선택 규칙임</td></tr>
<tr><td>421</td><td><a href='https://arxiv.org/abs/2612.04187'>VoxPivot: Interference-Aware Camera Selection for Target Speech Extraction</a></td><td>25</td><td>1</td><td>CV</td><td>음성 분리를 위한 카메라 선택으로 응용 한정임</td></tr>
<tr><td>422</td><td><a href='https://arxiv.org/abs/2612.02590'>Weighing the World: How Physical Systems Can Hold Knowledge and Know</a></td><td>25</td><td>1</td><td>LG</td><td>물리 시스템의 지식 개념을 다룬 철학적 이론임</td></tr>
<tr><td>423</td><td><a href='https://arxiv.org/abs/2612.02810'>Track-It: An Open-Source Toolkit for Synchronized Multimodal Data Collection, Annotation, and Face Anonymization</a></td><td>25</td><td>1</td><td>CV</td><td>HAR 데이터 수집 툴킷임</td></tr>
<tr><td>424</td><td><a href='https://arxiv.org/abs/2612.02849'>DUET: A Dual Horizon Pipeline for Uncertainty-Aware Tumor Segmentation</a></td><td>25</td><td>0</td><td>CV</td><td>병리 종양 segmentation의 OOD 검출 pipeline 응용임</td></tr>
<tr><td>425</td><td><a href='https://arxiv.org/abs/2612.03107'>OpenAnimals: On the Transferability of Visual Re-Identification from Humans to Animals</a></td><td>25</td><td>0</td><td>CV</td><td>동물 Re-ID transferability 연구임</td></tr>
<tr><td>426</td><td><a href='https://arxiv.org/abs/2612.03254'>WD-Mamba: A W-Mamba Diffusion Model for Enhancing Image Synthesis</a></td><td>25</td><td>0</td><td>Generative</td><td>Mamba diffusion 이미지 합성 개선임</td></tr>
<tr><td>427</td><td><a href='https://arxiv.org/abs/2612.03378'>SARFACT: Benchmarking Task Answers and Visual Evidence for SAR Vision-Language Understanding</a></td><td>25</td><td>0</td><td>Multimodal</td><td>SAR VLM benchmark임</td></tr>
<tr><td>428</td><td><a href='https://arxiv.org/abs/2612.03464'>Radio2Map: Reading 3D Cities from Sparse Radio Measurements with an Image Editor</a></td><td>25</td><td>0</td><td>3D Vision</td><td>전파 측정으로 도시 3D 매핑함</td></tr>
<tr><td>429</td><td><a href='https://arxiv.org/abs/2612.03474'>GLOSS-Relight: Geometry-Anchored Lighting Conditioning for One-Step Video Relighting with Source-Guided Temporal Stabilization</a></td><td>25</td><td>0</td><td>Video</td><td>비디오 relighting 기법임</td></tr>
<tr><td>430</td><td><a href='https://arxiv.org/abs/2612.03873'>GeoSeek: Are We Ready for Planetary-Scale Earth Observation?</a></td><td>25</td><td>0</td><td>CV</td><td>지구관측 대규모 검색 benchmark임</td></tr>
<tr><td>431</td><td><a href='https://arxiv.org/abs/2612.02466'>Dissociating word retrieval from semantic control in lesioned language models</a></td><td>25</td><td>0</td><td>NLP</td><td>손상된 언어모델로 실어증 구분을 모사하는 인지과학 성격 연구로 로봇과 무관함</td></tr>
<tr><td>432</td><td><a href='https://arxiv.org/abs/2612.03171'>UI-Redline-bench: A Benchmark for Web UI Code Modification based on Redline Instructions</a></td><td>25</td><td>0</td><td>Multimodal</td><td>웹 UI 수정 benchmark로 로봇과 무관함</td></tr>
<tr><td>433</td><td><a href='https://arxiv.org/abs/2612.03321'>Coupled Activation Flow and Submodular Path Selection for Context-Bounded Knowledge Graph Question Answering</a></td><td>25</td><td>0</td><td>NLP</td><td>KG QA용 컨텍스트 제한 경로 선택 기법임</td></tr>
<tr><td>434</td><td><a href='https://arxiv.org/abs/2612.03605'>Where Language Lives: Investigating Code-Switching Across Modalities in Small Vision-Language Models</a></td><td>25</td><td>0</td><td>Multimodal</td><td>소형 VLM의 code-switching 분석임</td></tr>
<tr><td>435</td><td><a href='https://arxiv.org/abs/2612.03867'>EGAL: Evidence-Grounded Multi-Agent Adversarial Learning at Inference Time for Research Ideation</a></td><td>25</td><td>0</td><td>NLP</td><td>연구 아이디어 생성용 multi-agent 학습 프레임워크임</td></tr>
<tr><td>436</td><td><a href='https://arxiv.org/abs/2612.04123'>Variable-size Discovery and Representation of Atomic Propositions</a></td><td>25</td><td>0</td><td>NLP</td><td>문장 의미를 가변 크기 명제 표현으로 다루는 연구임</td></tr>
<tr><td>437</td><td><a href='https://arxiv.org/abs/2612.02533'>A possible path towards intelligence</a></td><td>25</td><td>0</td><td>LG</td><td>임계 신경망 지능 가설로 실험 근거가 약한 개념적 논의임</td></tr>
<tr><td>438</td><td><a href='https://arxiv.org/abs/2612.02704'>Detecting Abliteration as a Projection of the Base Weights</a></td><td>25</td><td>0</td><td>NLP</td><td>abliteration 탐지 기법임</td></tr>
<tr><td>439</td><td><a href='https://arxiv.org/abs/2612.02770'>EvidenceTree: An Auditable Confirmation Harness for Adaptive Scientific Agents</a></td><td>25</td><td>0</td><td>LG</td><td>과학 에이전트 가설 검증 하네스임</td></tr>
<tr><td>440</td><td><a href='https://arxiv.org/abs/2612.02822'>Teacher Replay: Effective and Verifiable Auditing of Prompt Use in Distilled Language Models</a></td><td>25</td><td>0</td><td>NLP</td><td>증류 모델 prompt 사용 감사 기법임</td></tr>
<tr><td>441</td><td><a href='https://arxiv.org/abs/2612.02844'>Guardrailing in Context: How Agentic Behavior with Policy Design Protects Users in Context</a></td><td>25</td><td>0</td><td>NLP</td><td>정책 설계 기반 에이전트 가드레일 연구임</td></tr>
<tr><td>442</td><td><a href='https://arxiv.org/abs/2612.02919'>Actions Without Reasons: Filling the Reasoning Gap in a Large-Scale Public Dataset of Real Coding-Agent Trajectories</a></td><td>25</td><td>0</td><td>NLP</td><td>코딩 에이전트 trajectory의 추론 공백 보완임</td></tr>
<tr><td>443</td><td><a href='https://arxiv.org/abs/2612.03059'>LLM-Assisted Exploration of Equally Good Concept Bottleneck Models</a></td><td>25</td><td>0</td><td>LG</td><td>concept bottleneck model 탐색에 LLM을 쓰는 연구임</td></tr>
<tr><td>444</td><td><a href='https://arxiv.org/abs/2612.03181'>$ρ$-bench: Evaluating Goal-Directed Initiative in Role-Based Agents</a></td><td>25</td><td>0</td><td>NLP</td><td>역할 기반 에이전트 주도성 benchmark임</td></tr>
<tr><td>445</td><td><a href='https://arxiv.org/abs/2612.03221'>AutoModelX: Long-Horizon AutoResearch for Industrial Machine Learning</a></td><td>25</td><td>0</td><td>LG</td><td>산업 ML AutoResearch 프레임워크임</td></tr>
<tr><td>446</td><td><a href='https://arxiv.org/abs/2612.03298'>ReMAS: Cross-Scenario Reusable Workflow Design for Multi-Agent Systems</a></td><td>25</td><td>0</td><td>NLP</td><td>재사용 가능 multi-agent 워크플로 설계임</td></tr>
<tr><td>447</td><td><a href='https://arxiv.org/abs/2612.03381'>ReproBoundary: How Reliably Can Coding Agents Reproduce AI Research Papers?</a></td><td>25</td><td>0</td><td>NLP</td><td>논문 재현 coding agent benchmark임</td></tr>
<tr><td>448</td><td><a href='https://arxiv.org/abs/2612.03569'>Ad hoc proof automation via Monte Carlo tree search</a></td><td>25</td><td>0</td><td>LG</td><td>MCTS 기반 증명 자동화임</td></tr>
<tr><td>449</td><td><a href='https://arxiv.org/abs/2612.03821'>Whose Risk Is It? Session-Level Risk Control for Selective Answering When Users Rephrase After a Refusal</a></td><td>25</td><td>0</td><td>NLP</td><td>거절 후 재질문에 대한 risk control임</td></tr>
<tr><td>450</td><td><a href='https://arxiv.org/abs/2612.03862'>Evidence and Trends in AI Monitorability</a></td><td>25</td><td>0</td><td>LG</td><td>AI monitorability 동향 정리임</td></tr>
<tr><td>451</td><td><a href='https://arxiv.org/abs/2612.04113'>Reward Optimization Favors Undetected Violations and Motivated Reasoning</a></td><td>25</td><td>0</td><td>NLP</td><td>보상 최적화와 미탐지 위반 관계 분석임</td></tr>
<tr><td>452</td><td><a href='https://arxiv.org/abs/2612.04217'>Shell or Screen? Benchmarking Personal Assistant Agents on a Computer in Use</a></td><td>25</td><td>0</td><td>NLP</td><td>개인 비서 agent benchmark임</td></tr>
<tr><td>453</td><td><a href='https://arxiv.org/abs/2612.04274'>What Survives Preregistered Testing in Multi-Agent Handoffs?</a></td><td>25</td><td>0</td><td>NLP</td><td>multi-agent handoff 제약 위반 연구임</td></tr>
<tr><td>454</td><td><a href='https://arxiv.org/abs/2612.03718'>TRACE: Towards Scalable Tray-Level Insect Digitisation</a></td><td>24</td><td>1</td><td>3D Vision</td><td>곤충 표본 트레이 3D 재구성 파이프라인으로 로봇과 거리 멂</td></tr>
<tr><td>455</td><td><a href='https://arxiv.org/abs/2612.03846'>G2AN: Wasserstein generative adversarial networks with multi-conditional classification for gait signals in extreme data scarcity</a></td><td>24</td><td>0</td><td>LG</td><td>보행 신호 WGAN 데이터 증강이며 incremental임</td></tr>
<tr><td>456</td><td><a href='https://arxiv.org/abs/2612.04258'>Superlog Photon 1.0: Matching Frontier LLM Accuracy in Log Anomaly Detection at 65,000x Lower Latency on CPU</a></td><td>24</td><td>0</td><td>NLP</td><td>로그 이상 탐지 모델 효율 주장이며 범위 밖임</td></tr>
<tr><td>457</td><td><a href='https://arxiv.org/abs/2612.03997'>De-Bypassing Inverse Dynamics for Transfemoral Amputee Gait Prediction: A Pilot Study</a></td><td>22</td><td>2</td><td>Biomechanics</td><td>의족 gait 역동역학 pilot study임. 범위 밖임</td></tr>
<tr><td>458</td><td><a href='https://arxiv.org/abs/2612.03462'>SynthForest: A Multi-Task Synthetic Dataset for Real-World Forest Vision</a></td><td>22</td><td>1</td><td>CV</td><td>숲 합성 dataset임</td></tr>
<tr><td>459</td><td><a href='https://arxiv.org/abs/2612.03833'>Beyond Phase Recognition: Hierarchy-Aware Surgical Process Model Recognition</a></td><td>22</td><td>1</td><td>CV</td><td>수술 과정 계층 인식으로 의료 도메인임</td></tr>
<tr><td>460</td><td><a href='https://arxiv.org/abs/2612.02959'>MCSP: Incorporating multi-view coherence and shape priors in diffusion models for tooth generation</a></td><td>22</td><td>0</td><td>3D Vision</td><td>치아 생성용 diffusion 응용임</td></tr>
<tr><td>461</td><td><a href='https://arxiv.org/abs/2612.03071'>SelectIAD: An Expert-Inspired Agent for Task-Adaptive Model Selection in Industrial Anomaly Detection</a></td><td>22</td><td>0</td><td>CV</td><td>산업 이상 탐지용 모델 선택 agent임</td></tr>
<tr><td>462</td><td><a href='https://arxiv.org/abs/2612.03160'>PRESS-AD: PCA Residuals for Encoder Supervision and Scoring in Few-Shot Industrial Anomaly Detection</a></td><td>22</td><td>0</td><td>CV</td><td>few-shot 산업 이상 탐지 PCA 기법임</td></tr>
<tr><td>463</td><td><a href='https://arxiv.org/abs/2612.03177'>SmartX: an open vision-language foundation model for real-world multi-anatomy X-ray interpretation</a></td><td>22</td><td>0</td><td>Multimodal</td><td>X-ray 의료 VLM임</td></tr>
<tr><td>464</td><td><a href='https://arxiv.org/abs/2612.03219'>KFCAvatar: Training-Free Keyframe Control for Talking Avatar Generation</a></td><td>22</td><td>0</td><td>Video</td><td>talking avatar keyframe 제어 기법임</td></tr>
<tr><td>465</td><td><a href='https://arxiv.org/abs/2612.03220'>FastDIRE: Accelerating Diffusion-Generated Image Detection with Multi-Level Reconstruction Errors</a></td><td>22</td><td>0</td><td>CV</td><td>생성 이미지 검출 가속임</td></tr>
<tr><td>466</td><td><a href='https://arxiv.org/abs/2612.03326'>Towards Compression-Aware Image Fusion</a></td><td>22</td><td>0</td><td>CV</td><td>압축 인지 image fusion임</td></tr>
<tr><td>467</td><td><a href='https://arxiv.org/abs/2612.03507'>MoBack: End-to-End Video Background Replacement with Versatile Guidance</a></td><td>22</td><td>0</td><td>Video</td><td>비디오 배경 교체임</td></tr>
<tr><td>468</td><td><a href='https://arxiv.org/abs/2612.03538'>SciOVS: Benchmarking Open-Vocabulary Segmentation for Scientific Applications in Earth Observation</a></td><td>22</td><td>0</td><td>CV</td><td>지구 관측 OVS benchmark임</td></tr>
<tr><td>469</td><td><a href='https://arxiv.org/abs/2612.03568'>Leveraging Ecological Context in Biological Foundation Models at Scale</a></td><td>22</td><td>0</td><td>CV</td><td>생태 context foundation model임</td></tr>
<tr><td>470</td><td><a href='https://arxiv.org/abs/2612.03678'>HealthRouter: Routing Each Image to the Right Collection of Expert Models</a></td><td>22</td><td>0</td><td>CV</td><td>의료 영상 expert 라우팅임</td></tr>
<tr><td>471</td><td><a href='https://arxiv.org/abs/2612.03783'>MELD: Efficient Semantic-Aware Multi-Exposure Fusion via Large-Model Distillation</a></td><td>22</td><td>0</td><td>CV</td><td>multi-exposure fusion 증류로 incremental함</td></tr>
<tr><td>472</td><td><a href='https://arxiv.org/abs/2612.03816'>Few-Shot Visual Species Recognition with Synthesized Species Images</a></td><td>22</td><td>0</td><td>CV</td><td>생물종 few-shot 인식용 합성 이미지 증강임</td></tr>
<tr><td>473</td><td><a href='https://arxiv.org/abs/2612.03899'>BRepFacetGen: Reverse Engineering B-Reps By Generative Face Segmentation</a></td><td>22</td><td>0</td><td>3D Vision</td><td>CAD B-Rep 생성으로 로봇과 무관함</td></tr>
<tr><td>474</td><td><a href='https://arxiv.org/abs/2612.03497'>Escaping Local Minima in T-Count Post-Optimization: Full-Signature TODD Nullspace Walks and Anchored Reed-Muller 4-Cube Search</a></td><td>22</td><td>0</td><td>LG</td><td>양자 회로 T-count 최적화이며 범위 밖임</td></tr>
<tr><td>475</td><td><a href='https://arxiv.org/abs/2612.03995'>Graph-Regularized Cardinality-Constrained Orthogonal Semi-NMF for Clustering via Hard Thresholding and Retraction</a></td><td>22</td><td>0</td><td>LG</td><td>graph-regularized semi-NMF 클러스터링이며 incremental임</td></tr>
<tr><td>476</td><td><a href='https://arxiv.org/abs/2612.02832'>LIM-Fuse: Automatic Lexical Hate Speech Detection through Anchor Identification and Multi-Source Fusion</a></td><td>22</td><td>0</td><td>NLP</td><td>혐오 표현 탐지 융합 기법으로 incremental임</td></tr>
<tr><td>477</td><td><a href='https://arxiv.org/abs/2612.03227'>VALIGN: A Corpus-to-Behavior Framework for Predicting Multilingual LLM Value Responses</a></td><td>22</td><td>0</td><td>NLP</td><td>LLM 가치 응답 예측용 코퍼스 분석 프레임워크임</td></tr>
<tr><td>478</td><td><a href='https://arxiv.org/abs/2612.03359'>RLEF: Reinforcement Learning from Ecosystem Feedback for LLM-Powered Industrial Retrieval</a></td><td>22</td><td>0</td><td>LG</td><td>산업 추천 검색용 RL 응용으로 로봇과 무관함</td></tr>
<tr><td>479</td><td><a href='https://arxiv.org/abs/2612.02743'>HELIOS: Generative Multi-modal Imputation Preserves Turbulent Instability Signatures in Fusion Plasmas</a></td><td>22</td><td>0</td><td>LG</td><td>핵융합 플라즈마 진단 결측 보간임</td></tr>
<tr><td>480</td><td><a href='https://arxiv.org/abs/2612.03187'>Federated LLM Personalization: from Fine-Tuning to Non-Parametric Agent Adaptation</a></td><td>22</td><td>0</td><td>NLP</td><td>연합 LLM 개인화임</td></tr>
<tr><td>481</td><td><a href='https://arxiv.org/abs/2612.02831'>3D reconstruction and phenotyping of plants in field conditions using drone-based and 360-degree panoramic imaging</a></td><td>20</td><td>1</td><td>3D Vision</td><td>식물 phenotyping용 3D 재구성 평가임. 농업 응용함</td></tr>
<tr><td>482</td><td><a href='https://arxiv.org/abs/2612.03656'>MedInstructBench: Vision-Audio-Language Benchmark Towards Procedural Step Segmentation and Captioning in Medical Instructional Videos</a></td><td>20</td><td>1</td><td>Video</td><td>의료 교육 영상 benchmark임</td></tr>
<tr><td>483</td><td><a href='https://arxiv.org/abs/2612.02694'>Deep Learning-Based Quantification of Visible Glass Beads in Pavement Markings</a></td><td>20</td><td>0</td><td>CV</td><td>도로 표지 glass bead 정량화 응용 연구임</td></tr>
<tr><td>484</td><td><a href='https://arxiv.org/abs/2612.03512'>The Montage Risk: Probing Emergent Semantic Harms in Text-to-Video Generation</a></td><td>20</td><td>0</td><td>Video</td><td>T2V 의미 유해성 분석임</td></tr>
<tr><td>485</td><td><a href='https://arxiv.org/abs/2612.03723'>Human-centric Content-based Image Retrieval for the Visual Arts</a></td><td>20</td><td>0</td><td>CV</td><td>미술 이미지 검색으로 로봇과 무관함</td></tr>
<tr><td>486</td><td><a href='https://arxiv.org/abs/2612.03819'>Data-Usage Protocols in Industrial Anomaly Detection: A Critical Review of Comparison Boundaries and Deployment Requirements</a></td><td>20</td><td>0</td><td>CV</td><td>산업 이상 탐지 프로토콜 리뷰임</td></tr>
<tr><td>487</td><td><a href='https://arxiv.org/abs/2612.03848'>The Change You Want To Talk About: Spatial and narrative Change Detection in Earth Observation with a single VLM architecture</a></td><td>20</td><td>0</td><td>Multimodal</td><td>원격탐사 change detection VLM임</td></tr>
<tr><td>488</td><td><a href='https://arxiv.org/abs/2612.04102'>Closer from Afar: Tackling Texture Smearing in Realistic Portrait Restoration</a></td><td>20</td><td>0</td><td>CV</td><td>얼굴 복원 texture smearing 개선임</td></tr>
<tr><td>489</td><td><a href='https://arxiv.org/abs/2612.02739'>Automated Machine Learning for Time-Series Early Warning Systems: Separating Signal from Mirage Alarms</a></td><td>20</td><td>0</td><td>LG</td><td>시계열 조기경보 AutoML임</td></tr>
<tr><td>490</td><td><a href='https://arxiv.org/abs/2612.02840'>Learning interpretable Schur forms of recurrent weight matrices</a></td><td>20</td><td>0</td><td>LG</td><td>RNN Schur form 해석임</td></tr>
<tr><td>491</td><td><a href='https://arxiv.org/abs/2612.03000'>TorchTangents: An Accessible Bridge for Architecture-Preconditioned Optimizers</a></td><td>20</td><td>0</td><td>LG</td><td>architecture 전처리 optimizer 도구임</td></tr>
<tr><td>492</td><td><a href='https://arxiv.org/abs/2612.03135'>Predicting falls and near falls with wearable IMU and ECG in parkinson</a></td><td>20</td><td>0</td><td>LG</td><td>파킨슨 낙상 예측 웨어러블임</td></tr>
<tr><td>493</td><td><a href='https://arxiv.org/abs/2612.03570'>Loss Landscape Analysis library version 1.3: embedding distribution analysis metrics</a></td><td>20</td><td>0</td><td>LG</td><td>loss landscape 분석 라이브러리 버전 업데이트임</td></tr>
<tr><td>494</td><td><a href='https://arxiv.org/abs/2612.04033'>A Federated, Segmentation-First Pipeline for Predicting Response to Neoadjuvant Chemotherapy in Breast Cancer Across Spanish Hospitals</a></td><td>20</td><td>0</td><td>CV</td><td>유방 MRI federated 파이프라인이며 의료 응용임</td></tr>
<tr><td>495</td><td><a href='https://arxiv.org/abs/2612.04273'>PRiCE: A Two-Expert Hybrid Model for Outage Forecasting over Sensor Networks</a></td><td>20</td><td>0</td><td>LG</td><td>정전 예측 hybrid 모델이며 응용 한정</td></tr>
<tr><td>496</td><td><a href='https://arxiv.org/abs/2612.04348'>Double Conditioning Architecture: A Hybrid Neural Approach for Refining Multi-Horizon Demand Forecasts</a></td><td>20</td><td>0</td><td>LG</td><td>수요 예측 보정 아키텍처이며 응용 한정</td></tr>
<tr><td>497</td><td><a href='https://arxiv.org/abs/2612.02824'>Coh-Metrix for German: Development, Validation, and Cross-Linguistic Evaluation of a Multilevel Text Analysis Resource</a></td><td>20</td><td>0</td><td>NLP</td><td>독일어 Coh-Metrix 자원 구축으로 로봇과 무관함</td></tr>
<tr><td>498</td><td><a href='https://arxiv.org/abs/2612.02471'>Language Models Under False Lean 4 Reports: Initial Decisions and Final Proofs</a></td><td>20</td><td>0</td><td>NLP</td><td>Lean 4 허위 보고에 대한 LM 반응 분석임</td></tr>
<tr><td>499</td><td><a href='https://arxiv.org/abs/2612.02965'>Neuro-Symbolic Verification and Refinement for LLM-Based Optimisation Modelling</a></td><td>20</td><td>0</td><td>NLP</td><td>최적화 모델링용 neuro-symbolic 검증임</td></tr>
<tr><td>500</td><td><a href='https://arxiv.org/abs/2612.03487'>Normative Learning with Mechanical Conscience against Emergent Risk in Distributed Collaborative Intelligence</a></td><td>20</td><td>0</td><td>LG</td><td>분산 협업 지능 창발 위험 개념 논의임</td></tr>
<tr><td>501</td><td><a href='https://arxiv.org/abs/2612.04148'>CrossIRT: From Fragmented Agent Leaderboards to Transferable Process Signals</a></td><td>20</td><td>0</td><td>NLP</td><td>agent 리더보드 IRT 측정임</td></tr>
<tr><td>502</td><td><a href='https://arxiv.org/abs/2612.02957'>VoxLQ: Longitudinal Brain MRI Interpolation with Actual Follow-Up Intervals and Native 3D Quadratic Deformation</a></td><td>18</td><td>0</td><td>CV</td><td>longitudinal brain MRI 보간 응용임</td></tr>
<tr><td>503</td><td><a href='https://arxiv.org/abs/2612.03313'>Lightweight 3D Medical Segmentation via Frequency Inductive Biases</a></td><td>18</td><td>0</td><td>CV</td><td>경량 3D 의료 segmentation임</td></tr>
<tr><td>504</td><td><a href='https://arxiv.org/abs/2612.03810'>TWICE: Traceable Watermarking and Image Cloaking against Generative Editing</a></td><td>18</td><td>0</td><td>CV</td><td>생성 편집 방어용 watermark로 로봇과 무관함</td></tr>
<tr><td>505</td><td><a href='https://arxiv.org/abs/2612.03974'>Bias Before Pixels: A Surrogate Framework for Auditing Demographic Bias in Text-to-Image Models</a></td><td>18</td><td>0</td><td>Generative</td><td>T2I 인구통계 편향 감사로 로봇과 무관함</td></tr>
<tr><td>506</td><td><a href='https://arxiv.org/abs/2612.02622'>Accelerating Complex-valued Uncertainty Estimation via Sparsity Exploration and Exploitation</a></td><td>18</td><td>0</td><td>LG</td><td>MRF 복소수 불확실성 가속임</td></tr>
<tr><td>507</td><td><a href='https://arxiv.org/abs/2612.02783'>Sheaf Dictionary Learning for Heterogeneous Network Signals</a></td><td>18</td><td>0</td><td>LG</td><td>sheaf dictionary 학습임</td></tr>
<tr><td>508</td><td><a href='https://arxiv.org/abs/2612.03947'>VolSDEFactor: Learning Symbolic Factors for Stochastic Volatility Forecasting</a></td><td>18</td><td>0</td><td>LG</td><td>금융 변동성 factor 학습이며 범위 밖임</td></tr>
<tr><td>509</td><td><a href='https://arxiv.org/abs/2612.03979'>Financial News and Next-Day Equity Returns: A Controlled Study of Text Representations, Automatic News Selection, and LLM Forecasts</a></td><td>18</td><td>0</td><td>NLP</td><td>금융 뉴스와 수익률 연구이며 범위 밖임</td></tr>
<tr><td>510</td><td><a href='https://arxiv.org/abs/2612.04070'>Starling: Real-Time Venue Crowd Forecasting from Weekly Patterns and Live Readings</a></td><td>18</td><td>0</td><td>LG</td><td>공연장 혼잡도 예측 앱이며 범위 밖임</td></tr>
<tr><td>511</td><td><a href='https://arxiv.org/abs/2612.04245'>Machine Learning-Based Prediction of MaaS Availabilities for Sustainable, Intermodal Mobility</a></td><td>18</td><td>0</td><td>LG</td><td>MaaS 가용성 예측이며 범위 밖임</td></tr>
<tr><td>512</td><td><a href='https://arxiv.org/abs/2612.04292'>Cost-Dependent Decision Thresholds for Blocking Suspicious Transactions with Machine Learning</a></td><td>18</td><td>0</td><td>LG</td><td>사기 거래 차단 임계값이며 범위 밖임</td></tr>
<tr><td>513</td><td><a href='https://arxiv.org/abs/2612.03623'>Web-to-Table: A Comparison of RAG Pipelines for Web-based Table Completion</a></td><td>18</td><td>0</td><td>NLP</td><td>웹 테이블 완성용 RAG 비교 연구임</td></tr>
<tr><td>514</td><td><a href='https://arxiv.org/abs/2612.04322'>What the Judge Sees Decides What It Measures: Checking Training Labels with LLM Judges on Verifiable Financial QA</a></td><td>18</td><td>0</td><td>NLP</td><td>금융 QA 라벨 검증용 LLM judge 분석임</td></tr>
<tr><td>515</td><td><a href='https://arxiv.org/abs/2612.03065'>AscendInfraBench: Benchmarking Coding Agents for Full-Lifecycle LLM Infrastructure Engineering on Ascend NPUs</a></td><td>18</td><td>0</td><td>NLP</td><td>NPU 인프라 엔지니어링 coding agent benchmark임</td></tr>
<tr><td>516</td><td><a href='https://arxiv.org/abs/2612.03128'>Dual Deconvolution Filtering-aided Waveform Segmentation for Quantitative Fault Diagnosis</a></td><td>15</td><td>1</td><td>LG</td><td>베어링 고장 진단 신호처리임</td></tr>
<tr><td>517</td><td><a href='https://arxiv.org/abs/2612.02748'>Chest X-ray Triage with Attention-Augmented DenseNet-121: Separating Ranking Gains from Operating-Point Shifts</a></td><td>15</td><td>0</td><td>CV</td><td>흉부 X-ray triage 응용 연구로 incremental함</td></tr>
<tr><td>518</td><td><a href='https://arxiv.org/abs/2612.03083'>Domain-Adapted Stable Diffusion for Mask-Guided Residential Landscape Inpainting: A Small-Data Case Study</a></td><td>15</td><td>0</td><td>Generative</td><td>정원 inpainting용 small-data 사례 연구임</td></tr>
<tr><td>519</td><td><a href='https://arxiv.org/abs/2612.03383'>D$^2$RO: Local-Global Dual-Relation Reading Order Prediction in End-to-End Document Layout Analysis</a></td><td>15</td><td>0</td><td>CV</td><td>문서 reading order 예측임</td></tr>
<tr><td>520</td><td><a href='https://arxiv.org/abs/2612.03484'>Nuqta OCR: Open Vision-Language Models for Arabic Document OCR with Faithful Diacritics (Tashkeel)</a></td><td>15</td><td>0</td><td>Multimodal</td><td>아랍어 OCR VLM임</td></tr>
<tr><td>521</td><td><a href='https://arxiv.org/abs/2612.03736'>Scalable Tokenization of Transactional Payment Data for Generative AI Modeling</a></td><td>15</td><td>0</td><td>LG</td><td>결제 tabular 데이터 토큰화로 로봇과 무관함</td></tr>
<tr><td>522</td><td><a href='https://arxiv.org/abs/2612.03773'>Cross-Phase-Stable Prefix Anchoring with Compensatory Suffix Diffusion for Time-Conditioned DCE-MRI Synthesis</a></td><td>15</td><td>0</td><td>CV</td><td>DCE-MRI 합성 의료 영상 연구로 로봇과 무관함</td></tr>
<tr><td>523</td><td><a href='https://arxiv.org/abs/2612.03910'>MicroGlue: Local Feature Matching and Translation Estimation for Stitching Materials Micrographs</a></td><td>15</td><td>0</td><td>CV</td><td>재료 현미경 이미지 stitching임</td></tr>
<tr><td>524</td><td><a href='https://arxiv.org/abs/2612.04091'>Beyond Averaging Metrics: Patient-specific and Spatially Localised Evaluation of Synthetic MRI for Suspected Cauda Equina Syndrome</a></td><td>15</td><td>0</td><td>CV</td><td>합성 MRI 평가로 의료 도메인임</td></tr>
<tr><td>525</td><td><a href='https://arxiv.org/abs/2612.04139'>Retrieval, not pretraining: Zo-1 sets the state of the art in single-cell perturbation prediction</a></td><td>15</td><td>0</td><td>LG</td><td>single-cell perturbation 예측으로 로봇과 무관함</td></tr>
<tr><td>526</td><td><a href='https://arxiv.org/abs/2612.04166'>MU-FIQA: Verification-Margin Supervision and Dual-Stream Fusion for Face Image Quality Assessment</a></td><td>15</td><td>0</td><td>CV</td><td>얼굴 이미지 품질 평가임</td></tr>
<tr><td>527</td><td><a href='https://arxiv.org/abs/2612.04209'>PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing</a></td><td>15</td><td>0</td><td>CV</td><td>OCR 문서 파싱 모델 업데이트임</td></tr>
<tr><td>528</td><td><a href='https://arxiv.org/abs/2612.02463'>SCOPE: Decoupling Condition Scaffolds from Diffusion Targets for Probabilistic Traffic Imputation</a></td><td>15</td><td>0</td><td>LG</td><td>교통 imputation diffusion임</td></tr>
<tr><td>529</td><td><a href='https://arxiv.org/abs/2612.02465'>Tokens in Orbit: Collaborative Large AI Inference across Space, Aerial, and Ground Networks</a></td><td>15</td><td>0</td><td>LG</td><td>위성·항공·지상 네트워크 LLM 추론 분산으로 로봇과 무관함</td></tr>
<tr><td>530</td><td><a href='https://arxiv.org/abs/2612.02804'>On the fundamentals of gradient-based SAT solvers</a></td><td>15</td><td>0</td><td>LG</td><td>SAT solver gradient 분석임</td></tr>
<tr><td>531</td><td><a href='https://arxiv.org/abs/2612.04020'>When EU courts ask for explanations, is XAI fit for purpose?</a></td><td>15</td><td>0</td><td>LG</td><td>EU 법원의 XAI 설명 요구 논의이며 범위 밖임</td></tr>
<tr><td>532</td><td><a href='https://arxiv.org/abs/2612.03188'>Paired Evaluation of Reader- and Question-Level Response Information for Eye-Tracking-Based Reading-Comprehension Prediction</a></td><td>15</td><td>0</td><td>NLP</td><td>시선추적 기반 독해 예측 평가 프로토콜 연구임</td></tr>
<tr><td>533</td><td><a href='https://arxiv.org/abs/2612.03368'>Fewer Tokens Are Not Enough: A Devanagari Tokenizer with Protected Letter Units, Tested at the Model Level</a></td><td>15</td><td>0</td><td>NLP</td><td>Devanagari tokenizer 연구로 로봇과 무관함</td></tr>
<tr><td>534</td><td><a href='https://arxiv.org/abs/2612.03499'>Mixture-of-Readers (MoRe): Enabling Scanpath Generation for Different Reader Groups</a></td><td>15</td><td>0</td><td>NLP</td><td>독자 그룹별 시선 경로 생성 연구임</td></tr>
<tr><td>535</td><td><a href='https://arxiv.org/abs/2612.03629'>Counter with peace! Persona-guided Discrete Stochastic Processes for Conditioned Counterspeech Generation</a></td><td>15</td><td>0</td><td>NLP</td><td>페르소나 기반 counterspeech 생성임</td></tr>
<tr><td>536</td><td><a href='https://arxiv.org/abs/2612.03769'>Keeping More Answers Can Lower Single-Draw Accuracy in Hierarchical Top-p Sampling</a></td><td>15</td><td>0</td><td>LG</td><td>top-p sampling 수학 분석임</td></tr>
<tr><td>537</td><td><a href='https://arxiv.org/abs/2612.03953'>Beyond Standard Greek: Adapting Whisper for Greek Dialects through Curriculum Multitask Learning</a></td><td>15</td><td>0</td><td>NLP</td><td>그리스어 방언 Whisper 적응임</td></tr>
<tr><td>538</td><td><a href='https://arxiv.org/abs/2612.04106'>Multi-Task Post-Training of Small Language Models for Industrial Job-Person Matching: From SFT Cold-Start to Reinforcement Learning</a></td><td>15</td><td>0</td><td>NLP</td><td>직무 매칭용 소형 LM post-training임</td></tr>
<tr><td>539</td><td><a href='https://arxiv.org/abs/2612.04124'>AutoRankCS: Automatic Ranking of Clustering Systems through LLM Judges</a></td><td>15</td><td>0</td><td>NLP</td><td>클러스터링 평가용 LLM judge임</td></tr>
<tr><td>540</td><td><a href='https://arxiv.org/abs/2612.02818'>Too Many Digits? A Test of False Precision in Language-Model Calculations</a></td><td>15</td><td>0</td><td>NLP</td><td>LM 계산의 false precision 시험임</td></tr>
<tr><td>541</td><td><a href='https://arxiv.org/abs/2612.02851'>LLM-Compiled Wiki versus RAG for Classroom Question Answering</a></td><td>15</td><td>0</td><td>NLP</td><td>수업용 RAG 대 LLM wiki 비교임</td></tr>
<tr><td>542</td><td><a href='https://arxiv.org/abs/2612.03106'>Scaling Past Memorization</a></td><td>15</td><td>0</td><td>LG</td><td>look-ahead bias 분석임</td></tr>
<tr><td>543</td><td><a href='https://arxiv.org/abs/2612.03130'>Jev Digital Twin: Accurate, Cheap Twins of Individuals for Millions, via Theory of Mind Learned from Choices</a></td><td>15</td><td>0</td><td>LG</td><td>개인 digital twin 시장 연구임</td></tr>
<tr><td>544</td><td><a href='https://arxiv.org/abs/2612.03173'>What Parameter and Boundary-Operator Revisions Cost a Physics-Informed Surrogate: Break-Even Reuse in Composite Cure-Cycle Optimization</a></td><td>15</td><td>0</td><td>LG</td><td>복합재 경화 PINN surrogate 비용 분석임</td></tr>
<tr><td>545</td><td><a href='https://arxiv.org/abs/2612.03627'>Making Scientific Decisions Explicit in Agent-Driven Bioinformatics</a></td><td>15</td><td>0</td><td>NLP</td><td>생물정보 agent 의사결정 평가임</td></tr>
<tr><td>546</td><td><a href='https://arxiv.org/abs/2612.03696'>Who&#x27;s Asking? A Role-Conditioned Benchmark for Operational Reasoning in Enterprise Agents</a></td><td>15</td><td>0</td><td>NLP</td><td>기업 에이전트 benchmark임</td></tr>
<tr><td>547</td><td><a href='https://arxiv.org/abs/2612.03914'>&quot;I Know Better Than You&quot; : Evaluating Silent Instruction Overrides Across 15 Frontier and Open-Source Language Models in Enterprise Workflows</a></td><td>15</td><td>0</td><td>NLP</td><td>LLM silent instruction override 평가임</td></tr>
<tr><td>548</td><td><a href='https://arxiv.org/abs/2612.04061'>RankCert: Certifying Close Comparisons in AI Leaderboards with FDR-Controlled Deployment Decisions</a></td><td>15</td><td>0</td><td>LG</td><td>리더보드 비교 통계 인증임</td></tr>
<tr><td>549</td><td><a href='https://arxiv.org/abs/2612.04095'>AgenticRei:A Holistic Security Framework for Agentic AI Systems</a></td><td>15</td><td>0</td><td>NLP</td><td>agentic AI 보안 프레임워크임</td></tr>
<tr><td>550</td><td><a href='https://arxiv.org/abs/2612.04304'>Permuted Evolutionary Tuning Improves Protein Language Modeling for Variant Effect Prediction</a></td><td>15</td><td>0</td><td>LG</td><td>단백질 LM 튜닝임</td></tr>
<tr><td>551</td><td><a href='https://arxiv.org/abs/2612.04196'>Anatomical Redundancy as a Label-Free Signal for Calibrating Mammography AI Across Sites</a></td><td>14</td><td>0</td><td>CV</td><td>유방촬영 AI 교정으로 의료 도메인임</td></tr>
<tr><td>552</td><td><a href='https://arxiv.org/abs/2612.02779'>Performance Analysis of Tesseract and EasyOCR for Bangla Optical Character Recognition on the Novel Bangla CrossHair Dataset</a></td><td>12</td><td>0</td><td>CV</td><td>Bangla OCR 엔진 비교 분석임</td></tr>
<tr><td>553</td><td><a href='https://arxiv.org/abs/2612.03283'>C2F-GCR: A &quot;Coarse-to-Fine&quot; Two-Stage Generative Method for Craniofacial Reconstruction</a></td><td>12</td><td>0</td><td>CV</td><td>두개골 기반 안면 복원 응용임</td></tr>
<tr><td>554</td><td><a href='https://arxiv.org/abs/2612.03320'>BrainCARVE: Visual-Semantic Knowledge-Grounded Multimodal Relational Learning for Unpaired Brain Decoding</a></td><td>12</td><td>0</td><td>Multimodal</td><td>뇌 신호 decoding임</td></tr>
<tr><td>555</td><td><a href='https://arxiv.org/abs/2612.03332'>Center-Surround Differential Learning for Vascular Involvement Grading in Pancreatic Cancer CT</a></td><td>12</td><td>0</td><td>CV</td><td>췌장암 CT 등급화 응용임</td></tr>
<tr><td>556</td><td><a href='https://arxiv.org/abs/2612.03422'>SliceHeads: A Python Package for Benchmarking Classification Heads on Frozen 2D Vision Foundation Model Embeddings for Volumetric Medical Imaging</a></td><td>12</td><td>0</td><td>CV</td><td>의료 영상 classification head 벤치마크 패키지임</td></tr>
<tr><td>557</td><td><a href='https://arxiv.org/abs/2612.04190'>A Unified Framework for Open-Set Bengali Handwriting Analysis: Writer Verification, Retrieval, Clustering, and Sequential Multi-Writer Segmentation</a></td><td>12</td><td>0</td><td>CV</td><td>벵골어 필기 분석임</td></tr>
<tr><td>558</td><td><a href='https://arxiv.org/abs/2612.02461'>Convolutional Neural Network-Driven Item Response Theory: Mechanisms for Accuracy Improvement in Computerized Adaptive Testing</a></td><td>12</td><td>0</td><td>LG</td><td>CAT 문항반응이론 CNN 개선임</td></tr>
<tr><td>559</td><td><a href='https://arxiv.org/abs/2612.02464'>SOM-Gold: Comparative Representation Learning Framework for Hyperspectral Mineral Exploration</a></td><td>12</td><td>0</td><td>LG</td><td>초분광 광물 탐사 표현 학습임</td></tr>
<tr><td>560</td><td><a href='https://arxiv.org/abs/2612.02688'>Predicting Multicomponent Mixture Properties with Hierarchical Representation Learning</a></td><td>12</td><td>0</td><td>LG</td><td>혼합물 물성 예측임</td></tr>
<tr><td>561</td><td><a href='https://arxiv.org/abs/2612.02691'>Interpretable generative graph attention for representation learning and reconstruction of multimodal neuroimaging data</a></td><td>12</td><td>0</td><td>LG</td><td>신경영상 generative graph attention임</td></tr>
<tr><td>562</td><td><a href='https://arxiv.org/abs/2612.02766'>Predicting End-to-End Fine-Tuning Time for Generative Language Models</a></td><td>12</td><td>0</td><td>LG</td><td>fine-tuning 시간 예측임</td></tr>
<tr><td>563</td><td><a href='https://arxiv.org/abs/2612.03174'>A Counterexample to Conditional Utility Dominance under Marginal Policy Consistency</a></td><td>12</td><td>0</td><td>LG</td><td>논문 lemma 반례임</td></tr>
<tr><td>564</td><td><a href='https://arxiv.org/abs/2612.04010'>OOM@GermEval Shared Task 2026: Classical ML, ModernGBERT, and Few-Shot LLMs for German Offensive Language Detection</a></td><td>12</td><td>0</td><td>NLP</td><td>GermEval 공유 과제 제출 논문임</td></tr>
<tr><td>565</td><td><a href='https://arxiv.org/abs/2612.02538'>Language models as blind estimators of real-world health data</a></td><td>12</td><td>0</td><td>NLP</td><td>LLM의 건강 데이터 추정 능력 평가임</td></tr>
<tr><td>566</td><td><a href='https://arxiv.org/abs/2612.03266'>DoctorGym: Beyond Complete-Chart Shortcuts---Benchmarking Clinical Agents from Autonomous Diagnostic Inquiry to Verified Order Execution</a></td><td>12</td><td>0</td><td>NLP</td><td>임상 agent benchmark임</td></tr>
<tr><td>567</td><td><a href='https://arxiv.org/abs/2612.03493'>Agent Control as Code: A Declarative Specification for Cross-Plane Agent Governance</a></td><td>12</td><td>0</td><td>NLP</td><td>에이전트 거버넌스 명세임</td></tr>
<tr><td>568</td><td><a href='https://arxiv.org/abs/2612.03735'>PhiLiveBench: Benchmarking LLMs in Agentic Frameworks for Earth Observation</a></td><td>12</td><td>0</td><td>NLP</td><td>지구관측 agent benchmark임</td></tr>
<tr><td>569</td><td><a href='https://arxiv.org/abs/2612.03981'>From Solving Ability to Solvability: A Two-Stage Verifiable Reward-based Policy Optimization Framework for Math Word Problem Generation</a></td><td>12</td><td>0</td><td>NLP</td><td>수학 문장제 생성임</td></tr>
<tr><td>570</td><td><a href='https://arxiv.org/abs/2612.04019'>ImpliCue: A Benchmark for Implicit Personal Attribute Inference from Conversational Cues</a></td><td>12</td><td>0</td><td>NLP</td><td>대화 기반 속성 추론 privacy benchmark임</td></tr>
<tr><td>571</td><td><a href='https://arxiv.org/abs/2612.03476'>Cross-modal Image Recommendation for News Articles by Multimodal Foundation Models-based Retrieval-Reranking</a></td><td>10</td><td>0</td><td>Multimodal</td><td>MediaEval 뉴스 이미지 추천 notebook임</td></tr>
<tr><td>572</td><td><a href='https://arxiv.org/abs/2612.03671'>DentUnity: One Deduplicated Dataset to Train and Evaluate Dental Classification, Detection and Segmentation</a></td><td>10</td><td>0</td><td>CV</td><td>치과 데이터셋임</td></tr>
<tr><td>573</td><td><a href='https://arxiv.org/abs/2612.02458'>Bipartite Edge Recovery in Formalized Mathematics</a></td><td>10</td><td>0</td><td>LG</td><td>형식수학 edge 복원으로 로봇과 무관함</td></tr>
<tr><td>574</td><td><a href='https://arxiv.org/abs/2612.02472'>Predicting Sepsis in Low-Resource Environments: A Deployable, Light Mixture of Experts Model</a></td><td>10</td><td>0</td><td>LG</td><td>sepsis 예측 의료 모델임</td></tr>
<tr><td>575</td><td><a href='https://arxiv.org/abs/2612.02736'>Electrode-level artifact simulation and corruption-aware gated reconstruction of the 12-lead ECG, with real-noise and paper-ECG external validation</a></td><td>10</td><td>0</td><td>LG</td><td>ECG 노이즈 복원임</td></tr>
<tr><td>576</td><td><a href='https://arxiv.org/abs/2612.02853'>Machine Learning Moment Closure for the Radiative Transfer Equation: Enforcing Hyperbolicity and Wave-Speed Bounds</a></td><td>10</td><td>0</td><td>LG</td><td>복사전달 closure임</td></tr>
<tr><td>577</td><td><a href='https://arxiv.org/abs/2612.02996'>Valid Inference with AI-Generated Covariates in Clustered Business Panels: Informative Validation, Temporal Contamination and Stabilization</a></td><td>10</td><td>0</td><td>LG</td><td>기업 패널 추론 통계임</td></tr>
<tr><td>578</td><td><a href='https://arxiv.org/abs/2612.03108'>A Matched Filter Representation for Environment-Aware MIMO Channel Estimation</a></td><td>10</td><td>0</td><td>LG</td><td>MIMO 채널 추정임</td></tr>
<tr><td>579</td><td><a href='https://arxiv.org/abs/2612.03109'>Air Pollution Nowcasting via Multimodal Learning with Temporal and Visual Data</a></td><td>10</td><td>0</td><td>LG</td><td>대기오염 nowcasting임</td></tr>
<tr><td>580</td><td><a href='https://arxiv.org/abs/2612.03741'>ALPS: Admissible Locality and Payload Semantics for Region-Based Parallel Mining</a></td><td>10</td><td>0</td><td>LG</td><td>블록체인 병렬 마이닝으로 범위 밖 주제임</td></tr>
<tr><td>581</td><td><a href='https://arxiv.org/abs/2612.03978'>Multilingual Content Production with AI Assistance</a></td><td>10</td><td>0</td><td>NLP</td><td>AI 지원 다국어 위키 콘텐츠 연구로 범위 밖임</td></tr>
<tr><td>582</td><td><a href='https://arxiv.org/abs/2612.04264'>This Is Not a Competition: Modeling Interactions Between Word Senses in a Diachronic Polysemy Dataset Using Replicator Dynamics</a></td><td>10</td><td>0</td><td>NLP</td><td>단어 의미 변화 모델링으로 범위 밖임</td></tr>
<tr><td>583</td><td><a href='https://arxiv.org/abs/2612.02860'>Beyond the Implant: AI and the Burden of Reaching the Scientific Frontier</a></td><td>10</td><td>0</td><td>NLP</td><td>AI 튜터링 사회과학 논의임</td></tr>
<tr><td>584</td><td><a href='https://arxiv.org/abs/2612.03028'>AMSAgent: An End-to-End Framework for Blood-Culture Review and Antimicrobial Stewardship</a></td><td>10</td><td>0</td><td>NLP</td><td>혈액배양 검토용 임상 에이전트로 범위 밖임</td></tr>
<tr><td>585</td><td><a href='https://arxiv.org/abs/2612.03330'>CareHarness: A Biopsychosocial Clinical Reasoning Harness for Longitudinal Healthcare Agents</a></td><td>10</td><td>0</td><td>NLP</td><td>의료 에이전트 하네스임</td></tr>
<tr><td>586</td><td><a href='https://arxiv.org/abs/2612.03341'>MATSIM-AGENTS: A Scalable Agentic AI Framework for Atomistic Materials Investigation</a></td><td>10</td><td>0</td><td>LG</td><td>재료 시뮬레이션 에이전트 프레임워크임</td></tr>
<tr><td>587</td><td><a href='https://arxiv.org/abs/2612.03395'>Navigate, Don&#x27;t Generate: Making AI Mediated Access to Public Agricultural Data Citizen-Auditable</a></td><td>10</td><td>0</td><td>NLP</td><td>농업 데이터 접근 감사 연구임</td></tr>
<tr><td>588</td><td><a href='https://arxiv.org/abs/2612.04222'>Generalist Terminal-Use Agents for Event Extraction in Aviation Accident Investigations</a></td><td>10</td><td>0</td><td>NLP</td><td>항공사고 이벤트 추출임</td></tr>
<tr><td>589</td><td><a href='https://arxiv.org/abs/2612.02827'>Cross-Activity Transfer Learning for Wearable Heart Rate Forecasting During Loaded Marching</a></td><td>8</td><td>0</td><td>LG</td><td>심박 예측임</td></tr>
<tr><td>590</td><td><a href='https://arxiv.org/abs/2612.03043'>Axolotl: Generation of Area Forecast Discussions From AI Weather Models</a></td><td>8</td><td>0</td><td>LG</td><td>기상 예보 문서 생성임</td></tr>
<tr><td>591</td><td><a href='https://arxiv.org/abs/2612.03060'>Short-Term Forecasting of Subsurface Drainage Flow and Water-Table Depth Using Deep Learning</a></td><td>8</td><td>0</td><td>LG</td><td>배수 유량 예측임</td></tr>
<tr><td>592</td><td><a href='https://arxiv.org/abs/2612.04280'>Catalytic P systems with one catalyst are computationally complete</a></td><td>8</td><td>0</td><td>LG</td><td>P 시스템 계산 완전성 이론으로 범위 밖임</td></tr>
<tr><td>593</td><td><a href='https://arxiv.org/abs/2612.03401'>Automatic Generation of WAIS-IV-Inspired Cognitive Test Forms</a></td><td>8</td><td>0</td><td>LG</td><td>인지 검사지 자동 생성임</td></tr>
<tr><td>594</td><td><a href='https://arxiv.org/abs/2612.03603'>Specification-Driven AI Integration for the Educational Component Lifecycle: Mapping Spec-Driven Development to AI-Agent Skills for Teachers</a></td><td>8</td><td>0</td><td>NLP</td><td>교육용 AI 에이전트 명세 기반 개발임</td></tr>
<tr><td>595</td><td><a href='https://arxiv.org/abs/2612.03745'>Early Depression Detection from Social Media Hierarchical Post-Reply Threads via Longitudinal Conversational Graph Learning</a></td><td>8</td><td>0</td><td>NLP</td><td>우울증 조기 탐지임</td></tr>
</tbody></table>

</details>
