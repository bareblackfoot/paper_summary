# 오늘의 arXiv Top 15: 2026-12-14 (월)

> 대상: cs.CV, cs.LG, cs.RO, cs.CL, cs.AI 의 **New submissions 전수 평가**

**신규 논문 수: 전체 500편 → 중복 제거 후 500편 (이번 평가 대상 500편)**

| 카테고리 | New submissions |
|---|---|
| cs.CV | 131 |
| cs.LG | 110 |
| cs.RO | 76 |
| cs.CL | 66 |
| cs.AI | 117 |

---

## Top 15

### 1. WorldMemory: Unifying Recall and Prediction in World Action Models (82점)

[arXiv](https://arxiv.org/abs/2612.18403) · [PDF](https://arxiv.org/pdf/2612.18403) · [alphaXiv](https://www.alphaxiv.org/abs/2612.18403)

- **저자**: Jiahao Liu, Yupeng Zheng, Chaoyue Li, Yuhang Zheng, Zhongpu Xia, Haoran Li, Dongbin Zhao
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 74점
- **읽은 원문**: PDF 전문

> world action model이 고정 크기 memory만 보고 지나간 장면을 다시 복원하도록 학습시켜, 오래전 사건을 잊지 않고 행동에 쓰게 함. 실제 dual-arm 로봇 과제 4개의 평균 성공률이 70.83%로, 가장 강한 baseline π0.6-Mem보다 30퍼센트포인트 높음.

**무슨 문제인가**

로봇 과제에서는 거의 같은 장면이라도 앞서 일어난 일에 따라 맞는 행동이 달라짐. 소스(sauce)를 두 번 부으라는 지시에서 병은 부을 때마다 다시 세워지므로, 지금 장면만으로는 몇 번 부었는지 알 수 없음. 과거 frame을 쌓아 두고 다시 읽는 방법은 궤적이 길수록 계산이 늘고, sparse sampling이나 keyframe 선택은 짧은 사건을 놓칠 수 있음. 고정 크기 state를 갱신하는 recurrent 방식은 비용이 일정함. 하지만 다음 몇 단계의 행동과 장면 예측에 필요 없는 사건은 지워져도 학습 손실에 드러나지 않음.

**어떻게 푸나**

WorldMemory는 장면을 예측하는 World DiT(visual diffusion transformer)와 행동을 만드는 Action DiT를 한 모델로 묶은 world action model(WAM)임. 매 결정 시점에 World DiT는 현재 camera view, 첫 frame anchor, 직전 memory token 128개를 읽고 새 memory 후보를 계산함. token마다 학습된 gate가 이전 값과 후보를 비교해 얼마나 덮어쓸지 정함. 학습할 때는 같은 memory로 세 가지 목표를 함께 학습함. 지난 궤적 여러 시점의 5-frame clip 4개를 복원하는 historical recall, 다음 장면 예측, action chunk 생성이 그 세 가지임. 복원할 clip의 시점은 timestamp로 알려 주고, 정답이 기록된 과거 관측이라 무엇을 기억할지 라벨이 필요 없음. 그래서 InternData-A1의 약 3,500시간 조작 궤적으로 memory를 사전학습함. 추론 때는 recall query를 빼고 memory와 현재 관측만으로 미래 장면과 행동을 만듦. 그래서 결정당 history 처리 비용이 궤적 길이와 무관하게 일정함.

**결과**

- RMBench(보이지 않게 된 정보를 기억해야 하는 dual-arm 시뮬레이션 과제 9개) 평균 성공률이 86.67%임. 가장 높은 baseline MemoryWAM의 83.0%보다 3.67퍼센트포인트 높음.
- RoboMemArena(시뮬레이션 주방에서 작업 순서와 횟수를 기억해야 하는 과제 26개) 전체 과제 성공률이 82.46%임. 가장 높은 baseline Astra (Codex)의 67.31%보다 15.15퍼센트포인트 높음.
- RMBench ablation에서 historical recall을 더하면 성공률이 59.33%에서 81.22%로 오름. Cover Blocks에서 16번의 결정 뒤 빨간 블록 위치를 맞힌 횟수는 recall 없이 30회 중 1회, recall을 쓰면 30회 중 30회임. 같은 backbone에 memory bank 검색, test-time training, frame token 압축을 넣으면 56.78~60.00%에 머묾.
- 실제 dual-arm 로봇 과제 4개(정책당 과제별 30회)에서 평균 성공률이 70.83%임. π0.6-Mem은 40.83%, Phoenix는 14.17%, π0.5는 5.00%임.

**한계**

시뮬레이션 baseline 수치는 직접 재현하지 않고 각 논문의 공개 보고값을 옮긴 것이며, 일부는 과제별로 따로 학습한 조건임. ablation과 memory 분석은 사전학습 없는 RMBench 정책에서만 했음. 같은 조건에서 memory token을 128개에서 512개로 늘리면 성공률이 85.22%에서 83.56%로 내려가, 용량을 키워 더 긴 기억을 담을 수 있는지는 보이지 않았음. 코드 공개 여부는 본문에서 확인 불가임.

**누리랩 연구와의 연결**

- robot memory를 별도 검색 모듈이 아니라 world model의 과거 복원 학습 목표로 유지하는 방식임. 누리랩의 robot memory·world model 연구에서 recurrent memory 비교 대상으로 쓸 수 있음.
- 논문 분석에서 다른 입력은 고정하고 두 episode의 memory만 맞바꿔 행동이 뒤바뀌는지 본 절차는, failure diagnosis나 counterfactual reasoning에서 실패 원인이 memory인지 구분하는 데 그대로 쓸 수 있음.

*대표 그림: 개념도와 측정 결과가 함께 실린 그림임. 왼쪽은 소스를 두 번 부은 기억으로 쿠키를 전자레인지에 넣는 예시로 방법 구조를 그림. 오른쪽은 RMBench 성공률, RoboMemArena의 전체 과제 성공률(TSR)과 에피소드당 완료 단계 비율(CSR) 산점도, 실로봇 4개 과제 평균 성공률을 baseline과 비교함.*

---

### 2. LAXE: Learning a Unified Latent Action Space across Embodiments (80점)

[arXiv](https://arxiv.org/abs/2612.17745) · [PDF](https://arxiv.org/pdf/2612.17745) · [alphaXiv](https://www.alphaxiv.org/abs/2612.17745) · [프로젝트 페이지](https://facebookresearch.github.io/laxe/)

- **저자**: Xinxuan Lu, Zhe Wang, Shanlin Sun, Yuanhao Zhai, Wenyi Wu, Mengmeng Xu, Wei Liu, Charless Fowlkes
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 70점
- **학회**: Meta 자체 양식 · 근거: 글꼴 OptimisticDisp, 학회 양식 아님
- **읽은 원문**: PDF 전문

> 여러 로봇과 사람 손 영상을 하나의 latent action 공간으로 묶고, world action model을 모든 embodiment가 함께 쓰는 decoder로 바꾼 LAXE를 제안함. 이 공간에서 latent만 예측하는 policy가 RoboLab-120 성공률 49.7%를 기록해, 같은 가중치와 데이터로 action을 직접 예측한 policy의 40.3%보다 높음.

**무슨 문제인가**

여러 로봇의 데이터와 사람 손 영상을 한 policy 학습에 함께 쓰기 어려움. 로봇마다 action 차원과 좌표계가 다르고, 사람 영상에는 robot action이 아예 없기 때문임. 기존 cross-embodiment policy는 backbone만 공유하고 로봇별 action head를 따로 두므로 출력 공간이 로봇마다 나뉨. 영상에서 latent action을 배우는 기존 방법은 decoder가 다음 frame의 픽셀만 복원하므로 latent에 외형 변화가 섞이고, 실행하려면 로봇마다 action decoder를 따로 학습해야 함.

**어떻게 푸나**

LAXE는 encoder와 decoder를 함께 학습해 모든 embodiment가 공유하는 latent action 공간을 만듦. encoder는 Qwen3-VL-8B에 LoRA를 붙인 VLM으로, 17 frame clip(0.5~3초 분량 동작)에서 frame 5장만 보고 4096차원 latent token 하나를 출력함. 입력에 action, proprioception, instruction이 없으므로 사람 손 영상에도 그대로 적용됨. decoder는 영상과 action을 함께 생성하는 world action model(WAM)인 Cosmos3-Nano에서 text 입력 자리를 latent로 바꾼 것임. decoder는 첫 frame, 로봇 state, embodiment 종류, latent를 받아 clip의 영상과 그 로봇의 native action을 flow matching으로 복원하므로, latent에는 장면이 아니라 움직임만 남게 됨. 학습에는 로봇과 사람 데이터셋 19개를 쓰고, 사람 영상은 video loss로만 학습에 들어감. latent policy는 VLA가 최근 관측 frame, instruction, 직전 latent를 받아 다음 latent를 예측하는 구조임. 고정된 decoder가 그 latent를 현재 frame과 state에 맞춰 로봇의 native action chunk로 바꿔 실행함.

**결과**

- RoboLab-120(DROID 형태 Franka가 하는 시뮬레이션 탁상 과제 120개)에서 latent policy의 성공률이 49.7%임. 같은 초기 VLA 가중치(Xiaomi-Robotics-1)와 같은 DROID 데이터로 native action을 직접 예측하게 fine-tuning한 policy는 40.3%임. 같은 WAM을 policy로 fine-tuning한 Cosmos3-Nano-Policy는 36.8%, 공개 policy 중 최고인 FLUX 3 Action은 42.9%임. RoboLab 데이터는 학습에 쓰지 않음.
- 17개 로봇 데이터셋으로 Qwen3-VL-4B를 사전학습할 때 공유 latent head 하나가 로봇별 action head보다 모든 benchmark에서 높음. RoboLab-120 성공률이 16.1%에서 29.3%로, 학습에서 뺀 RoboTwin(양팔 조작 시뮬레이션 benchmark) 과제 7개의 성공률이 7.1%에서 24.3%로 오름. 학습 장면과 같은 LIBERO에서는 96.5% 대 97.5%로 차이가 작음.
- 한 로봇의 영상을 다른 로봇에서 decode해 실행했을 때 end-effector 이동 방향의 cosine similarity가 0.82임(첫·끝 frame에서 skill embedding을 뽑는 기존 방법 UniSkill은 0.08). 학습에 없던 RT-1 Google Robot 영상에서는 0.88이고, 카메라를 30도 돌린 영상에서는 LAXE 0.90, UniSkill 0.47임.
- 사람이 블록을 쌓는 영상 96개를 latent로 바꿔 policy를 추가 학습하면 RoboLab 블록 쌓기 과제(아래부터 빨강·파랑·초록·노랑 순서, RBGY) 성공이 40회 중 7회에서 38회로 오름. 학습에서 뺀 쌓기 순서 GYBR(초록·노랑·파랑·빨강)도 0회에서 29회로 오름.

**한계**

모든 policy 평가가 시뮬레이션이고, 집에서 찍은 손 영상의 전이도 시뮬레이션 로봇에서 실행한 정성 예시뿐이며 실로봇 실험은 없음. decoder가 16B 규모의 사전학습 WAM(Cosmos3-Nano)에 기대고, encoder-decoder 학습에 GPU 128개로 200,000 step이 들어 재현 비용이 큼. 학습에 없던 RT-1 로봇에서 zero-shot decoder의 위치 오차가 13.1cm라 새 로봇에는 decoder fine-tuning이 필요하고, 코드는 공개 예정이라고만 적혀 있음.

**누리랩 연구와의 연결**

- VLA의 출력을 로봇별 action 대신 embodiment 공용 latent로 바꾸는 설계임. VLA 출력 공간 설계와 cross-embodiment manipulation 연구에서 비교 대상으로 쓸 수 있음.
- WAM decoder가 latent를 영상과 action으로 함께 복원하므로, 후보 latent마다 예상 영상을 만들어 고르는 test-time planning이나 failure detection에 쓸 수 있는지 확인해 볼 만함.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 개요도임. 위쪽은 사람 손, 단일 팔, 양팔, humanoid 영상을 encoder가 latent z 하나로 압축하고 world action model decoder가 첫 frame, state, embodiment를 받아 영상과 action을 복원하는 구조를 보여 줌. 아래쪽은 latent policy, 다중 embodiment 사전학습, cross-embodiment 전이라는 세 가지 쓰임을 그림.*

---

### 3. Visual Thought Action Model: Grounding Video Foundation Models for Generalizable Robot Manipulation (79점)

[arXiv](https://arxiv.org/abs/2612.19032) · [PDF](https://arxiv.org/pdf/2612.19032) · [alphaXiv](https://www.alphaxiv.org/abs/2612.19032) · [프로젝트 페이지](https://visual-thought-action-model.github.io/)

- **저자**: Juncheng Mu, Chengyu Bai, Longfei Li, Chenxiao Zhang, Youliang Zhang, Shaoting Qiao, Heyuan Yao, Hao Luo 외 6명
- **분야**: VLA · robotics relevance 10/10 · 1차 스크리닝 76점
- **학회**: IEEE 학술지 계열 양식 (추정) · 근거: IEEE 2단 양식, 28쪽
- **읽은 원문**: PDF 전문

> 범용 video 생성 모델이 하위 과제마다 만든 영상 계획을, 영상에서 행동을 역추정하는 IDM(inverse dynamics model)으로 압축한 memory로 바꾸고, VLA가 이 memory와 실시간 관측으로 로봇을 제어하게 함. 실로봇에서 학습에 없던 과제 5개의 평균 성공률이 81%로, π0.5의 14%보다 높음.

**무슨 문제인가**

VLA나 world-action model(WAM: 미래 영상과 행동을 함께 예측하는 모델)에 새 조작 기술을 넣으려면 해당 로봇에서 모은 demonstration이 많이 필요함. 범용 video 생성 모델은 물체를 다루는 장면을 대량으로 학습했으므로 이 지식을 옮겨 쓸 수 있다면 로봇 데이터 부담이 줄어듦. 그러나 지시에 맞는 영상을 만드는 능력이 곧 closed-loop 로봇 제어로 이어지지는 않음. 기존 WAM은 고정 길이 창마다 영상과 행동을 함께 예측함. 그래서 하위 과제 하나를 통째로 영상으로 만드는 video 모델의 방식을 살리지 못하고, 영상 생성 주기가 로봇 제어 주기에 묶임.

**어떻게 푸나**

VTA(Visual Thought Action)는 planner, video expert, IDM, VLA expert를 차례로 씀. agentic planner(RoboDojo 실험에서는 GPT-6)가 지시를 의미 단위 하위 과제로 나누고 하위 과제마다 실행 시간 예산을 정함. LoRA로 대상 로봇에 맞춘 video expert(MiniMax H3)는 ego 시점 이미지와 하위 과제 지시를 받아 접근, 집기, 옮기기, 놓기를 한 번에 담은 영상(visual thought)을 생성함. IDM은 영상 생성 때의 층별 attention key·value를 읽고, 행동 열과 압축된 plan memory를 출력함. VLA expert는 plan memory, ego와 양 손목 카메라 관측, 로봇 상태를 받아 action chunk를 15 Hz로 예측함. 하위 과제가 끝날 때까지 같은 memory를 재사용하고, 영상 생성은 하위 과제당 한 번만 함. 학습은 두 단계로, 먼저 video expert의 LoRA만 학습하고, 다음으로 video expert를 고정한 채 IDM과 VLA를 함께 학습해 VLA 행동 loss가 plan memory를 거쳐 IDM까지 전달되게 함.

**결과**

- RoboTwin 2.0 Clean2Random(깨끗한 장면에서만 학습하고 무작위로 바꾼 장면에서 평가하는 50개 과제)에서 평균 성공률이 83.8%임. 공개 leaderboard의 ME-Dex-1.0은 68.12%, GigaBrain-0.7은 67.92%, π0.5는 46.0%임.
- 실로봇(AgileX NERO)에서 학습에 없던 과제 5개를 과제별 fine-tuning 없이 과제당 20회 평가함. 평균 성공률은 VTA 81%, π0.5 14%, Fast-WAM(추론 때 미래 영상을 만들지 않는 WAM) 4%임. 범용 multimodal 모델인 GPT-6 Astra가 로봇을 직접 조종하면 84%(과제당 5회)지만 과제당 약 15분이 걸리고, VTA는 약 25초임.
- RoboDojo-Open(open-vocabulary 지시로 조작 과제 8개를 시키는 시뮬레이션 benchmark)에서 모든 video 모델에 같은 약 20시간 적응 데이터를 씀. 생성 영상이 지시를 따른 비율은 MiniMax H3 88.13%, 약 70,000시간 embodied 사전학습을 더 한 BAGEL 5.38%임. 다만 VTA의 실제 과제 성공률 평균은 7.00%로, 공개 baseline 중 가장 높은 InternW0-Δ의 10.17%보다 낮음.
- 같은 RoboDojo-Open 8개 과제 평균에서 VLA 조건을 바꿔 비교함. 층별 IDM memory 7.00%, dense video feature 6.88%, IDM이 뽑은 행동을 그대로 입력 4.25%, VLA loss의 gradient를 IDM에 막은 경우 4.88%임.

**한계**

RoboDojo-Open에서 영상 지시 수행률과 실제 성공률의 차이가 커서, Pour 과제는 영상 100%, 실행 0%임. BAGEL과 H3의 비교는 구조·규모·사전학습 데이터가 모두 달라 저자도 원인을 하나로 돌릴 수 없다고 밝히며, planner(GPT-6)와 video expert(MiniMax H3) 모두 대형 모델에 기댐. dense video reward RL과 합성 demonstration 학습의 정량 결과, 코드 공개 여부는 제공된 텍스트에서 확인 불가임.

**누리랩 연구와의 연결**

- video world model의 상상 결과를 행동으로 바로 실행하지 않고 IDM memory로 압축해 VLA의 조건으로 쓰는 구조임. world model 기반 test-time planning과 VLA를 잇는 인터페이스를 설계할 때 비교 대상이 됨.
- 생성 영상과 실제 실행 영상의 픽셀 MSE를 dense reward로 쓰는 아이디어는 정량 결과가 없음. 다만 계획과 실행의 어긋남을 failure detection 신호로 쓰는 연구에서 시험해 볼 만함.

*대표 그림: 논문 첫 그림으로, 위쪽은 같은 장면에서 지시에 따라 다른 물체와 경로로 움직이는 실로봇 예시, RoboTwin 83.8%와 실로봇 81% 수치, 방법별 성공률과 과제당 시간 막대를 보임. 가운데는 Video Expert, IDM Expert, VLA Expert로 이어지는 방법 구조도이고, 아래는 in-context learning, dense video reward, 데이터 합성 쓰임새를 그린 개념도임.*

---

### 4. Rethinking Exploration in Online RL with Diffusion-Based Robot Policies (76점)

[arXiv](https://arxiv.org/abs/2612.17766) · [PDF](https://arxiv.org/pdf/2612.17766) · [alphaXiv](https://www.alphaxiv.org/abs/2612.17766) · [프로젝트 페이지](https://zeeshank95.github.io/pacegrpo/)

- **저자**: Zeeshan Khan, Javier Alejandro Lopetegui Gonzalez, Paul Pacaud, Shizhe Chen, Cordelia Schmid
- **분야**: RL · robotics relevance 9/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> diffusion 기반 robot policy를 RL로 post-training할 때, 탐색 noise를 denoising 과정 안이 아니라 최종 action에 넣고 여러 chunk 동안 같은 offset을 유지하며 짧은 구간에서만 주는 방식으로 바꿈. RoboCasa 24개 과제 평균 성공률이 π0.5 기준 66.1%에서 78.6%로 오름.

**무슨 문제인가**

π0.5 같은 VLA나 Cosmos Policy 같은 world action model은 demonstration을 따라 배우므로, 실행이 expert 궤적에서 벗어난 상태에는 약함. 성공 여부만 주는 sparse reward로 RL post-training을 하려면 쓸모 있는 행동 변화를 탐색으로 찾아야 함. 그런데 diffusion·flow policy의 탐색 공간은 denoising step, action chunk, episode 세 단계에 걸쳐 있어 차원이 매우 큼. Flow-GRPO, DSRL 같은 기존 방법은 초기 noise나 denoising 중간에 noise를 넣는데, 이 noise가 실제 실행 action에 얼마나 전달되는지는 따져 보지 않았음.

**어떻게 푸나**

저자들은 먼저 학습 없이 고정된 Cosmos Policy로 noise를 넣는 위치, 모양, 시점을 바꿔 가며 8번 시도 중 한 번이라도 성공하는 비율(success@8)을 잼. 이 결과를 바탕으로 PACE-GRPO(Persistent Action perturbations for Concentrated Exploration)를 만듦. denoising은 결정적으로 돌리고, 나온 최종 action에 Gaussian offset 하나를 더함. 이 offset은 chunk 안의 모든 action과 이어지는 몇 개 decision에 똑같이 더해지고, episode 안의 짧은 window에서만 적용됨. window 시작점은 RL 전에 base policy가 실패한 장면에서 잰 과제별 구제 성공률(rescue rate)에 비례해 뽑음. 한 장면마다 noise 없는 anchor rollout을 먼저 돌리고, window 시작 상태로 simulator를 되돌려 offset ϵ와 −ϵ를 짝으로 넣은 16개 탐색 rollout을 모음. critic 없이 group 안 leave-one-out advantage로 GRPO식 update를 하며, 마지막 denoising step만 다시 계산해 gradient를 구하고 LoRA adapter 하나만 학습함.

**결과**

- 8개 어려운 RoboCasa(시뮬레이션 주방 조작 과제 모음) 과제에서 기존 RL 방법과 비교함. Cosmos Policy 평균 성공률이 39.3%에서 54.3%로 오름. 같은 조건에서 DSRL(38.6%)과 Flow-GRPO(38.1%)는 base보다 낮음. π0.5에서는 가장 강한 baseline인 πRL이 5.1퍼센트포인트, PACE-GRPO가 10.1퍼센트포인트 올림.
- 같은 8개 과제 ablation에서 noise를 최종 action 대신 denoising 단계마다 넣으면 Cosmos Policy 성공률이 54.3%에서 20.1%로 내림. 유지되는 offset을 action마다 새로 뽑는 white noise로 바꾸면 43.7%로 내림.
- 공통 adapter 하나를 과제 전체에 함께 학습함. LIBERO-Plus(카메라·초기 자세·조명 등 7가지 교란을 건 LIBERO 과제 40개)에서 Cosmos Policy 성공률이 81.4%에서 89.1%로 오름. DexSuite(Allegro hand 과제 9개)에서는 Cosmos Policy 성공률이 66.5%에서 82.9%로 오름.
- 실제 UR5 로봇의 과제 3개(바나나 상자에 넣기, 큐브 3개 쌓기, 과일 3개 접시에 놓기)를 digital twin에서만 RL 학습함. 과제당 10회 실로봇 평가에서 Cosmos Policy 평균 성공률이 26.7%에서 60.0%로, π0.5는 16.7%에서 36.7%로 오름.

**한계**

과제를 많이 묶어 학습할수록 이득이 줄어듦. RoboCasa 24개 과제에서 Cosmos Policy 기준 공통 adapter는 75.5%, 과제별 adapter 24개는 81.5%임. window 선택은 simulator를 anchor 상태로 되돌리는 기능과 RL 전 rescue rate 측정에 기대므로 실로봇에서 직접 학습하기는 어려움. 실로봇 평가는 과제당 10회뿐이고 π0.5의 큐브 쌓기 성공률은 10%에서 그대로임.

**누리랩 연구와의 연결**

- VLA RL fine-tuning에서 noise를 어디에 넣어야 실제 행동이 바뀌는지 측정한 결과임. 같은 sensitivity 측정을 우리 policy에 먼저 해 보고 탐색 설계를 고르는 데 쓸 수 있음.
- base policy가 실패한 장면에서 특정 시점의 action offset만으로 성공이 회복되는지 재는 rescue rate는, failure recovery와 test-time 탐색에서 어느 시점에 개입할지 정하는 기준으로 바로 가져올 수 있음.

*대표 그림: 학습 없이 고정된 Cosmos Policy에서 noise를 넣는 위치별 success@8(8번 시도 중 한 번 이상 성공한 장면 비율)을 비교한 막대 그래프임. 초기 noise 49%, denoising 중간 noise 51%, 최종 action에 넣은 white noise 60%이고 점선은 noise 없는 base 성공률 41%임.*

---

### 5. Benchmarking and Improving Robot Policies under Timing Shifts of Uncontrolled Partners (74점)

[arXiv](https://arxiv.org/abs/2612.17541) · [PDF](https://arxiv.org/pdf/2612.17541) · [alphaXiv](https://www.alphaxiv.org/abs/2612.17541) · [프로젝트 페이지](https://worv-ai.github.io/collaparte/) · [코드](https://github.com/worv-ai/collaparte)

- **저자**: Hyeongmin Lee, Seonghu Jeon, Sunghwan Hong, Jaeyoon Jung, Suhwan Choi, Jin Hyeon Kim, Seungryong Kim, Yunsung Lee
- **분야**: Manipulation · robotics relevance 9/10 · 1차 스크리닝 68점
- **읽은 원문**: PDF 전문

> 양팔 로봇의 한 팔만 policy가 움직이고 다른 팔은 파트너로 두는 benchmark CollaParte를 만들어, 파트너가 멈추거나 속도를 바꾸면 action chunking policy가 기다리지 않고 먼저 움직인다는 것을 밝힘. 원인인 action leakage(기다리는 구간의 학습 target에 출발 동작이 미리 들어가는 현상)를 막는 방법 Fermata로 8~16초 멈춤에서 π0.5 성공률을 9.8%에서 26.6~34.2%로 올림.

**무슨 문제인가**

사람이나 다른 로봇과 함께 일하는 로봇 팔은 파트너의 속도에 맞춰 움직여야 함. 하나의 bimanual policy는 두 팔을 함께 명령하므로 박자를 맞추기 쉽지만, 팔을 따로 제어하면 파트너가 언제 다음 동작을 할지 미리 알 수 없음. 기존 협업 benchmark는 파트너의 역할, 궤적, 의도를 함께 바꾸므로 박자(timing)만의 영향을 따로 재지 못했음. demonstration으로 배운 policy가 demonstration과 다른 박자의 파트너를 따라갈 수 있는지는 확인되지 않았음.

**어떻게 푸나**

CollaParte는 RoboTwin 2.0과 조립 과제 모음 Fabrica에서 가져온 양팔 과제 10개로 만든 시뮬레이션 benchmark임. 왼팔(ego)은 평가할 policy가 움직이고, 오른팔(partner)은 기록된 궤적을 재생함. partner는 역할과 궤적은 그대로 두고, ego가 기다려야 하는 지점에서 1~2초 또는 8~16초 멈추거나 0.5배, 1.5배 속도로 움직임. ego는 머리·왼손목 카메라 영상과 왼팔 관절 상태를 받아 왼팔 관절 목표와 gripper 명령을 출력함. 저자들은 실패 원인을 action leakage로 봄: 기다리는 동안의 학습 target chunk에 기다림 뒤의 출발 동작이 이미 들어 있어, policy가 신호를 기다리지 않고 출발 시점을 추측하게 됨. Fermata는 시뮬레이터 상태 규칙으로 표시한 대기 구간 label을 써서 이를 막는 방법 세 가지임. Fermata-hold는 target chunk의 출발 동작을 정지 자세로 바꾸고, Fermata-mask는 그 부분을 loss에서 뺌. 두 방법 모두 예측한 첫 4개 action이 정지 자세이면 그것만 실행하고 다시 예측함. Fermata-gate는 policy를 그대로 두고, DINOv2 특징과 관절 상태로 대기 구간을 판별하는 이진 분류기가 팔을 붙잡아 둠.

**결과**

- 10개 과제 평균에서 π0.5의 성공률은 원래 박자 46.4%, 8~16초 멈춤 9.8%임. 시뮬레이터 상태로 partner의 신호가 올 때까지 팔을 붙잡는 oracle gate를 쓰면 46.4%로 돌아옴. policy가 할 일은 알지만 언제 출발할지를 모른다는 근거임.
- 같은 8~16초 멈춤에서 π0.5 성공률이 Fermata-hold 28.6%, Fermata-mask 26.6%, Fermata-gate 34.2%로 오름. 멈춤이 섞인 demonstration을 과제마다 52개씩 추가해 학습하면 15.8%에 그침.
- 멈춤이 1초 길어질 때 출발이 늦춰지는 비율(1이면 끝까지 기다림)이 π0.5 0.11에서 Fermata-hold 0.69로 오름. video 예측과 action을 함께 학습하는 world-action model인 FastWAM과 VPP2에서도 세 방법 모두 8~16초 멈춤 성공률을 두 배 넘게 올림.
- 실제 양팔 YAM 로봇의 과제 3개(사람이 partner를 원격 조종)에서 8초 멈춤 평균 성공률이 π0.5 22%에서 Fermata-hold 50%로 오름. 원래 박자에서는 둘 다 67%임. Stack Blocks Three에서는 25%에서 20%로 내림.

**한계**

세 방법 모두 학습 demonstration에 대기 구간 label이 있어야 하고, 시뮬레이션은 규칙으로, 실로봇은 사람이 손으로 붙임. Fermata-hold는 기다리는 법만 배우므로 1.5배 속도에서 π0.5 성공률을 39.2%에서 32.0%로 낮추고, 빠른 partner에 맞춰 서두르는 문제는 다루지 않음. 시뮬레이션은 policy가 추론하는 동안 시뮬레이터를 멈추므로 추론 latency의 영향은 재지 않았고, 역할이나 목표를 바꾸는 partner는 평가하지 않음. 실로봇 실험은 과제 3개, 조건당 20회임.

**누리랩 연구와의 연결**

- 실패를 '무엇을 할지'와 '언제 할지'로 나누고 oracle gate로 원인을 가려낸 진단 방식은 VLA failure detection·diagnosis 연구에서 그대로 쓸 수 있음.
- action chunking의 open-loop 실행이 외부 신호를 놓치는 문제는 test-time re-planning, 대기 상태를 기억하는 robot memory 연구와 이어짐.

*대표 그림: CollaParte의 시뮬레이션 과제 10개를 joint lifting, handover, division of labor, support 네 묶음으로 나눠 보여 주는 그림임. 과제마다 장면 한 장과 왼팔(ego), 오른팔(partner)이 맡는 역할이 적혀 있고, 측정 결과는 없음.*

---

### 6. Residual Velocity Steering: Adapting Frozen Flow VLAs Beyond Demonstrations (72점)

[arXiv](https://arxiv.org/abs/2612.18383) · [PDF](https://arxiv.org/pdf/2612.18383) · [alphaXiv](https://www.alphaxiv.org/abs/2612.18383)

- **저자**: Xinghua Guo, Tianxiao Bao, Xinrong Zheng, Mengyuan Zhang, Shibo He
- **분야**: VLA · robotics relevance 10/10 · 1차 스크리닝 72점
- **학회**: ICRA·IROS·RA-L 계열 양식 (추정) · 근거: IEEE 2단 양식, 10쪽
- **읽은 원문**: PDF 전문

> flow 기반 VLA를 고정한 채, 시연 3개에서 계산한 속도 보정값을 denoising step마다 더해 장면 변화에 적응시킴. LIBERO-90 과제 6개와 분포 변화 9종에서 평균 성공률이 원래 policy의 24.3%에서 52.4%로 오름.

**무슨 문제인가**

few-shot 시연은 보통 좁은 작업 공간에서 고정된 카메라로 모으지만, 실제 배치에서는 물체 배치, 시점, 조명, 센서 상태가 함께 달라짐. LoRA로 fine-tuning하면 학습 비용이 들고 예전에 익힌 기술 성능이 떨어질 수 있음. policy를 고정하고 시연 행동을 그대로 꺼내 쓰는 VINN은 시연 때의 자세에 묶여 물체 위치가 바뀌면 맞지 않음. 저자는 같은 과제 단계의 비슷한 장면끼리는 시연 행동 자체보다 고정 policy에 더해야 할 보정량이 덜 변한다고 가정함.

**어떻게 푸나**

RVS(Residual Velocity Steering)는 π0.5를 고정하고 시연 3개로 보정값 저장소(residual bank)를 만듦. 시연을 action 10개 단위 구간(stride 5)으로 자르고, 각 구간의 action chunk와 고정된 noise 표본 하나를 직선으로 이음. 이 직선의 속도는 식으로 바로 구해지므로, 10개 denoising 시점마다 이 속도와 고정 policy가 예측한 속도의 차이를 저장함. 저장 과정은 forward pass만 쓰고 gradient update나 noise inversion이 없음. 배치 때는 현재 관측의 VLM 14층 feature로 가까운 시연 구간 5개를 찾고, 매 Euler step에서 policy 속도에 가중 평균 보정값을 더함. 보정이 중간 action chunk를 옮기므로 이후 속도 예측은 현재 관측을 조건으로 다시 계산됨. 비교용 Res-Act는 같은 보정값을 decoding이 끝난 action에 한 번만 더하는 방식임.

**결과**

- LIBERO-90(시뮬레이션 조작 과제 90개 모음) 중 처음 보는 과제 6개에서 9개 분포 변화의 평균 성공률을 잼. RVS 52.4%, 시연 행동을 꺼내 쓰는 VINN 33.5%, 초기 noise를 역산하는 Noise-Inv 46.1%, 원래 policy 24.3%임.
- decoding 중 보정하는 RVS와 끝점에서 보정하는 Res-Act(49.3%)의 차이는 조건별로 짝지어 잰 평균 3.15퍼센트포인트이고, 95% 신뢰구간 [-0.56, +6.67]이 0을 포함함. 개선의 대부분은 policy 대비 보정값을 꺼내 쓰는 데서 나옴.
- 약 50M 파라미터를 학습한 LoRA-Dual은 전체 평균 60.7%로 가장 높음. 원래 policy가 어느 정도 하던 과제 3개에서는 RVS 69.3%, LoRA-Dual 65.9%로 비슷하지만, 원래 0%였던 과제 3개에서는 RVS 35.6%, LoRA-Dual 55.6%로 뒤짐.
- Franka FR3 실로봇 pick-and-place 과제 1개에서 시연 3개로 만든 bank를 붙이자 성공이 30회 중 9회에서 22회로 오름. 시연 위치, 물체 약 10cm 이동, 접시 약 10cm 이동 조건을 각 10회씩 평가함.

**한계**

외부 카메라를 돌린 조건에서는 retrieval key가 어긋나 RVS가 25.0%로 LoRA-Dual의 48.3%보다 낮고, 원래 policy가 못하는 과제에서도 gradient update를 따라가지 못함. 시뮬레이션은 π0.5 한 모델, 과제 6개, 조건당 초기 상태 10개이고, 실로봇은 과제 1개 30회뿐임. 코드 공개 여부는 본문에서 확인 불가함.

**누리랩 연구와의 연결**

- gradient 없이 시연 몇 개로 고정 VLA의 flow 생성 과정을 step마다 조정하는 test-time steering 방법임. 실패 장면에서 받은 시연 몇 개를 bank에 넣어 바로 고치는 failure recovery 구성의 baseline으로 쓸 수 있음.
- 가중치를 바꾸지 않아 bank를 끄면 기존 기술 성능(LIBERO 과제 8개, 80회 중 79회 성공)이 그대로 남음. policy 바깥에 보정값을 쌓는 robot memory 설계의 비교 대상이 됨.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. (a)는 Nominal 시연 장면과 9개 분포 변화 예시, (b)는 Noise-Inv, Res-Act, RVS가 flow 경로를 바꾸는 방식의 비교임. (c)는 offline residual bank 구축과 online 10-step 속도 합성 과정을 보여 줌.*

---

### 7. A Generalist via Latent Actions for Real-World Robot Manipulation (72점)

[arXiv](https://arxiv.org/abs/2612.18079) · [PDF](https://arxiv.org/pdf/2612.18079) · [alphaXiv](https://www.alphaxiv.org/abs/2612.18079)

- **저자**: Jung Min Lee, Kyuhwan Shim, Dowon Kim, Jisung Kim, Sihaeng Lee, Seung Hwan Kim, Jinhyung Kim, Jungwoo Lee
- **분야**: VLA · robotics relevance 10/10 · 1차 스크리닝 70점
- **읽은 원문**: PDF 전문

> 사람 영상과 로봇 영상 14.1k시간에서 비지도로 뽑은 latent action을 VLM이 예측하도록 pretraining한 VLA인 GLA(A Generalist via Latent Actions)를 만듦. 학습에 없던 두 로봇의 실제 과제 5개에서 평균 task progress 80%로 π0.5의 69%보다 높음.

**무슨 문제인가**

VLA를 일반화시키려면 다양한 장면과 과제를 담은 action label 데이터가 많이 필요하지만, 로봇 demonstration은 teleoperation 장비와 수작업 정리가 들어서 모으기 어려움. 사람 영상은 많지만 관절 명령 같은 label이 없음. 손 추적과 retargeting으로 label을 만드는 방법은 로봇마다 kinematics 정보가 필요해 여러 embodiment로 넓히기 어려움. 비지도 latent action은 이 제약이 없지만 카메라 움직임이나 배경 변화처럼 과제와 무관한 화면 변화까지 담는 문제가 있음.

**어떻게 푸나**

먼저 latent action model인 MVP-LAM v2를 두 단계로 학습함. 1단계는 frozen DINOv2 feature와 과제 문장 embedding으로 과제와 무관한 화면 변화를 담는 latent를 따로 배움. 2단계는 이 latent를 고정해 두고, 여러 카메라 시점의 latent를 self-attention으로 합치는 view-summarizing(VS) layer로 시점 공통의 latent action 하나를 만듦. 이 latent action 하나로 모든 시점의 다음 관측을 복원하게 해서 시점에 따라 달라지지 않는 동작 정보만 남도록 함. 이어서 GLA는 Qwen3.5-4B VLM과 flow matching 기반 DiT action expert로 구성됨. 입력은 여러 시점 이미지, 언어 지시, proprioception임. VLM은 MVP-LAM v2가 만든 이산 latent action 토큰 4개를 예측하고, action expert는 16 step 길이의 연속 action chunk를 출력함. latent action loss는 모든 영상에, action loss는 action label이 있는 로봇 데이터에만 걸어서 사람 영상과 로봇 데이터를 한 번에 학습함.

**결과**

- RoboLab-120(시뮬레이션에서 학습에 없던 과제 120개를 fine-tuning 없이 수행)의 성공률이 29.2%로 π0.5의 28.0%와 비슷함. MolmoSpaces(로봇 navigation·조작용 대규모 open 시뮬레이션 환경 모음) zero-shot 평가는 43.1%로 MolmoAct2의 37.7%보다 높음. LIBERO로 fine-tuning한 뒤 시각·위치 변화를 준 LIBERO-Plus 성공률은 92.9%로 MolmoAct2의 88.5%보다 높음.
- 실제 로봇 과제 5개(단일 팔 OMY 2개, 양팔 AI Worker 3개)를 과제별 demonstration으로 fine-tuning함. 평균 task progress(하위 목표 달성 비율, 과제당 10회)가 GLA 80%, π0.5 69%, MolmoAct2 51%, GR00T-N1.7 34%임. 두 로봇 모두 pretraining 데이터에 없음.
- 실로봇에서 새 카메라 시점의 task progress는 80%, 새 환경은 59%임. AI Worker 약 300시간 데이터로 post-training한 뒤 학습에 없던 과제 4개를 fine-tuning 없이 수행해 평균 80%를 보임. 이 두 실험의 baseline 수치는 그림에만 있어 본문에서 확인 불가임.
- RoboLab-120에서 pretraining 구성요소를 차례로 더함. 성공률이 pretraining 없음 20.8%, 로봇 action만 19.5%, MVP-LAM v2 latent action 추가 25.5%, 사람 영상 추가 29.2%로 바뀜.

**한계**

baseline은 각자의 공식 fine-tuning 설정을 따라서 GR00T-N1.7은 VLM을 고정하고 MolmoAct2는 LoRA를 씀. 따라서 학습 조건이 같지 않음. 실로봇 평가는 과제당 10회이고 사람이 점수를 매기며, 코드나 모델 공개 여부는 본문에 없음. 저자는 성능이 latent action 품질에 크게 달려 있고 영어가 아닌 지시는 잘 처리하지 못한다고 밝힘.

**누리랩 연구와의 연결**

- action label 없는 사람 영상을 VLA pretraining에 넣는 방식으로, 시점에 무관한 latent action을 VLM 예측 목표로 쓰는 설계임. 우리 VLA 연구에서 사람 영상 활용 baseline으로 비교할 수 있음.
- 추가 agentic 실험에서 VLM agent가 탐색 중 실패 기록을 모아 system prompt에 넣고 VLA와 scripted primitive를 골라 씀. LIBERO-Pro(LIBERO 과제의 위치·과제를 바꾼 평가)에서 평균 95%로, Claude Opus 4.6을 쓴 ASPIRE보다 높다고 보고함. ASPIRE 수치는 그림에만 있어 본문에서 확인 불가임. failure recovery와 robot memory 연구의 비교 대상이 됨.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 왼쪽 MVP-LAM v2는 세 시점 영상을 DINOv2, encoder, VS layer, vector quantization에 통과시켜 latent action 하나로 만들고 각 시점의 다음 관측을 복원함. 오른쪽 GLA는 Qwen3.5-4B VLM이 latent action을 예측하고 DiT가 noise에서 action chunk를 만드는 구조임.*

---

### 8. $Σ$-0: Learning Humanoid Dexterous Whole-Body Manipulation from Any Demonstration (72점)

[arXiv](https://arxiv.org/abs/2612.18396) · [PDF](https://arxiv.org/pdf/2612.18396) · [alphaXiv](https://www.alphaxiv.org/abs/2612.18396) · [프로젝트 페이지](https://shengyin1224.github.io/sigma0-humanoid/)

- **저자**: Sheng Yin, Rui Li, Jiabao Tang, Yingzhu Wang, Hanfang Liang, Qingyao Xu, Zibo Zhou, Jiayue Du 외 4명
- **분야**: Manipulation · robotics relevance 9/10 · 1차 스크리닝 66점
- **학회**: NeurIPS 양식 (추정) · 근거: 1단 구성, 1쪽 꼬리말 'Preprint.'
- **읽은 원문**: PDF 전문

> 휴머노이드 demonstration의 action label을 controller 명령 대신 실제로 도달한 머리·골반·손목 자세와 손끝 10개 위치로 통일해, 서로 다른 teleoperation 장치와 사람 시연, 공개 dataset을 한 policy 학습에 합침. Unitree G1 과제 3개에서 처음 teleoperation 데이터에 없던 물체의 평균 성공률이 8.3%에서 61.7%로 오름.

**무슨 문제인가**

휴머노이드 whole-body 조작 demonstration은 여러 teleoperation controller, 착용형 사람 motion capture, 공개 dataset에서 나옴. SONIC은 휴머노이드 whole-body controller이고, 그 motion token처럼 수집에 쓴 controller의 명령을 action으로 배우는 방식을 controller-native라 부름. 이 방식은 controller가 바뀌거나 갱신되면 기존 label을 그대로 쓰기 어려움. UMI(Universal Manipulation Interface) 같은 hardware-matched 방식은 수집용 gripper와 손목 카메라를 로봇에 똑같이 달아야 옮겨지고, gripper 폭만 표현해 손가락 각각의 움직임을 담지 못함. 그래서 출처가 다른 dexterous whole-body 데이터를 한 policy 학습에 모으기 어려움.

**어떻게 푸나**

Σ-0는 모든 출처의 action label을 achieved geometry(실제로 도달한 몸의 기하)로 바꿈. 이 label은 머리·root(골반)·양 손목의 자세와 손목 기준 손끝 10개 위치임. 로봇 데이터는 측정된 관절값의 forward kinematics로, 사람 데이터는 Vision Pro와 VIVE tracker의 추적값으로 계산함. policy는 고정된 V-JEPA 2.1 encoder와 ACT(Action Chunking with Transformers) 계열 Transformer로 구성됨. policy는 머리 카메라 이미지 한 장과 현재 기하 상태를 받아 다음 100 step(30Hz에서 약 3.3초)의 기하 목표를 출력함. 학습 때는 손끝 예측을 예측 손목 자세와 합성해 장면 좌표에서 오차를 재고, 잡기·놓기 전환 전후 0.3초 구간에 가중치 5배를 줌. 실행은 머리·root·양 손목 4개 기준점을 따르도록 한 번 fine-tuning한 whole-body controller(ScaleBFM) 하나와 손끝 목표를 푸는 hand IK가 모든 과제와 출처에 공통으로 맡음. 추론·추적 지연으로 새 chunk의 앞부분은 이미 지난 시점이 되므로, 그 구간을 버리고 현재 상태와 가장 잘 이어지는 지점부터 섞어 이어 붙임. 손목이 예측만큼 움직이지 못하는 상태가 1초 이어지면 chunk를 더 오래 실행하도록 최소 실행 비율을 올림.

**결과**

- Unitree G1 실로봇 과제 3개(병 집기, 바구니 옮기기, 가방 집기)에서 SONIC teleoperation 50개에 사람 시연 100개와 ScaleBridge teleoperation 50개를 더함. 처음 데이터에 있던 물체의 평균 성공률이 53.3%에서 83.3%로, 없던 물체는 8.3%에서 61.7%로 오름(칸마다 20회).
- 같은 200개 데이터를 쓰되 root 기준점·geometry supervision·chunk 연결이 없는 HAT interface(상반신 조작용으로 머리·손목·손끝 기준점을 쓰는 기존 방식)는 평균 11.7%(있던 물체)와 10.0%(새 물체)에 그침. SONIC token을 그대로 배우는 방식은 SONIC 데이터 50개만 쓸 수 있고 평균 20.0%와 6.7%임.
- 공개 dataset만으로 학습하고 이 로봇의 시연 없이 바로 배포한 과제 5개에서 성공률 65~100%를 보임. 공개 휴머노이드 시연 dataset ω-HOME으로 한 과제 4개 평균은 76.3%이고, 같은 데이터로 학습한 SONIC token 방식은 22.5%임. Dex3 세 손가락 손으로 한 물 따르기는 65%임.
- ablation(병·바구니·가방, 20회씩)에서 root를 빼면 바구니가 100%에서 10%로, 가방이 60%에서 0%로 내려감. 손끝 대신 엄지-검지 간격 1차원만 쓰면 20%, 20%, 0%가 되고, chunk 연결을 빼면 병이 90%에서 50%로 내려감.

**한계**

모든 평가는 Unitree G1 한 기종에서 칸마다 20회이고, 사람 시연의 이득은 로봇 데이터가 50개뿐인 조건에서만 보였음. 같은 개수의 단일 출처 데이터와 비교한 실험은 없음. root 자세를 재려고 외부 VIVE tracker가 필요하고, policy가 현재 프레임 한 장만 보므로 여러 단계 과제는 첫 단계(스테이플러 첫 배치)까지만 평가함.

**누리랩 연구와의 연결**

- controller 명령 대신 측정된 기하를 action으로 쓰는 설계는, 여러 로봇과 사람 데이터를 하나의 VLA 학습에 모을 때 action space를 정하는 기준으로 쓸 수 있음. dexterous manipulation 데이터 수집 계획에서 비교 대상이 됨.
- 실행 중 예측 이동량과 실제 이동량을 비교해 멈춤을 감지하고 실행을 늘리는 규칙은 단순한 형태의 failure detection·recovery임. 이 주제 연구에서 baseline으로 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 방법 구조와 데이터 흐름을 그린 개념도임. 위쪽은 기존 hardware-matched(UMI)와 controller-native(SONIC) 방식을 보여 줌. 아래쪽은 공개 dataset(ω-HOME, Unitree)과 로컬 데이터(SONIC, ScaleBridge, 사람 AVP)가 기하 policy와 고정 controller 하나로 들어가는 흐름임. 그 결과로 공개 데이터 zero-shot 과제 5개 중 3개와 로컬 과제 3개의 로봇 실행 장면을 오른쪽에 둠.*

---

### 9. Imagine Beyond, Plan the Next: Future-Context Planning with Latent World Models (70점)

[arXiv](https://arxiv.org/abs/2612.18243) · [PDF](https://arxiv.org/pdf/2612.18243) · [alphaXiv](https://www.alphaxiv.org/abs/2612.18243)

- **저자**: Zichen Ai, Shaobo Yang, Yuhao Sun, Hongtong Li, Ziyang Ma, Jiatong Du, Shixian Wang, Bin Fang
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 68점
- **읽은 원문**: PDF 전문

> latent world model로 계획할 때, 먼저 목표까지 가는 중간 미래 상태 몇 개를 예측하고 이를 고정한 채 바로 다음 subgoal을 생성하는 방식 FCP를 제안함. 실제 로봇 PushT(T자 블록을 목표 자세로 미는 과제) 50회에서 FCP-Generated의 성공률이 78%로, 기존 subgoal 생성 방법 SAGE의 20%보다 높음.

**무슨 문제인가**

latent world model은 행동 결과를 압축된 latent 공간에서 예측해 시각 목표로 가는 행동을 최적화함. 과제가 길어지면 긴 rollout에서 예측 오차가 쌓이고, 짧은 horizon에서 먼 최종 목표와 맞추는 cost는 중간 행동을 제대로 이끌지 못함. SAGE 같은 기존 방법은 가까운 subgoal을 생성해 이 문제를 줄이지만, 그 subgoal에 도달한 뒤에도 과제를 계속 진행할 수 있는지는 따지지 않음. 저자들은 다음 목표를 고를 때 남은 과제가 어떻게 이어질지를 함께 고려해야 한다고 봄.

**어떻게 푸나**

FCP(Future Context Planning)는 고정된 encoder, 고정된 world model 위에 두 개의 flow matching 생성 모델을 얹은 closed-loop 계획 구조임. 첫 모듈 FCG(Future Context Generator)는 현재 관측과 최종 목표를 입력받아, subgoal과 최종 목표 사이에 고르게 놓인 미래 latent 상태 3개를 한꺼번에 생성함. 둘째 모듈 FGSS(Future-Guided Subgoal Solver)는 별도 가중치를 가지며, 이 미래 상태들을 고정 조건으로 두고 10 step 뒤의 subgoal latent를 생성함. 미래 상태는 attention 입력과 마지막 두 Transformer block의 feature 주입으로 subgoal 생성의 매 velocity 계산에 들어감. 미래 상태와 subgoal을 8번 따로 샘플링해 얻은 subgoal의 평균을 target으로 삼음. 이어서 고정된 action prior가 초기화한 CEM(cross-entropy method: 행동 후보를 뽑고 상위 후보로 분포를 다시 맞추는 최적화)이 world model 예측 상태와 target의 latent 거리로 행동 후보를 고름. 행동 일부를 실행한 뒤 새 관측으로 미래 상태와 subgoal을 다시 생성함. FCP-True는 FGSS를 demonstration의 실제 미래로 학습한 변형이고, FCP-Generated는 FCG가 생성한 미래로 학습한 변형임.

**결과**

- PushT(T자 블록을 목표 자세로 미는 시뮬레이션 과제) 전체 과제 440개의 성공률은 FCP-True 86.82%임. 가장 강한 외부 baseline CoGHP(latent subgoal과 행동을 차례로 생성하는 기존 방법)는 68.18%, SAGE는 46.59%임. 모든 방법은 같은 LeWM(픽셀에서 encoder와 latent predictor를 함께 학습한 world model)과 CEM 제어기를 씀.
- 미래 상태를 쓰지 않는 Subgoal-Only는 54.32%, 미래와 subgoal을 하나의 flow로 함께 생성하는 Joint는 80.23%임. 미래를 먼저 완성하고 subgoal을 따로 푸는 분리 구조가 같은 파라미터 규모에서 가장 높았음.
- LIBERO Scene2(시뮬레이션 조작 장면)에서 FCP-Generated 성공률은 70.67%로 SAGE의 48.67%보다 높음. 시각 navigation 과제 FourRoom의 목표 거리 100 step 조건에서는 FCP-True가 100%, H-JEPA(거친 예측을 하위 계획의 target으로 쓰는 기존 계층 world model 방법)가 26%임.
- ARX X5 팔로 하는 실제 PushT 50회에서 FCP-Generated는 39회(78%) 성공함. Joint는 25회(50%), Subgoal-Only는 13회(26%), SAGE는 10회(20%)임.

**한계**

실험은 모두 offline demonstration 데이터로 학습했고, 실로봇 평가는 PushT 한 과제뿐임. FourRoom의 목표 거리 125 step 조건에서는 FCP도 52~54%에 그침. 위 H-JEPA와 다른 world model인 Hamiltonian JEPA(지각 표현과 제어 표현을 나누는 JEPA)와 붙이면 PushT 전체 과제 성공률이 66.14%로 내려가 world model 표현에 따라 효과가 달라짐. 본문에 코드 주소는 적혀 있지 않음.

**누리랩 연구와의 연결**

- world model 기반 test-time planning에서 subgoal을 고를 때 예측된 미래 상태를 조건으로 쓰는 구조임. long-horizon manipulation의 inference-time planning 연구에서 비교 대상으로 쓸 수 있음.
- 미래 상태를 바꿔 넣으면 같은 목표로 가는 경로가 달라지는 결과가 있어, 실패한 경로를 다른 미래 상태로 다시 계획하는 failure recovery 실험에 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 개념도임. latent 공간에서 예측된 미래 상태(보라색, PushT 장면 사진)가 noise에서 subgoal로 가는 생성 흐름을 이끄는 모습을 그림. 미래 조건을 받은 흐름은 목표 z_goal과 맞는 subgoal(주황색)에 닿고, 받지 않은 흐름은 맞지 않는 subgoal(하늘색)로 빠짐.*

---

### 10. LiveSpace: Online Spatial Memory and Real-Time Reasoning for Streaming Spatial Intelligence (70점)

[arXiv](https://arxiv.org/abs/2612.18693) · [PDF](https://arxiv.org/pdf/2612.18693) · [alphaXiv](https://www.alphaxiv.org/abs/2612.18693) · [프로젝트 페이지](https://youngbeomyoo.github.io/LiveSpace/)

- **저자**: Youngbeom Yoo, Seoung Wug Oh, Seon Joo Kim
- **분야**: Embodied AI · robotics relevance 8/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> 1인칭 영상이 들어오는 동안 물체의 3D 위치와 카메라 궤적을 기억에 쌓고, 질문마다 필요한 구간의 frame과 공간 기억만 골라 고정된 MLLM에 넣는 학습 없는 틀을 제안함. 같은 Qwen3.5-9B에서 OVO-S-Bench 정확도가 균등 32 frame의 46.00%에서 53.88%로 오름.

**무슨 문제인가**

웨어러블 비서나 로봇은 계속 들어오는 영상을 보다가 아무 때나 들어오는 공간 질문에 답해야 하고, 지금 시야에 없는 물체도 물어봄. 질문마다 지난 영상 전체를 MLLM에 넣는 것은 비용이 커서 할 수 없음. 그래서 흔히 frame을 균등하게 뽑는데, 이러면 잠깐 보인 장면을 놓치고 frame 수를 늘려도 정확도는 거의 오르지 않음. 관련 frame을 찾아 넣더라도 시점이 바뀐 뒤의 물체 위치 관계는 몇 장의 frame만으로 복원하기 어려움.

**어떻게 푸나**

LiveSpace는 두 단계로 동작하며, 어느 모델도 새로 학습하지 않음. 첫째, 영상이 들어오는 동안 depth·pose 추정 모델 DA3(Depth Anything 3), 물체 검출 모델 YOLOE, 장면 caption(Qwen3.5-2B), embedding 모델이 병렬로 돌아 기억을 갱신함. 기억은 세 가지임: 3D 위치와 머문 구간(stay) 이력을 가진 물체 사전, 초당 카메라 pose와 방문 장소, 초당 caption과 frame embedding으로 된 시간 색인. 둘째, 질문이 오면 고정된 MLLM이 영상을 보지 않고 질문만 읽어 무엇을 알아내야 하는지와 쓸 근거 종류를 정하는 계획(plan)을 씀. 이어 embedding 유사도로 후보 구간을 뽑고 MLLM이 그중 최대 3개를 골라 최대 32 frame을 가져옴. 공간 기억에서는 지금 카메라 pose 기준 물체 방향·거리 같은 글이나 bird's-eye-view 지도를 만듦. 마지막으로 frame, caption, 공간 기억 글을 12k token 예산 안에 묶어 같은 MLLM이 답을 고름.

**결과**

- OVO-S-Bench(스트리밍 영상 공간 추론 질문 1,722개를 현재 시야 인식부터 탐색 공간 지도화까지 4단계로 나눈 benchmark)에서 정확도가 같은 Qwen3.5-9B에 균등 32 frame을 넣은 경우의 46.00%에서 53.88%로 오름. 균등 128 frame은 20.0k token을 쓰고도 45.91%임.
- UCS-Bench(1인칭 장시간 영상의 사용자 기준 공간 질문 8,114개)에서 46.8%로, 같은 backbone에 기존 기억 방식 DAAAM·ReMEmbR을 붙인 경우(각 41.5%)와 GPT-5(43.7%)보다 높음. 사람 정확도는 91.0%임.
- frame을 고정하고 공간 기억만 더했을 때 OVO-S-Bench 정확도가 47.35%에서 53.88%로 오름. 정답 구간 frame을 주는 Oracle에서도 공간 기억을 더하면 51.66%에서 55.13%로 오름.
- 평균 응답 시간은 UCS-Bench 1.25초, OVO-S-Bench 0.98초로 균등 32 frame(0.47초, 0.35초)보다 김. 기억 구축은 H200 GPU 한 장에서 영상 속도를 따라감.

**한계**

평가는 두 영상 질의응답 benchmark뿐이고 실제 로봇이 이 기억으로 행동하는 실험은 없음. depth·pose 추정이나 검출이 틀리면 기억에 그대로 들어가며, 부록 사례에서 거리는 맞아도 방향이 크게 틀린 경우가 나옴. 기억을 지우지 않아 영상이 길어질수록 지도 생성이 느려지고, 가장 긴 영상에서는 수 초가 걸림.

**누리랩 연구와의 연결**

- 물체 단위 3D 위치 이력과 시간 색인을 함께 두는 구조라 robot memory와 scene graph 기반 질의 연구의 비교 대상이 됨. 시야 밖 물체 위치를 사용자 기준으로 바꿔 주는 readout은 VLA의 입력 문맥으로 바로 시험해 볼 수 있음.
- 질문만 보고 근거 종류를 먼저 고르는 plan 단계는 test-time에 필요한 기억만 꺼내는 방식으로, failure 진단 시 과거 구간을 찾는 용도에도 옮겨 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 개념도임. 위쪽은 778초 부엌 영상의 우유병 질문과 선택된 근거 구간, 왼쪽은 물체 사전·궤적·시간 색인으로 된 기억 구축, 오른쪽은 계획·검색·답변 순서로 정답(Two bottles)을 고르는 과정을 보여 줌.*

---

### 11. Practice to Recover, Learn to Practice: Recursive Self-Improvement of Assembly Recovery through Real-to-Sim Practice (68점)

[arXiv](https://arxiv.org/abs/2612.18043) · [PDF](https://arxiv.org/pdf/2612.18043) · [alphaXiv](https://www.alphaxiv.org/abs/2612.18043) · [프로젝트 페이지](https://repract.github.io/)

- **저자**: Zhiling Chen, Jingzhan Ge, Guanxiang Jing, Ruimin Chen, Mohsen Imani, Farhad Imani
- **분야**: Manipulation · robotics relevance 9/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> 정밀 조립에서 남은 실패를 laser로 측정하고, 그 실패를 재현하는 simulation 조건을 골라 coding agent가 recovery program을 연습하게 함. Isaac Sim에서 연습하고 MuJoCo에서 평가한 6개 조립 과제 평균 성공률이 가장 강한 baseline의 52.3%에서 71.7%로 오름.

**무슨 문제인가**

정밀 조립에서는 부품이 기울거나 덜 끼워진 채로 끝나도 RGB 영상으로는 성공처럼 보일 수 있음. 이런 실패를 성공으로 잘못 판정하면 그 실패는 이후 학습에서 빠짐. simulation에서 recovery를 연습시키려 해도, 실제로 아직 일어나는 실패와 현재 recovery program이 못 푸는 상태를 골라 연습시켜야 효과가 있음. 기존 agent 기반 self-improvement는 program은 고치지만, 연습 장면을 만드는 방식을 실제 실패 기록에 맞춰 바꾸지는 않음.

**어떻게 푸나**

RePract(Practice to Recover, Learn to Practice)는 coding agent가 simulation에서 만든 기본 조립 program π0(VLA π0와 무관)를 고정하고, 별도의 recovery program만 라운드마다 고침. 각 라운드에서 조립이 끝나면 두 번째 팔의 laser profiler가 부품의 높이, 기울기, 옆 방향 어긋남을 잼. 완료가 확인되지 않으면 recovery를 실행하고, 남은 실패는 실패 유형(class)과 초기 배치와 함께 기록됨. 다음으로 마찰, gripper 강성, 카메라 오차 등을 바꾼 simulation 후보를 만들고, 기록된 배치에서 돌린 결과의 실패 유형 분포가 실제와 가장 비슷한 후보를 고름. 고른 simulation에서 배치를 조금씩 바꿔 π0를 돌려 recovery가 필요한 상태를 모으고, 현재 program이 못 푸는 상태를 우선해 연습 상태 16개를 뽑음. 서로 독립인 coding agent 3개가 같은 예산으로 program을 고치고, 따로 둔 simulation 상태에서 가장 많이 성공한 후보를 다음 라운드에 씀. 끝으로 연습 상태마다 새로 풀렸는지(0 또는 1)와 그 실패 유형의 실제 발생 비율이 줄어든 정도를 곱함. 이를 simulation 후보별로 평균한 practice credit으로 매개변수 sampling을 갱신함. 실제 실패를 재현하는 후보가 없으면 매개변수 범위를 넓힘.

**결과**

- 6개 정밀 조립 과제(기어 맞물림, 베어링·부싱·축 삽입, 덮개·판 조립, 간극 최소 25µm)를 Isaac Sim에서 연습하고 따로 만든 MuJoCo에서 과제당 50개 배치로 평가함. 평균 성공률이 RePract 71.7%, simulation 연습으로 조립 program을 다듬는 agent 방법 ASPIRE에 직접 recovery를 붙인 경우 52.3%, recovery 없는 ASPIRE 45.0%임. 다만 축 삽입(22/50 대 23/50)과 판 조립(24/50 대 28/50)에서는 가장 강한 baseline보다 낮음.
- 라운드가 진행되면서 같은 50개 배치의 평균 성공률이 45.0%(R0)에서 63.0%, 66.0%, 71.7%(R3)로 오름. 대부분의 상승은 첫 라운드에서 나옴.
- 기어 맞물림 과제에서 연습 생성기를 고정한 경우와 비교함. 고정 생성기는 이미 풀리는 평평한 상태만 만들어 미해결 연습 상태가 0/16이고, RePract는 2라운드 12/16, 3라운드 13/16임. 기본 program 실패 13건 중 recovery 수는 2라운드에 고정 생성기 3건 대 RePract 5건, 3라운드에 5건 대 6건임.
- 실제 xArm6 두 대에서 recovery 연습 한 라운드 뒤 과제당 10회 평가함. 기어 맞물림 8/10, 덮개 조립 10/10이고, recovery 없는 ASPIRE는 2/10과 1/10, CaP-Agent0는 둘 다 0/10임.

**한계**

주 결과는 sim-to-sim이며, 실로봇은 과제 2개에 과제당 10회뿐이고 직접 recovery를 붙인 baseline과는 실로봇에서 비교하지 않음. 생성기 ablation은 한 과제에서 각 1회 실행이고 차이가 13건 중 1~2건이라, 생성기 갱신의 효과는 약하게만 보임. 방법은 산업용 laser profiler와 CAD 모델, 기준 형상을 전제로 하고, 부품이 조립 위치를 벗어나 탁자에 놓이거나 뒤집히는 실패는 대부분 다루지 못함. 코드 공개 여부는 본문에서 확인 불가임.

**누리랩 연구와의 연결**

- laser 검사로 실패 유형을 뽑고 그 분포로 simulation을 골라 recovery를 학습시키는 구조임. failure detection과 recovery를 한 루프로 묶는 연구의 비교 대상이 됨.
- RGB-D verifier가 실패 165개 중 8개를 놓치고 laser 검사는 0개를 놓쳤다는 결과는, 영상 기반 성공 판정의 한계를 보일 때 근거로 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 RePract의 방법 구조를 그린 그림임. 위쪽은 coding agent가 simulation에서 기본 program π0를 만드는 단계임. 아래쪽은 실제 배치와 laser 검사, 실패 유형 매칭, 독립 agent 3개의 recovery 학습, 연습 생성기 갱신으로 이어지는 한 라운드를 보여 줌.*

---

### 12. Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot (68점)

[arXiv](https://arxiv.org/abs/2612.18668) · [PDF](https://arxiv.org/pdf/2612.18668) · [alphaXiv](https://www.alphaxiv.org/abs/2612.18668)

- **저자**: Thinker Team, Peng Gao, Jichao Jiao, Wenhao Li, Chen Liao, Daqin Luo, Baiyu Pan, Xiao Ren 외 4명
- **분야**: Embodied AI · robotics relevance 9/10 · 1차 스크리닝 68점
- **읽은 원문**: PDF 전문

> 추론 agent가 VLA의 후보 행동을 world model로 미리 영상 예측해 보고 고르게 하고, 실행 기록으로 기억과 모델을 함께 고치는 휴머노이드용 harness를 만듦. RoboDojo 10개 과제 성공률이 π0.5 단독 25%에서 45%로 오름.

**무슨 문제인가**

GPT-6-Astra 같은 대형 모델이 로봇 skill을 불러 쓰는 robot-use agent 연구는 대부분 시뮬레이션의 로봇팔 조작에 머물러 있음. 긴 과제에서는 모델 호출과 token이 많이 들고, 예전 실행에서 얻은 정보를 context에 계속 담아 두기 어려움. 휴머노이드에서는 걷기·자세 바꾸기와 손끝 조작을 한 체계 안에서 이어 줘야 하는데, 기존 motion 기반 시스템은 정밀한 손 조작 근거가 적음.

**어떻게 푸나**

Thinker-RSI(RSI: Recursive Self-Improvement, 실행 기록으로 시스템을 스스로 고치는 과정)는 세 층으로 나뉨: S2는 GPT-6-Astra 기반 추론 agent, S1은 skill 모음, S0는 실시간 제어기임. S1에는 손 조작용 VLA(π0.5)와 WAM(world action model, 행동을 넣으면 미래 영상을 예측하는 모델), 전신용 Whole-Body VLA와 text-to-motion 생성기, SAM 3·RGB-D 위치 추정 같은 인식 도구가 들어감. 조작 단계에서는 VLA가 24단계짜리 행동 후보 K개를 내고, S1의 WAM인 Thinker-WM이 각 후보의 미래 RGB(-D) 영상을 예측함. S2는 예측 영상을 비교해 후보 하나와 몇 단계까지 실행할지를 고르고, S0가 실행한 뒤 실제 관측으로 진행을 확인함. Harness RSI는 실행 기록에서 뽑은 검증 기준과 복구 전략을 HMR(Historical Memory Reuse, 과제별·일반 경험과 성공 구간을 저장하는 기억)에 넣음. Policy RSI는 검증된 성공 구간으로 VLA를, 행동과 뒤따른 관측 쌍으로 WAM을 다시 학습함. 전신 동작은 장면 기하에서 걸을 거리·골반 높이 같은 수치 조건을 뽑아 text-to-motion 생성기 ARDY로 motion을 만듦. 이를 GMR(General Motion Retargeting)로 로봇 관절에 retarget한 뒤 추종 제어기 SONIC이 실행함.

**결과**

- RoboDojo(시뮬레이션 양팔 gripper 조작 benchmark) 10개 과제, 과제당 10회 시행에서 RGB-D 예측 영상으로 후보를 고르는 설정의 성공률은 45%임. π0.5 단독은 25%, GPT-6-Astra 직접 제어는 13%, 예측 없이 VLA 제안만 검토하면 29%임.
- 같은 benchmark의 과제 2개(그릇 쌓기, 공 붓기) 20회에서 Harness RSI를 더하면 성공률이 60%에서 80%로, Policy RSI까지 더하면 90%로 오름. 성공 episode당 S2 token은 140만에서 58만으로 줄어듦.
- DexJoCo(Allegro 손 시뮬레이션 조작 과제 6개)에서 RGB 예측 검토의 평균 성공률은 65.0%임. 예측 없는 VLA 검토는 55.0%, π0.5 단독은 51.3%임. π0.5 단독은 과제당 100회, 검토 설정은 대부분 과제당 10회 시행한 값임. 성공 episode당 시간은 예측 없는 VLA 검토 10.3분에서 RGB 예측 검토 48.1분으로 늘어남.
- 실제 바퀴형 양팔 로봇 Cruzr S2의 공작물 고정대 거치 과제에서 20회 중 17회 성공함. 개발 첫 반복과 마지막 반복을 비교하면 과제당 추론 agent(S2) token이 약 1,000만에서 약 40만으로 줄어듦.

**한계**

검토 설정의 시행 수가 대부분 과제당 10회이고, RSI 효과는 RoboDojo 과제 2개와 DexJoCo 실패 21건 재실행에서만 보였음. DexJoCo 복구 실험의 HMR 검증 기준은 같은 실패 episode에서 뽑은 뒤 같은 seed로 다시 돌린 것이라 새 상황으로의 일반화는 보이지 않음. 휴머노이드(Walker C1) 전신 loco-manipulation 결과 수치는 제공된 본문에서 확인 불가임. 카드에 옮긴 실로봇 수치는 바퀴형 양팔 로봇 Cruzr S2의 과제 하나뿐이고, 코드 공개 주소는 본문에 없음.

**누리랩 연구와의 연결**

- 행동 후보마다 world model 예측 영상을 만들어 agent가 고르는 구조는 test-time optimization과 실패 사전 감지 연구에서 비교 대상으로 쓸 수 있음. 예측 영상과 실제 실행이 어긋나면 S2가 추가 검토를 하게 하는 Drift-Aware Review는 failure detection 신호로 바로 이어짐.
- 실패와 복구 기록을 검증 기준으로 정리해 다시 꺼내 쓰는 HMR은 robot memory 연구와, 복구 구간으로 VLA를 다시 학습하는 Policy RSI는 failure recovery 데이터 수집 연구와 연결됨.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 위에서부터 S2 Thinker Agent, S1 Skill Library(조작·이동 조작·인식 skill), S0 실행·제어, 로봇 과제 4종이 쌓여 있고, 위쪽 Harness RSI와 아래쪽 Policy RSI 화살표가 전체를 감싸는 두 개선 루프를 나타냄.*

---

### 13. Learning Stable Visual Tokens for Predictive Robot Control (64점)

[arXiv](https://arxiv.org/abs/2612.18040) · [PDF](https://arxiv.org/pdf/2612.18040) · [alphaXiv](https://www.alphaxiv.org/abs/2612.18040) · [코드](https://github.com/heeseokjung/disco-vid)

- **저자**: Heeseok Jung, Soo-Kyoung Sohn, Minjae Won, Kun Hoon Kim, Eun-Sol Kim
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 66점
- **학회**: AAAI 2027 채택 · 근거: comments에 "Accepted to AAAI 2027"
- **읽은 원문**: PDF 전문

> video prediction용 visual tokenizer가 인접 frame에 서로 다른 token을 붙이는 문제를 contrastive 학습으로 줄임. 같은 autoregressive predictor에서 tokenizer만 바꿔 VP2 조작 과제에서 예측 영상으로 계획한 종합 점수를 0.50에서 0.71로 올림.

**무슨 문제인가**

video prediction 기반 로봇 계획은 예측 frame에서 물체가 바뀌거나 깜빡이면 계획이 틀어져 실행이 실패함. 기존 연구는 이 오류를 temporal predictor의 한계로 보고 predictor 구조를 키우는 데 집중함. 저자들은 원인의 하나를 tokenizer에서 찾음. frame 복원만 보고 학습한 tokenizer는 거의 같은 장면에도 인접 frame마다 다른 token을 붙이고, 이 흔들림이 predictor가 배울 시간 변화에 불필요한 불확실성을 더함.

**어떻게 푸나**

Disco-Vid는 latent가 codebook 벡터별로 잘 갈리도록 contrastive loss로 학습한 tokenizer와 autoregressive predictor를 묶은 video prediction 시스템임. 저자들은 먼저 tokenizer latent에 Gaussian mixture model을 맞추고, 각 latent가 어느 성분에 속하는지의 posterior entropy로 mode 겹침 정도를 잼. 인접 frame 사이 같은 위치 token 일치율과 token 사용 분포의 Jensen-Shannon divergence로 token 안정성도 잼. 비교한 tokenizer들에서 mode 겹침이 작을수록 token이 안정되고 예측 품질도 높았음. 이에 맞춰 각 latent가 배정된 codebook 벡터에는 가깝고 나머지 codebook 벡터와는 멀어지도록 InfoNCE loss를 더함. 모든 latent가 code 하나로 몰리는 것을 막으려고 codebook 벡터끼리 직교하도록 하는 regularizer를 같이 씀. 예측 단계에서는 이 tokenizer(ViT encoder·decoder, VQ bottleneck)가 frame마다 token을 만듦. autoregressive Transformer가 과거 frame token과 언어 지시 또는 action을 받아 다음 frame의 token 전체를 한 번에 예측하고, decoder가 이를 이미지로 되돌림.

**결과**

- VP2(예측 영상으로 MPPI 계획을 돌려 RoboDesk 탁상 조작 7개 과제 성공률을 재는 benchmark)의 종합 점수를 비교함. 같은 autoregressive 구조에 일반 VQ-VAE tokenizer를 쓴 MAGE는 0.50이고, 제안 tokenizer로 바꾸면 0.71임. 수백만 궤적으로 사전학습한 iVideoGPT보다도 종합 점수가 높다고 보고함. 시드 3개 평균임.
- 같은 구조에서 tokenizer 학습법만 바꾼 CATER-GEN-v2 데이터 비교에서 인접 frame token 일치율이 VQ-VAE 0.41에서 0.70으로 오름. 생성 PSNR은 33.95에서 34.41로 오르고, 복원 PSNR은 43.29 대 43.28로 유지됨.
- CATER-GEN-v2(합성 장면 초기 frame과 문장 지시로 물체 이동 영상을 만드는 과제, 128×128)에서 영상의 시간 일관성을 보는 STREAM-F가 MAGE 0.48, Disco-Vid 0.998임.
- 실제 로봇 영상인 Bridge에서는 생성 PSNR이 기존 diffusion 기반 방법 TIV-Diffusion 17.85, Disco-Vid 18.30으로 차이가 작음.

**한계**

제어 성능은 64×64 시뮬레이션 VP2에서만 쟀고 실로봇 제어 실험은 없음. 저자도 open drawer, open slide처럼 접촉 부위가 좁은 과제에서는 성능이 낮다고 밝힘. mode 겹침과 예측 품질의 관계는 tokenizer 4개 비교에서 보인 상관이고, InfoNCE만 쓰면 codebook 사용률이 35.9%로 내려가 regularizer에 기대는 구조임.

**누리랩 연구와의 연결**

- world model 기반 visual planning에서 오류 원인을 predictor가 아니라 tokenizer 쪽에서 찾은 사례임. world model rollout으로 failure를 예측하거나 test-time planning을 할 때 token 안정성 지표(인접 frame token 일치율)를 진단 도구로 쓸 수 있음.
- 예측 영상에서 물체 정체성이 바뀌는 현상을 줄이는 방법이라, object-centric 표현을 쓰는 world model과 비교할 기준선이 됨.

*대표 그림: RoboDesk의 Open Slide 과제 한 건을 두 모델로 비교한 예시 그림임. 왼쪽에 현재·목표 상태, 가운데에 미래 예측 frame 3장, 오른쪽에 실행 결과가 있음. 위 줄의 기존 video prediction 모델 SVG'은 예측 중 슬라이드 영역이 흐트러지고 실행이 실패하며, 아래 줄 Disco-Vid는 슬라이드가 열리는 예측과 함께 실행에 성공함.*

---

### 14. Fast Inference, Better Generalization: Region-Aware Supervision for World Action Models (60점)

[arXiv](https://arxiv.org/abs/2612.18449) · [PDF](https://arxiv.org/pdf/2612.18449) · [alphaXiv](https://www.alphaxiv.org/abs/2612.18449)

- **저자**: Xiaoyang Liu, Xi Ye, Mengfei Xia, Jun Zhu
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 70점
- **읽은 원문**: PDF 전문

> 추론 때 미래 영상을 만들지 않는 world action model인 Fast-WAM을, 학습 때만 로봇·작업 물체 영역의 영상 loss 비중을 높여 fine-tuning함. 모델 크기와 추론 계산은 그대로 두고 LIBERO-Plus 성공률을 50.25%에서 58.67%로 올림.

**무슨 문제인가**

WAM(world action model)은 미래 영상 예측과 로봇 행동 예측을 함께 학습하는 모델임. Fast-WAM은 미래 영상을 학습 때 supervision으로만 쓰고, 추론 때는 현재 관측 feature만으로 행동을 만들어 빠름. 그러나 관측·언어·배경 등을 흔드는 LIBERO-Plus에서는 성공률이 50.25%로, 미래를 생성해 쓰는 변형들(71.10%, 71.57%)보다 크게 낮음. 저자들은 추론 비용을 늘리지 않고 이 차이를 줄이는 방법을 찾음.

**어떻게 푸나**

저자들은 먼저 LQG(linear-quadratic-Gaussian) 장난감 환경에서 원인을 살핌. 관측에는 행동과 관련된 상태와 무관한 nuisance 상태가 섞이고, 4차원 bottleneck encoder가 행동과 미래 target을 함께 예측함. 미래 target에서 행동 관련 상태의 비중 α만 바꾸고 분포·입력·행동 label은 고정함. 이 결과를 실제 영상에 옮긴 것이 RAS-WAM(Region-Aware Supervised WAM)임. Grounding DINO와 SAM 2로 로봇과 과제 물체의 mask를 얻고, 나머지 화소를 배경 영역으로 둠. 영상 flow-matching loss를 두 영역 안에서 각각 정규화해 영역 크기가 loss 비중을 정하지 않게 함. 그다음 로봇·물체 영역에 α_reg, 배경 영역에 1-α_reg 비중을 줘 섞음. mask는 학습 loss에만 쓰이고 입력, 영상 target, 행동 loss, 추론 경로는 바뀌지 않음.

**결과**

- LQG 실험에서 미래 target을 nuisance만에서 행동 관련 상태만으로 바꾸면 행동 예측 오차(conditional Gaussian KL)가 43.19% 줄어듦. 5개 seed 모두에서 줄어듦.
- LIBERO-Plus(LIBERO 과제에 카메라·조명·배경·언어 등 7종 교란을 건 일반화 benchmark)에서 성공률이 Fast-WAM 50.25%에서 58.67%로 오름. 7개 교란 범주 모두 오르고, 호출당 3.74 TFLOPs와 약 255ms latency는 유지됨.
- 같은 loss를 미래를 생성하는 변형에 붙이면 효과가 작음. FastWAM-IDM은 71.10%에서 73.21%로, FastWAM-Joint는 71.57%에서 71.68%로 오름. RAS-WAM 자체는 미래 mask 예측을 더한 WAM인 MaskWAM(67.30%)보다 낮지만 latency는 MaskWAM의 약 2.6분의 1임.
- RoboTwin(양팔 조작 시뮬레이션) 5개 과제, 처음 보는 지시문에서 평균 성공률이 82.20%에서 86.60%로 오름. 과제당 평가는 100회이고 5개 중 2개 과제는 변화가 없음.

**한계**

모든 WAM 실험은 시뮬레이션뿐이고 실로봇 결과는 없음. 영역 mask는 행동 관련성의 근사이고, LQG 장난감 모델은 diffusion 학습을 그대로 재현하지 않는다고 저자도 밝힘. 평균 성공률은 α_reg=1이 가장 높았지만, 저자는 LIBERO의 어려운 Goal·Long suite(목표 조건 과제와 장기 과제 묶음)에서 더 나은 0.75를 골랐음. 학습 seed 반복에 따른 성공률 편차는 본문에서 확인 불가임. 코드 공개 주소는 본문에 없음.

**누리랩 연구와의 연결**

- world model을 추론 때 돌리지 않고 학습 신호로만 쓰는 VLA 설계에서, 어떤 영역의 미래 예측을 강조할지가 행동 성능을 바꾼다는 근거임. object-centric 표현이나 3DGS 기반 world model에서 task 물체 중심 supervision을 설계할 때 비교 대상으로 쓸 수 있음.
- 영상 예측 품질(FVD, LPIPS)이 나빠져도 제어 성공률은 오를 수 있다는 결과는, world model 평가를 영상 fidelity가 아닌 제어 기준으로 해야 한다는 논의에 쓸 수 있음.

*대표 그림: cabinet drawer 장면의 미래 프레임 비교 그림임. 가장 왼쪽 열은 실제 영상, 다음 열은 Fast-WAM, 이어서 α_reg 0, 0.25, 0.5, 0.75, 1 설정의 video DiT 생성 결과이고, 행은 0.4초, 1.0초, 1.6초 시점임. α_reg=1 열에서만 아래쪽 배경에 흐린 얼룩과 어두운 점이 보임.*

---

### 15. Active Scene Graphs in CORTEX: a probabilistic cognitive architecture designed around active inference (60점)

[arXiv](https://arxiv.org/abs/2612.17694) · [PDF](https://arxiv.org/pdf/2612.17694) · [alphaXiv](https://www.alphaxiv.org/abs/2612.17694) · [코드](https://github.com/robocomp/active_inference)

- **저자**: Pablo Bustos, Noé Zapata, Pedro Núñez
- **분야**: Embodied AI · robotics relevance 9/10 · 1차 스크리닝 66점
- **학회**: CoRL 양식 (추정) · 근거: 1단 구성, 초록 아래 'Keywords:' 줄
- **읽은 원문**: PDF 전문

> scene graph의 각 노드가 자기 불확실성을 담고, 그 불확실성을 줄일 viewpoint를 정보량(nats) 가격이 붙은 offer로 직접 제안하게 만든 구조를 제시함. 실로봇에서는 LiDAR 장착 오차를 일반 주행 기록만으로 복원했으나(held-out 주행 4개에서 주입한 오차 대비 복원한 오차의 기울기 0.94~1.03), 사물을 맡는 concept agent가 불확실성을 실제보다 작게 추정해 가격 비교는 아직 성립하지 않음.

**무슨 문제인가**

기존 3D scene graph는 perception이 쓰고 planning이 읽는 기록으로 쓰임. 노드가 자기 불확실성을 거의 담지 않으므로, 그래프의 빈 곳은 exploration 모듈이나 task planner, 사람이 밖에서 채워야 함. 불확실성으로 view를 고르는 최근 연구도 그래프 밖의 planner가 그래프를 읽어 결정함. 노드의 존재 여부를 노드 자신이 posterior로 들고, 그것을 확인할 행동을 스스로 제안하는 구조는 없었음.

**어떻게 푸나**

CORTEX는 공유 그래프(working memory)를 읽고 쓰는 여러 agent로 이루어진 저자들의 인지 구조이고, 이 논문은 그 그래프를 active inference로 다시 만듦. active inference는 perception과 action이 같은 양인 free energy를 줄이도록 짜는 틀임. concept agent(table, door, room처럼 한 종류의 사물을 맡는 process)는 camera mask와 LiDAR 점을 받아 각 instance의 geometry를 Gauss-Newton으로 맞추고, 평균과 covariance를 그래프 노드에 씀. 각 agent는 자기 covariance에서 어느 viewpoint가 불확실성을 가장 줄일지 계산하고, 그 기대 정보량을 가격으로 붙인 offer를 그래프에 게시함. 하나의 controller가 모든 concept의 offer에서 이동 비용(직선 거리 1m당 0.2 nats)을 빼고 가장 높은 것을 실행함. 방의 외곽선은 LiDAR occupancy map에서 읽어 description length가 가장 짧은 후보를 고르고, 방과 사물의 long-term memory가 센서 범위 밖을 담음. 센서 장착 위치(mount)도 같은 그래프의 belief로 두고, 두 센서가 같은 벽을 다르게 보는 차이로 추정함.

**결과**

- 실로봇 주행 기록에 두 LiDAR mount의 자유도 전체에 오차를 주입하고 재생함. 주입한 오차 대비 복원한 오차의 기울기가 held-out 주행 4개에서 0.94~1.03임. 오래된 calibration에서 출발한 실시간 세션 2회에서는 허용 범위 밖이던 자유도 12개 중 10개가 수정 후 범위 안으로 들어옴.
- MatterportLayout(실제 집 floor plan 594개)에서 information gain으로 view를 고르는 이전 explorer와 저자가 만든 heuristic explorer의 IoU를 비교함. 평균 IoU 차이의 95% 구간이 ±0.002 안에 있어 정확도는 같음. 로봇에 실제로 올린 explorer는 평균 IoU가 0.02 낮고, 84개 plan(14%)에서 경계의 95%를 보기 전에 멈춤. 이 explorer가 앞의 둘 중 어느 것인지는 본문에서 확인 불가임.
- 시뮬레이션 3개 방 세계의 완료된 5개 tour에서 방 식별은 모두 맞았고 중복된 방은 없음. 다만 방 recognizer(예전 방인지 판별하는 모듈)로 예전 방을 알아본 경우는 2번뿐이고, 나머지는 지나온 문의 연결 기록으로 찾은 것임. recognizer 단독 판단은 38개 중 23개가 틀렸고, room concept는 틀린 것을 하나도 받아들이지 않음.
- 실로봇 22분 tour에서 object offer를 따라간 방문 21번 중 17번이 직전 같은 길이의 수동 구간보다 불확실성을 더 줄임. 그러나 ground truth와 맞춘 방문 42번에서 위치 오차 중앙값은 변하지 않음. 사전 등록한 calibration test에서 등급을 매길 수 있었던 chair, bed, nightstand 3종 모두 over-confident로 실패함.

**한계**

대부분 한 번 돌린 시연이고 다른 scene graph 시스템과 비교하지 않았으며, 방 사이 memory는 실로봇에서 보이지 않음. controller의 경쟁은 손으로 정한 상수(존재 확인 floor 5 nats, 방 gain 0.35배)가 대부분 결정함. free energy 기반 object 제거는 제자리에 있던 물체를 9번 지우고 사라진 물체는 한 번도 찾지 못함.

**누리랩 연구와의 연결**

- scene graph 노드가 자기 covariance에서 viewpoint 가치를 계산해 게시하는 구조라, scene graph와 active perception/NBV를 한 그래프에서 다루는 설계 예시로 쓸 수 있음. 가격이 실제 정보량을 맞히는지 NEES(추정 오차가 covariance와 맞는지 보는 지표)와 사전 등록 test로 점검한 방식은 failure detection에서 불확실성 신뢰도를 확인할 때 참고가 됨.
- 방을 나가면 instance가 지워져 옮겨진 물체를 다시 찾지 못한 실패는, robot memory에 남은 belief가 직접 확인 행동을 제안해야 한다는 구체적 과제를 보여 줌.

*대표 그림: 측정 결과가 아니라 실로봇이 실험실에서 만든 Active Scene Graph의 상태를 3차원으로 그린 그림임. ROBOT, ROOM, INSTANCES, PARTS, META 층으로 나뉘어 벽과 바닥, 문, 의자, 병, 테이블, 냉장고가 추정 위치에 놓이고, 맨 위의 dining_set과 kitchen 노드가 사물들과 선으로 이어짐.*

---

## 오늘의 흐름

- **영상 예측 모델을 policy 안에 넣기**: 미래 영상을 예측하는 모델을 행동 생성기와 한 모델로 묶거나, 행동을 고르기 전에 미리 돌려 보는 논문이 가장 많았음. 예측을 실제로 실행에 쓰는지, 학습 신호로만 쓰는지가 논문마다 다름. [WorldMemory](https://arxiv.org/abs/2612.18403), [LAXE](https://arxiv.org/abs/2612.17745), [Region-Aware Supervision](https://arxiv.org/abs/2612.18449), [Visual Thought Action Model](https://arxiv.org/abs/2612.19032), [Thinker-RSI](https://arxiv.org/abs/2612.18668)
- **로봇마다 다른 action을 공용 표현으로 묶기**: 사람 영상과 여러 로봇 데이터를 한 policy 학습에 넣으려고 action label을 바꿈. LAXE와 GLA는 영상에서 뽑은 latent action으로, Σ-0는 실제로 도달한 머리·손목·손끝 자세로 바꿔 사람 시연도 학습에 씀. [LAXE](https://arxiv.org/abs/2612.17745), [GLA](https://arxiv.org/abs/2612.18079), [Σ-0](https://arxiv.org/abs/2612.18396)
- **기존 VLA를 크게 바꾸지 않고 고쳐 쓰기**: 시연 몇 개로 flow matching의 denoising velocity를 보정하거나, RL fine-tuning에서 탐색 noise를 넣는 위치만 바꿔 π0.5 같은 기존 policy의 성공률을 올림. [Residual Velocity Steering](https://arxiv.org/abs/2612.18383), [Rethinking Exploration](https://arxiv.org/abs/2612.17766)
- **실패를 유형별로 측정하고 복구를 학습하기**: 실패를 측정 가능한 유형으로 나눈 뒤 그 유형에 맞춰 연습 환경이나 학습 데이터를 고르는 연구가 나옴. [Practice to Recover](https://arxiv.org/abs/2612.18043), [CollaParte](https://arxiv.org/abs/2612.17541), [Thinker-RSI](https://arxiv.org/abs/2612.18668)
- **오래 지난 장면을 기억에 남기기**: 고정 크기 memory, 물체별 3D 위치 이력, 불확실성을 가진 scene graph처럼 기억의 형태가 서로 다름. [WorldMemory](https://arxiv.org/abs/2612.18403), [LiveSpace](https://arxiv.org/abs/2612.18693), [Active Scene Graphs in CORTEX](https://arxiv.org/abs/2612.17694)

## 해볼 만한 연구

### world model 예측과 실제 관측의 차이로 VLA 실패를 미리 감지하기

- 질문: 실행한 행동에 대해 world model이 만든 예측 영상과 실제 관측의 차이가, 실패가 눈에 보이기 전에 실패를 알려 주는지 밝힘.
- 첫 실험: LIBERO(시뮬레이션 조작 과제 모음)에서 π0.5 rollout마다 world action model(행동을 넣으면 미래 영상을 예측하는 모델)의 예측 영상과 실제 영상의 차이를 시점별로 잼. 그 다음 성공 rollout과 실패 rollout의 차이 곡선을 비교함. 같은 데이터에서 VLM 성공 판정기의 감지 시점과도 비교함.
- 가장 가까운 연구: [Thinker-RSI](https://arxiv.org/abs/2612.18668)는 차이가 크면 agent가 재검토하게 하지만 감지 성능 자체는 따로 재지 않음. [Visual Thought Action Model](https://arxiv.org/abs/2612.19032)은 생성 영상과 실제 영상의 차이를 RL reward로 쓰지만 실패 감지 성능은 재지 않음.

### memory만 바꿔 넣어 실패 원인을 가려내기

- 질문: 장기 과제에서 VLA가 실패할 때, 원인이 기억한 과거 사건인지 현재 관측인지 counterfactual로 구분할 수 있는지 밝힘.
- 첫 실험: WorldMemory 구조에서 실패한 rollout의 memory token을 성공 rollout의 것으로 바꿔 넣고, 같은 관측에서 행동이 성공 쪽으로 바뀌는 비율을 잼. 관측만 바꾼 경우와 비교함.
- 가장 가까운 연구: [WorldMemory](https://arxiv.org/abs/2612.18403)는 memory를 바꾸면 행동이 바뀐다는 것만 보이고 실패 진단에는 쓰지 않음. [CollaParte](https://arxiv.org/abs/2612.17541)는 움직일 시점을 정답으로 알려 주는 장치(oracle gate)로 실패가 시점 문제인지 가려내지만 memory는 다루지 않음.

### 실패 장면 시연으로 고정 VLA를 즉시 고치기

- 질문: 실패가 난 장면에서 받은 시연 몇 개를 Residual Velocity Steering의 보정값 저장소(bank)에 넣으면, 학습 없이 같은 실패가 다시 나지 않게 할 수 있는지 밝힘.
- 첫 실험: LIBERO-Plus(LIBERO 과제에 카메라·조명·배경 등 교란을 건 benchmark)의 분포 변화 과제에서 실패 장면별 시연 1~3개를 bank에 넣고, 같은 장면 재시도 성공률과 다른 과제 성능 변화를 잼. 같은 시연으로 LoRA fine-tuning한 경우와 비교함.
- 가장 가까운 연구: [Residual Velocity Steering](https://arxiv.org/abs/2612.18383)은 과제를 바꿀 때 미리 받은 시연을 쓰고, 실패를 감지해 시연을 받는 루프는 없음. [Practice to Recover](https://arxiv.org/abs/2612.18043)는 실패 유형별로 복구를 연습하지만 학습된 policy가 아니라 program을 고침.

## 꼭 읽을 논문

- [WorldMemory](https://arxiv.org/abs/2612.18403): world model이 지나간 장면을 다시 만들게 하는 것을 memory 학습 목표로 삼음. 실로봇 기억 과제 4개의 평균 성공률이 memory를 붙인 baseline π0.6-Mem보다 30퍼센트포인트 높음.
- [LAXE](https://arxiv.org/abs/2612.17745): 로봇과 사람 손을 하나의 latent action 공간으로 묶음. RoboLab-120(시뮬레이션 탁상 과제 120개) 성공률이 같은 조건의 action 직접 예측보다 9.4퍼센트포인트 높음.
- [CollaParte](https://arxiv.org/abs/2612.17541): action chunking policy가 파트너를 기다리지 못하는 실패를 benchmark로 만들고 원인을 실험으로 가려냄.
- [Rethinking Exploration](https://arxiv.org/abs/2612.17766): VLA RL에서 noise를 넣는 위치만 바꿈. RoboCasa(시뮬레이션 주방 조작 과제 모음) 24개 과제 평균 성공률이 66.1%에서 78.6%로 오름.
- [Visual Thought Action Model](https://arxiv.org/abs/2612.19032): 생성 영상을 VLA의 조건으로 써서 실로봇의 처음 보는 과제 5개에서 평균 성공률이 π0.5의 14%보다 높은 81%임.

---

<details>
<summary><strong>전체 1차 스크리닝 결과 (500편, 점수순)</strong></summary>

<table><thead><tr><th>#</th><th>제목</th><th>점수</th><th>Robotics</th><th>분야</th><th>한 줄 근거</th></tr></thead><tbody>
<tr><td>1</td><td><a href='https://arxiv.org/abs/2612.19032'>Visual Thought Action Model: Grounding Video Foundation Models for Generalizable Robot Manipulation</a></td><td>76</td><td>10</td><td>VLA</td><td>video foundation model을 조작 정책에 grounding함. 사전지식 전이라는 핵심 문제를 다룸</td></tr>
<tr><td>2</td><td><a href='https://arxiv.org/abs/2612.18403'>WorldMemory: Unifying Recall and Prediction in World Action Models</a></td><td>74</td><td>9</td><td>World Model</td><td>world action model에 recall과 prediction을 통합함. robot memory와 world model 주제에 직접 부합함</td></tr>
<tr><td>3</td><td><a href='https://arxiv.org/abs/2612.18383'>Residual Velocity Steering: Adapting Frozen Flow VLAs Beyond Demonstrations</a></td><td>72</td><td>10</td><td>VLA</td><td>frozen flow VLA를 residual velocity steering으로 적응함. demo 밖 일반화에 대한 test-time 성격 접근임</td></tr>
<tr><td>4</td><td><a href='https://arxiv.org/abs/2612.17766'>Rethinking Exploration in Online RL with Diffusion-Based Robot Policies</a></td><td>72</td><td>9</td><td>RL</td><td>diffusion policy online RL의 탐색 구조를 재고함. denoising step·chunk 단위 탐색 분석이 우선 주제와 맞음</td></tr>
<tr><td>5</td><td><a href='https://arxiv.org/abs/2612.18043'>Practice to Recover, Learn to Practice: Recursive Self-Improvement of Assembly Recovery through Real-to-Sim Practice</a></td><td>72</td><td>9</td><td>Manipulation</td><td>조립 실패 복구를 재귀적 self-improvement로 학습함. failure recovery 우선 주제에 직접 부합함</td></tr>
<tr><td>6</td><td><a href='https://arxiv.org/abs/2612.18693'>LiveSpace: Online Spatial Memory and Real-Time Reasoning for Streaming Spatial Intelligence</a></td><td>72</td><td>8</td><td>Embodied AI</td><td>스트리밍 영상에서 온라인 공간 memory와 실시간 추론, robot memory 및 embodied 공간추론 부합함</td></tr>
<tr><td>7</td><td><a href='https://arxiv.org/abs/2612.18079'>A Generalist via Latent Actions for Real-World Robot Manipulation</a></td><td>70</td><td>10</td><td>VLA</td><td>latent action 기반 실로봇 generalist 조작임. VLA 핵심 주제이나 세부 증거 확인 필요함</td></tr>
<tr><td>8</td><td><a href='https://arxiv.org/abs/2612.18449'>Fast Inference, Better Generalization: Region-Aware Supervision for World Action Models</a></td><td>70</td><td>9</td><td>VLA</td><td>Fast-WAM 일반화 약점을 영역 인지 supervision으로 보완함, world action model 주제 직접 부합함</td></tr>
<tr><td>9</td><td><a href='https://arxiv.org/abs/2612.17745'>LAXE: Learning a Unified Latent Action Space across Embodiments</a></td><td>70</td><td>9</td><td>VLA</td><td>embodiment 간 통합 latent action 공간 학습임. 인간 영상 활용 포함, cross-embodiment 문제에 직접 해당함</td></tr>
<tr><td>10</td><td><a href='https://arxiv.org/abs/2612.17541'>Benchmarking and Improving Robot Policies under Timing Shifts of Uncontrolled Partners</a></td><td>68</td><td>9</td><td>Manipulation</td><td>통제 불가 파트너의 timing shift에서 demonstration policy를 벤치마크하고 개선함. 협력 로봇 문제 설정이 새로움</td></tr>
<tr><td>11</td><td><a href='https://arxiv.org/abs/2612.18243'>Imagine Beyond, Plan the Next: Future-Context Planning with Latent World Models</a></td><td>68</td><td>9</td><td>World Model</td><td>latent world model 미래 context 계획임. 계획용 world model 주제에 직접 부합함</td></tr>
<tr><td>12</td><td><a href='https://arxiv.org/abs/2612.18668'>Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot</a></td><td>68</td><td>9</td><td>Embodied AI</td><td>S2 추론·S1 skill·S0 제어 3계층에 VLA와 world-action model을 묶고 harness와 policy 이중 자기개선 루프를 둠. 실제 휴머노이드 포함 시뮬레이션 3종 평가이나 개별 수치가 초록에 없어 근거 강도는 확인 필요함</td></tr>
<tr><td>13</td><td><a href='https://arxiv.org/abs/2612.18040'>Learning Stable Visual Tokens for Predictive Robot Control</a></td><td>66</td><td>9</td><td>World Model</td><td>로봇 제어를 위한 안정적 시각 토큰 예측 world model, 주제 부합함</td></tr>
<tr><td>14</td><td><a href='https://arxiv.org/abs/2612.17694'>Active Scene Graphs in CORTEX: a probabilistic cognitive architecture designed around active inference</a></td><td>66</td><td>9</td><td>Embodied AI</td><td>scene graph에 노드 불확실성을 담는 active inference 인지 구조임. scene graph와 active perception 주제와 일치함</td></tr>
<tr><td>15</td><td><a href='https://arxiv.org/abs/2612.18396'>$Σ$-0: Learning Humanoid Dexterous Whole-Body Manipulation from Any Demonstration</a></td><td>66</td><td>9</td><td>Humanoid</td><td>다양한 demonstration에서 humanoid whole-body 조작 학습함. 데이터 이질성 문제를 다룸</td></tr>
<tr><td>16</td><td><a href='https://arxiv.org/abs/2612.18798'>SLEEVE: Robot-Gated Interventions from Critic Value Trends in Reinforcement Learning</a></td><td>66</td><td>9</td><td>RL</td><td>critic value 추세로 로봇이 개입을 결정함. 실로봇 RL의 failure 감지 성격으로 우선 주제와 맞음</td></tr>
<tr><td>17</td><td><a href='https://arxiv.org/abs/2612.19034'>PLAMI: Efficient Robot Agents for Long-Horizon Manipulation</a></td><td>66</td><td>9</td><td>VLA</td><td>VLA의 long-horizon 추론 한계를 효율적 agent로 보완함. 장기 계획 주제에 부합함</td></tr>
<tr><td>18</td><td><a href='https://arxiv.org/abs/2612.18985'>Action-Conditioned Video World Model as a Generalist Robotic Data Platform</a></td><td>66</td><td>8</td><td>World Model</td><td>action-conditioned video world model로 로봇 데이터를 합성하는 플랫폼임. 로봇 학습 데이터 확장과 직접 관련되나 세부 검증 강도는 초록만으로 불명확함</td></tr>
<tr><td>19</td><td><a href='https://arxiv.org/abs/2612.17848'>ReCaP: Resumable Code as Policy with On-Demand LLM Recovery</a></td><td>66</td><td>8</td><td>Manipulation</td><td>재개 가능한 code-as-policy와 필요 시 LLM 복구임. failure recovery와 효율을 함께 다룸</td></tr>
<tr><td>20</td><td><a href='https://arxiv.org/abs/2612.18007'>σ-Shift: Rethinking Flow Initialization for One-Step Action Generation in World-Action Models</a></td><td>66</td><td>8</td><td>World Model</td><td>world-action model의 flow 초기화를 재고해 one-step 생성함. 효율 관점 기여임</td></tr>
<tr><td>21</td><td><a href='https://arxiv.org/abs/2612.18343'>RISC-3D: Reconstructing Interactive 3D Scenes from Real-World Captures</a></td><td>66</td><td>8</td><td>3DGS</td><td>실세계 캡처에서 interactive 3D scene 복원함. 3DGS 기반 시뮬레이션 자산 주제에 부합함</td></tr>
<tr><td>22</td><td><a href='https://arxiv.org/abs/2612.17692'>Fast-MOSAIC: Parallel Skill-Centric Manipulation Planning via Non-Sequential Search</a></td><td>64</td><td>9</td><td>Manipulation</td><td>skill 조합 장기 조작 planning을 비순차 병렬 탐색으로 가속함. TAMP와 skill chaining에 직접 관련임</td></tr>
<tr><td>23</td><td><a href='https://arxiv.org/abs/2612.18100'>EgoReal2Sim: Generating Physically Grounded Egocentric Interactions via Self-Improving Agentic Simulation</a></td><td>64</td><td>7</td><td>Manipulation</td><td>실제 캡처를 물리 시뮬로 재구성해 힘 라벨 포함 egocentric 상호작용 생성함, 로봇 학습 데이터 연결됨</td></tr>
<tr><td>24</td><td><a href='https://arxiv.org/abs/2612.18975'>Topology Governs Steerability: Geometry and Causal Control of Physical Variables in V-JEPA 2</a></td><td>64</td><td>5</td><td>World Model</td><td>V-JEPA 2에서 표현 위상(방향은 닫힌 고리)이 선형 steering 실패를 만든다는 분석과 on-manifold 편집으로 이득 89% 복구함. world model 제어 관점의 통찰이 크나 단일 원판 합성 영상 한정임</td></tr>
<tr><td>25</td><td><a href='https://arxiv.org/abs/2612.17733'>BodyFutures: Predictive Interoception for Preserving Future Action Capacity Under Self-Induced Degradation</a></td><td>63</td><td>8</td><td>RL</td><td>행동 중 로봇 자체 열화와 에너지를 예측하는 interoception을 제안함. 새로운 문제 설정이나 검증 범위 불명임</td></tr>
<tr><td>26</td><td><a href='https://arxiv.org/abs/2612.17922'>Training-Free Open-Vocabulary Dense Mapping with Exchanged Semantic-Geometric Proposal-Verification</a></td><td>62</td><td>8</td><td>3D Vision</td><td>training-free open-vocab 밀집 시맨틱 매핑임. semantic mapping 주제에 부합함</td></tr>
<tr><td>27</td><td><a href='https://arxiv.org/abs/2612.18131'>VENOM: A Persistent Embodied Agent with Continuous Presence, Multi-Horizon Tasks, and Evidence-Preserving Memory</a></td><td>62</td><td>8</td><td>Embodied AI</td><td>장기 구동 embodied agent의 지속 존재·다중 horizon 과제임. memory 관점 관련 있음</td></tr>
<tr><td>28</td><td><a href='https://arxiv.org/abs/2612.18211'>ObsOcc: Observation-Structured Gaussian Occupancy for Embodied Scenes</a></td><td>62</td><td>7</td><td>Embodied AI</td><td>embodied 장면용 관측 구조 Gaussian occupancy 스트리밍 맵, 3DGS 및 매핑과 부합함</td></tr>
<tr><td>29</td><td><a href='https://arxiv.org/abs/2612.18192'>CoGrow: Agentic Co-Evolution for Mastering Long-Horizon Tasks</a></td><td>62</td><td>7</td><td>Planning</td><td>agentic co-evolution으로 long-horizon 과제 해결함. 계획기-실행기 공진화 아이디어 있음</td></tr>
<tr><td>30</td><td><a href='https://arxiv.org/abs/2612.18062'>DexGS: Learning Dynamic Dexterous Grasping via Large-Scale Reverse Trajectory Pre-Training</a></td><td>60</td><td>9</td><td>Manipulation</td><td>역궤적 대규모 pre-training으로 동적 dexterous grasping 학습함. 데이터 생성 아이디어 있음</td></tr>
<tr><td>31</td><td><a href='https://arxiv.org/abs/2612.17877'>ViewFly: Semantic Viewpoint Goal Planning for Zero-Shot Aerial Vision-and-Language Navigation</a></td><td>60</td><td>8</td><td>Navigation</td><td>zero-shot aerial VLN에서 시맨틱 시점 목표 계획 제안함, 내비게이션 주제 부합함</td></tr>
<tr><td>32</td><td><a href='https://arxiv.org/abs/2612.17522'>What Does GPT-6-Astra Score When Nothing Is Tailored to a Benchmark?</a></td><td>60</td><td>8</td><td>Embodied AI</td><td>범용 LLM의 로봇 시뮬 제어 점수를 benchmark 맞춤 없이 평가함. harness와 simulator 상태 접근 영향 분리 관점이 유용함</td></tr>
<tr><td>33</td><td><a href='https://arxiv.org/abs/2612.17748'>NetVLA: Networked Vision-Language-Action Models for Coordinated Multi-Robot Manipulation</a></td><td>60</td><td>8</td><td>VLA</td><td>네트워크로 연결된 VLA 다중 로봇 협응 조작임. 문제 설정은 흥미로우나 검증 범위 불명임</td></tr>
<tr><td>34</td><td><a href='https://arxiv.org/abs/2612.17806'>Sim-to-Real Policy Repair using Weight-Space Programming</a></td><td>60</td><td>8</td><td>RL</td><td>weight-space programming으로 sim-to-real policy 수리함. 실패 복구 관점의 새 접근임</td></tr>
<tr><td>35</td><td><a href='https://arxiv.org/abs/2612.18220'>Kin-$Π$: Physics-Normalized Policies for Zero-Shot Humanoid Control</a></td><td>60</td><td>8</td><td>Humanoid</td><td>물리 정규화 policy로 zero-shot humanoid 제어함. 다른 형태로의 일반화 시도임</td></tr>
<tr><td>36</td><td><a href='https://arxiv.org/abs/2612.18550'>EmbodiChain: Generative Simulation and Model Learning for Physical AI</a></td><td>60</td><td>8</td><td>Simulation</td><td>생성형 시뮬레이션·모델 학습 플랫폼임. 시스템 기여 위주임</td></tr>
<tr><td>37</td><td><a href='https://arxiv.org/abs/2612.18627'>Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces</a></td><td>60</td><td>8</td><td>Embodied AI</td><td>minimal-complete 인터페이스로 real-time 로봇 사용 agent 구현함. 인터페이스 설계 아이디어 있음</td></tr>
<tr><td>38</td><td><a href='https://arxiv.org/abs/2612.18304'>StrataMem: Heterogeneous Memory Abstractions for Efficient Streaming Video Reasoning</a></td><td>60</td><td>6</td><td>Video</td><td>스트리밍 영상 추론용 이종 memory 추상화, robot memory 관점에서 관련됨</td></tr>
<tr><td>39</td><td><a href='https://arxiv.org/abs/2612.18240'>One More Look and It&#x27;ll Explode: LLM-Controlled Robots Lose Reachable Goals Before They Look Again</a></td><td>60</td><td>6</td><td>Embodied AI</td><td>LLM 제어 로봇의 recoverability 손실을 분석함. 새로운 관점이나 범위 확인 필요함</td></tr>
<tr><td>40</td><td><a href='https://arxiv.org/abs/2612.17870'>Gesture-in-the-Loop: Continuous and Compositional Human-Robot Interaction with Vision-Language-Action Policies</a></td><td>58</td><td>8</td><td>VLA</td><td>제스처를 VLA 루프에 넣는 연속 상호작용임. 인터페이스 확장 기여임</td></tr>
<tr><td>41</td><td><a href='https://arxiv.org/abs/2612.18169'>Beyond Task Success in Language-Conditioned Robotics</a></td><td>58</td><td>8</td><td>Embodied AI</td><td>language-conditioned 로봇을 task success 너머로 평가함. 평가 관점 기여임</td></tr>
<tr><td>42</td><td><a href='https://arxiv.org/abs/2612.18391'>Sound2Place: Learning Gentle and Stable Robotic Placement from Contact Audio Rewards</a></td><td>58</td><td>8</td><td>Manipulation</td><td>접촉 오디오 보상으로 부드러운 배치 학습함. 멀티모달 보상 아이디어 있음</td></tr>
<tr><td>43</td><td><a href='https://arxiv.org/abs/2612.17667'>EgoREACH: A Real-World Egocentric Dataset of Actions, Camera Trajectories, and 3D Hand Poses at Work</a></td><td>58</td><td>7</td><td>Manipulation</td><td>egocentric 손 조작 3D 모션 데이터셋으로 robot learning 활용 가능하나 데이터 기여임</td></tr>
<tr><td>44</td><td><a href='https://arxiv.org/abs/2612.17963'>Man in the Middle of the Robot: Action-in-Transit Attacks on Chunked Remote Vision-Language-Action Inference</a></td><td>58</td><td>7</td><td>VLA</td><td>원격 VLA 액션 청크 공격 연구임. 보안 관점의 새 위협 모델이나 로봇 학습 기여는 간접적임</td></tr>
<tr><td>45</td><td><a href='https://arxiv.org/abs/2612.17896'>MCL-VLA: Multiple Choice Driving with Vision-Language-Action Models</a></td><td>58</td><td>6</td><td>VLA</td><td>주행 VLA가 다중 선택지를 내도록 하여 모호성을 다룸, 로봇 정책 아이디어에 시사점 있음</td></tr>
<tr><td>46</td><td><a href='https://arxiv.org/abs/2612.18196'>EvaMM: Relational Evidence Access in Multimodal Memory for Long-Video Reasoning</a></td><td>58</td><td>6</td><td>Video</td><td>장기 영상 추론용 관계 기반 multimodal memory, robot memory와 연결 가능함</td></tr>
<tr><td>47</td><td><a href='https://arxiv.org/abs/2612.19038'>ArcheOne-3D: Grounding Any 3D Object in the Wild</a></td><td>58</td><td>5</td><td>3D Vision</td><td>MLLM 기반 야외 3D 물체 grounding임. embodied 3D 인식에 유용하나 방법 novelty는 보통임</td></tr>
<tr><td>48</td><td><a href='https://arxiv.org/abs/2612.18338'>WorldTriage: Typed Evidence Repair for Multimodal World Models</a></td><td>57</td><td>5</td><td>World Model</td><td>오염된 관측을 유형별로 복구하는 world model, failure 및 robustness 연관 있음</td></tr>
<tr><td>49</td><td><a href='https://arxiv.org/abs/2612.18506'>Neural Motion Generator: Learning Ordered Multi-Goal Motion without Demonstrations</a></td><td>56</td><td>8</td><td>Manipulation</td><td>demo 없이 순서 있는 multi-goal 모션 학습함. 다단계 조작에 유용함</td></tr>
<tr><td>50</td><td><a href='https://arxiv.org/abs/2612.18615'>DECODE: Decoupling Unpredictable Content from Drift in Self-Distillation for Long Autoregressive Video Generation</a></td><td>56</td><td>6</td><td>World Model</td><td>장기 autoregressive 영상 생성 drift를 분리해 world model 안정성 개선함</td></tr>
<tr><td>51</td><td><a href='https://arxiv.org/abs/2612.17795'>Hide, Erase, or Replace? An Empirical Study of Cross-Gripper Policy Transfer</a></td><td>55</td><td>8</td><td>Manipulation</td><td>cross-gripper policy transfer 경험적 비교 연구임. 실용적이나 새 방법 기여는 약함</td></tr>
<tr><td>52</td><td><a href='https://arxiv.org/abs/2612.18505'>SHADOW: Steering Generalist Humanoid Control through Terrain and Contact Gradients</a></td><td>55</td><td>8</td><td>Humanoid</td><td>지형·접촉 gradient로 humanoid 제어 유도함. 점진적 기여임</td></tr>
<tr><td>53</td><td><a href='https://arxiv.org/abs/2612.18333'>SituFit: Reasoning about Relative Object Suitability under Task, State, and Relation Changes</a></td><td>55</td><td>7</td><td>Embodied AI</td><td>과제, 상태, 관계 변화에 따른 객체 적합성 추론, 로봇 도구 선택과 연결됨</td></tr>
<tr><td>54</td><td><a href='https://arxiv.org/abs/2612.17623'>A Common Language for Robot Task Comparison: Similarity Metrics Built on Timed Automata</a></td><td>55</td><td>7</td><td>Embodied AI</td><td>timed automata 기반 로봇 task 유사도 지표를 제안함. success label 없이 rollout 비교 가능해 평가에 유용함</td></tr>
<tr><td>55</td><td><a href='https://arxiv.org/abs/2612.18632'>Closed-Loop Symbolic Cost Learning for Bimanual Trajectory Optimization</a></td><td>55</td><td>7</td><td>Manipulation</td><td>bimanual 궤적 최적화용 closed-loop 기호 cost 학습임. 흥미로우나 범위 불확실함</td></tr>
<tr><td>56</td><td><a href='https://arxiv.org/abs/2612.17691'>HArMo: Keypose-Guided Hand Articulated Motion Forecasting in Egocentric Views</a></td><td>55</td><td>6</td><td>Manipulation</td><td>egocentric 양손 모션 예측에 keypose 유도를 도입함, 로봇 학습 연관 있음</td></tr>
<tr><td>57</td><td><a href='https://arxiv.org/abs/2612.18207'>MiroHand: A Unified Multimodal Model for Egocentric Hand Reconstruction</a></td><td>55</td><td>6</td><td>Manipulation</td><td>통합 egocentric 손 복원 모델로 로봇 학습용 인간 데이터 공급에 유용함</td></tr>
<tr><td>58</td><td><a href='https://arxiv.org/abs/2612.17955'>Learning from Expert Takeovers: Adaptive Single-Stage Post-Training for Closed-Loop Autonomous Driving</a></td><td>55</td><td>6</td><td>Autonomous Driving</td><td>전문가 takeover로 closed-loop 주행 post-training함. 방법은 실용적이나 도메인이 주행임</td></tr>
<tr><td>59</td><td><a href='https://arxiv.org/abs/2612.18276'>DASH: Drifting Across SE(3) in a Single sHot</a></td><td>55</td><td>6</td><td>Generative</td><td>SE(3) 위 one-shot 생성 모델임. 방법론은 신선하나 응용 범위 불분명함</td></tr>
<tr><td>60</td><td><a href='https://arxiv.org/abs/2612.17945'>Look Again: Interactive Gaussian Scene Segmentation with Agent-Guided Correction</a></td><td>55</td><td>5</td><td>3D Vision</td><td>에이전트 유도 3DGS 장면 상호작용 분할 보정, 3DGS 객체 선택과 연결됨</td></tr>
<tr><td>61</td><td><a href='https://arxiv.org/abs/2612.18487'>From Tokens to Physical Evidence: Query-Aware Visual Compression for Efficient 3D-VLMs</a></td><td>55</td><td>5</td><td>Multimodal</td><td>질의 인지 3D-VLM 시각 토큰 압축으로 효율 추론 가능함</td></tr>
<tr><td>62</td><td><a href='https://arxiv.org/abs/2612.17889'>EdiTok: Learning to Edit 3D Scenes in Token Space</a></td><td>55</td><td>4</td><td>3D Vision</td><td>토큰 공간에서 3D 장면 편집 학습하는 새 접근이나 로봇 연결 간접적임</td></tr>
<tr><td>63</td><td><a href='https://arxiv.org/abs/2612.17453'>OmniMemory: Towards Unified Omnimodal Memory for Long-Horizon Interactive Assistants</a></td><td>55</td><td>4</td><td>Multimodal</td><td>오디오까지 포함한 episodic·core 메모리를 training-free로 구축하고 회고적 수정을 함. M3-Bench-Robot 포함이라 robot memory에 참고되나 로봇 실행은 없음</td></tr>
<tr><td>64</td><td><a href='https://arxiv.org/abs/2612.18518'>Learning Monitorable Specifications for Early Failure Detection via Robustness-Guided Memetic Search</a></td><td>55</td><td>4</td><td>LG</td><td>pure-past STL 공식의 일반화·제한 관계를 이용한 memetic 탐색으로 조기 failure detection을 학습함. 구조적 재작성 규칙의 soundness 증명이 장점이나 로봇 실험은 확인 불가함</td></tr>
<tr><td>65</td><td><a href='https://arxiv.org/abs/2612.17799'>PMI-OE: Propagating Decision Uncertainty to Final Outcomes in Multi-Step LLM Systems</a></td><td>55</td><td>3</td><td>LG</td><td>multi-step LLM agent의 결정 불안정을 최종 결과 분포로 전파해 failure detection AUPR을 9개 설정 모두에서 최고로 올림. 로봇 실패 예측에 응용 가능한 불확실성 관점임</td></tr>
<tr><td>66</td><td><a href='https://arxiv.org/abs/2612.18219'>ST2Nav: Learning Spatio-Temporal Relations for Topological Vision-and-Language Navigation</a></td><td>54</td><td>8</td><td>Navigation</td><td>topological VLN의 시공간 관계 학습임. 벤치마크 개선 중심임</td></tr>
<tr><td>67</td><td><a href='https://arxiv.org/abs/2612.18158'>ActiViM: From Visual Compression to Active Memory for Long-Horizon Agents</a></td><td>54</td><td>4</td><td>Embodied AI</td><td>agent가 언제 기록을 압축하고 다시 읽을지 GRPO로 학습하는 active visual memory임. 5개 벤치마크에서 정확도와 토큰 효율이 함께 개선됨. robot memory와 연결되나 로봇 실험은 없음</td></tr>
<tr><td>68</td><td><a href='https://arxiv.org/abs/2612.18237'>SAFARI: Target-Adaptive Search over Functional Regions for Zero-Shot Object Navigation</a></td><td>52</td><td>8</td><td>Navigation</td><td>기능 영역 탐색 기반 zero-shot ObjectNav임. 점진적 개선임</td></tr>
<tr><td>69</td><td><a href='https://arxiv.org/abs/2612.17563'>Keeping Features in View: Interval-Certified Visibility and Convergence of Hybrid Visual Servoing Under Sampled-Data Control</a></td><td>52</td><td>7</td><td>Manipulation</td><td>hybrid visual servoing의 feature visibility를 interval로 인증함. 이론적 엄밀함 있으나 고전 제어 범위임</td></tr>
<tr><td>70</td><td><a href='https://arxiv.org/abs/2612.18017'>HeadFreeVLN: Bridging Actuation and Collision Gaps in Panoramic Vision-and-Language Navigation</a></td><td>52</td><td>7</td><td>Navigation</td><td>panoramic VLN의 actuation/collision 격차 해소임. 실용 개선 위주임</td></tr>
<tr><td>71</td><td><a href='https://arxiv.org/abs/2612.18284'>TERN: Training-Free, Interaction-Efficient Reasoning and Execution for Agentic Navigation</a></td><td>52</td><td>7</td><td>Navigation</td><td>training-free agentic VLN 상호작용 효율화임. 점진적임</td></tr>
<tr><td>72</td><td><a href='https://arxiv.org/abs/2612.18819'>DexAnchor: Relation-Space Retargeting for Body-Referenced Geometry on Dexterous Humanoids</a></td><td>52</td><td>7</td><td>Humanoid</td><td>관계 공간 retargeting으로 dexterous humanoid 모션 변환함. 표현 아이디어 있음</td></tr>
<tr><td>73</td><td><a href='https://arxiv.org/abs/2612.17775'>Locate, Then Orient: Factorized Supervision for Situated Pose Retrieval in 3D Scenes</a></td><td>52</td><td>6</td><td>Embodied AI</td><td>situated pose retrieval을 위치 후 방향으로 분해함, embodied 공간추론과 연결됨</td></tr>
<tr><td>74</td><td><a href='https://arxiv.org/abs/2612.17805'>CLAMPS: Trans-Dimensional Uncertainty Calibration for Contact-Rich Tasks</a></td><td>52</td><td>6</td><td>Manipulation</td><td>contact-rich 계획용 trans-dimensional 불확실성 보정임. 이론적 기여 있으나 적용 범위 좁음</td></tr>
<tr><td>75</td><td><a href='https://arxiv.org/abs/2612.18375'>Edge-based Pose Optimization for 3D Foundation Models Revisited</a></td><td>52</td><td>5</td><td>3D Vision</td><td>3D foundation model pose를 edge 기반으로 최적화함, 기하 재조명 가치 있음</td></tr>
<tr><td>76</td><td><a href='https://arxiv.org/abs/2612.18840'>Dash3R: Learning and Evaluating In-the-wild Dashcam Odometry</a></td><td>52</td><td>4</td><td>3D Vision</td><td>dashcam in-the-wild 주행 오도메트리 학습 및 벤치마크임</td></tr>
<tr><td>77</td><td><a href='https://arxiv.org/abs/2612.17637'>ToolVisor: Interface Virtualization for Speculative Tool Execution by AI Agents</a></td><td>52</td><td>2</td><td>LG</td><td>tool 인터페이스 가상화로 되돌릴 수 없는 write를 안전하게 추측 실행함. tree search로 pass@1 48.6%에서 77.0%로 오르고 실서비스 배포 근거가 강함. inference-time search 관점에서 참고됨</td></tr>
<tr><td>78</td><td><a href='https://arxiv.org/abs/2612.18259'>ProtWorld: An Action-Conditioned World Model of Protein Molecular Dynamics</a></td><td>52</td><td>2</td><td>World Model</td><td>단백질 MD를 action-conditioned world model로 만들고 이산 hindsight action으로 상태 조향함. 희귀 상태 도달 47.3% 대 31.2%임. world model formulation이 흥미로우나 분자 도메인임</td></tr>
<tr><td>79</td><td><a href='https://arxiv.org/abs/2612.18959'>Stein-Bregman Transport: A Unified Theory of Diffusion, Inductive Moment Matching and Drifting</a></td><td>52</td><td>1</td><td>Generative</td><td>diffusion, IMM, drifting을 통합하는 Stein-Bregman 이론임. 생성 모델 이론으로 흥미로우나 로봇 거리 있음</td></tr>
<tr><td>80</td><td><a href='https://arxiv.org/abs/2612.17736'>How To Integrate Control Barrier Functions into Reinforcement Learning for Safe Robot Navigation: A Comparative Study</a></td><td>50</td><td>8</td><td>Navigation</td><td>CBF를 RL 안전 navigation에 통합하는 방식 비교 연구임. 실용적이나 새 방법은 아님</td></tr>
<tr><td>81</td><td><a href='https://arxiv.org/abs/2612.18229'>RPGNav: Reference-Route Progress Guidance for Online Topological Vision-Language Navigation</a></td><td>50</td><td>8</td><td>Navigation</td><td>topological VLN 참조 경로 진행도 유도임. 모듈 추가 수준임</td></tr>
<tr><td>82</td><td><a href='https://arxiv.org/abs/2612.18155'>NAVSIMv2+: When Does LiDAR Help End-to-End Driving?</a></td><td>50</td><td>5</td><td>Embodied AI</td><td>E2E 주행에서 LiDAR 효용 분석 벤치마크 성격임</td></tr>
<tr><td>83</td><td><a href='https://arxiv.org/abs/2612.17828'>Enabling VGGT for Pose-Free Sparse-View 3D Gaussian Splatting</a></td><td>50</td><td>4</td><td>3D Vision</td><td>VGGT를 pose-free sparse-view 3DGS에 연결함, 3DGS 주제이나 incremental임</td></tr>
<tr><td>84</td><td><a href='https://arxiv.org/abs/2612.18122'>Probabilistic Projection for Adaptive Camera Optimization in Gaussian Splatting</a></td><td>50</td><td>4</td><td>3D Vision</td><td>3DGS 카메라 pose 최적화에 확률적 투영 도입함, 3DGS 연관 있으나 module 수준임</td></tr>
<tr><td>85</td><td><a href='https://arxiv.org/abs/2612.18577'>Coordinating RL Agents through Scalable Inference-Time Search</a></td><td>50</td><td>4</td><td>RL</td><td>multi-agent RL 조정을 inference-time search로 확장함. test-time planning 관점은 유관하나 전력망 등 응용임</td></tr>
<tr><td>86</td><td><a href='https://arxiv.org/abs/2612.17715'>AnnoAnything3D: Automatically Annotate Anything, Anywhere in 3D</a></td><td>50</td><td>3</td><td>3D Vision</td><td>2D foundation model로 3D 박스 자동 주석, 유용하나 파이프라인 성격임</td></tr>
<tr><td>87</td><td><a href='https://arxiv.org/abs/2612.18513'>Stroke-JEPA: Sketching the World One Stroke at a Time</a></td><td>50</td><td>3</td><td>Representation</td><td>스트로크 단위 JEPA 예측 표현학습, 새 관점이나 로봇 거리 있음</td></tr>
<tr><td>88</td><td><a href='https://arxiv.org/abs/2612.17786'>Do Dead Units Stay Dead? A Unit-Level Study of Loss of Plasticity</a></td><td>50</td><td>3</td><td>RL</td><td>continual learning plasticity 상실에서 dead unit이 유지되는지 검증함. RL 연속학습에 참고됨</td></tr>
<tr><td>89</td><td><a href='https://arxiv.org/abs/2612.17451'>Learning Reusable Partial-Order Skills from Agent Traces</a></td><td>50</td><td>3</td><td>LG</td><td>trace에서 skill 경계와 partial-order 제약을 확률 모형으로 동시 추론함. skill library 개념이 skill chaining과 닿으나 LLM agent 시뮬레이션만 검증함</td></tr>
<tr><td>90</td><td><a href='https://arxiv.org/abs/2612.17924'>FABLoc: Forward Alarm Triggering and Backward Error Localization for Online Auditing of Multi-Agent Systems</a></td><td>50</td><td>3</td><td>LG</td><td>multi-agent 실행 중 forward 경보와 backward 오류 위치 추정을 분리한 online failure auditing임. Exact-F1 7.89점 상승, 지연 0.0147초로 failure detection 관점에서 참고됨</td></tr>
<tr><td>91</td><td><a href='https://arxiv.org/abs/2612.18117'>Beyond Recall: A Fine-Grained Multimodal Benchmark for Agent Memory across Images, Videos, and Documents</a></td><td>50</td><td>3</td><td>Multimodal</td><td>이미지·영상·문서가 세션에 흩어진 11개 task의 agent memory 벤치마크임. 증거 접근 70%인데 정답 40.7%라는 격차를 보임. robot memory 평가 설계에 참고됨</td></tr>
<tr><td>92</td><td><a href='https://arxiv.org/abs/2612.18128'>VEL: Verifiable Experiential Learning for Recursive Self-Improving Agents</a></td><td>50</td><td>3</td><td>RL</td><td>이전 시도에서 얻은 경험으로 다음 시도를 개선하는 과정을 episode 간 진척 reward로 RL 학습함. 세 번째 시도 49.3% 상대 개선. 실패 후 재시도 학습과 닿으나 LLM agent 벤치마크 한정임</td></tr>
<tr><td>93</td><td><a href='https://arxiv.org/abs/2612.19018'>HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering</a></td><td>50</td><td>3</td><td>LG</td><td>진화 루프로 knowledge hypergraph 메모리의 구조와 내용을 최적화하고 다른 모델로 전이시킴. 메모리를 탐색 대상으로 삼는 발상은 robot memory에 참고되나 의료·화학·법률 QA 한정임</td></tr>
<tr><td>94</td><td><a href='https://arxiv.org/abs/2612.18988'>Looking Without Seeing: Visual Grounding Is Frozen at the Prompt in Vision-Language Models</a></td><td>50</td><td>2</td><td>Multimodal</td><td>VLM의 생성 중 attention이 prompt 이후 기여가 적다는 분석임. 흥미로운 진단이나 로봇 연결은 약함</td></tr>
<tr><td>95</td><td><a href='https://arxiv.org/abs/2612.18933'>There and Back Again: Higher-Order Bidirectional Consistency for Few-Step Flow Matching</a></td><td>50</td><td>1</td><td>Generative</td><td>few-step flow matching 양방향 일관성, 이론적 기여 있으나 로봇 간접적임</td></tr>
<tr><td>96</td><td><a href='https://arxiv.org/abs/2612.17873'>HumarGen: Human-Like Arm Posture Generation for Long-Horizon Wrist Tracking in Humanoids</a></td><td>48</td><td>6</td><td>Humanoid</td><td>휴머노이드 팔 자세 생성임. 특정 문제의 incremental 해법임</td></tr>
<tr><td>97</td><td><a href='https://arxiv.org/abs/2612.18174'>ZETA-NAV: Zero-Shot Traversability-Aware Navigation for Uncertain Off-Road Environments</a></td><td>48</td><td>6</td><td>Navigation</td><td>zero-shot traversability 오프로드 내비게이션임. 점진적 기여임</td></tr>
<tr><td>98</td><td><a href='https://arxiv.org/abs/2612.17781'>On Action-Component Subset Ratios in PPO for Factored Action Spaces</a></td><td>48</td><td>4</td><td>RL</td><td>factored action space PPO 행동 성분 비율 분석임. RL 관련이나 증분적임</td></tr>
<tr><td>99</td><td><a href='https://arxiv.org/abs/2612.17885'>DashWorld: Benchmarking Visual World Modeling on Dashboards</a></td><td>48</td><td>3</td><td>World Model</td><td>대시보드 world modeling 벤치마크로 GUI 도메인이라 로봇 연관 약함</td></tr>
<tr><td>100</td><td><a href='https://arxiv.org/abs/2612.17894'>RigSplat: Joint Scene and Rig Refinement for Multi-Sensor Driving Simulation</a></td><td>48</td><td>3</td><td>3D Vision</td><td>주행 시뮬레이션용 pose 및 rig 공동 refinement 3DGS 계열임</td></tr>
<tr><td>101</td><td><a href='https://arxiv.org/abs/2612.18033'>3D-GIFs: 3D Gaussian Infrared Fields for Multisensory Scene Reconstruction</a></td><td>48</td><td>3</td><td>3D Vision</td><td>RGB-열화상 3D Gaussian 공동 복원, 표현 확장이나 응용 한정적임</td></tr>
<tr><td>102</td><td><a href='https://arxiv.org/abs/2612.18226'>CoWISE: Jointly Training LLM Agents and World Models to Express and Use World Information</a></td><td>48</td><td>3</td><td>NLP</td><td>LLM agent와 world model을 공동 학습함. world model 관점은 있으나 텍스트 영역임</td></tr>
<tr><td>103</td><td><a href='https://arxiv.org/abs/2612.17844'>ET$^5$: Efficient Initialization for Linearizing Vision Transformers with Test-Time Training</a></td><td>48</td><td>2</td><td>LG</td><td>ViT를 TTT 모델로 선형화하는 초기화 방법, 효율 추론 관점에서 흥미로움</td></tr>
<tr><td>104</td><td><a href='https://arxiv.org/abs/2612.18686'>Autonomous Inference-Time Scaling for Multimodal Models</a></td><td>48</td><td>2</td><td>Generative</td><td>T2I 편집 inference-time scaling 학위논문임</td></tr>
<tr><td>105</td><td><a href='https://arxiv.org/abs/2612.17452'>Who Said What? Decomposing Modality Information in Multimodal Chain of Thought</a></td><td>48</td><td>2</td><td>Multimodal</td><td>PID로 multimodal CoT의 modality별 정보 의존을 step별 분해함. faithfulness 분석 틀은 새로우나 로봇 연결은 약함</td></tr>
<tr><td>106</td><td><a href='https://arxiv.org/abs/2612.17495'>MetaEnv: Scaling World Complexity in Tool Environment Synthesis</a></td><td>48</td><td>2</td><td>LG</td><td>환경의 state·rule 복잡도를 늘려 tool-use agent 학습을 개선함(평균 11.4점 이상). world complexity라는 축 제시는 좋으나 LLM tool 환경 한정임</td></tr>
<tr><td>107</td><td><a href='https://arxiv.org/abs/2612.18589'>REGENUI-BENCH: Evaluating Elicitation and Revision in Generative Interfaces</a></td><td>48</td><td>2</td><td>LG</td><td>숨은 제약 유도와 중간 요구 변경 대응을 stable/reversal 반사실 쌍으로 평가함. 기존 방법이 P2에서 1~3%라는 격차가 인상적이며 persistent task state의 필요를 보임. UI 생성 agent 한정임</td></tr>
<tr><td>108</td><td><a href='https://arxiv.org/abs/2612.18423'>Illusion of Progress: How a Single Bit of Feedback Can Overfit a Fixed Benchmark</a></td><td>48</td><td>1</td><td>LG</td><td>한 비트 피드백만 반복해도 고정 벤치마크에 과적합됨을 무작위 라벨 실험으로 보임. 평가 방법론 경고로 쓸모 있으나 해결책 기여는 작음</td></tr>
<tr><td>109</td><td><a href='https://arxiv.org/abs/2612.18702'>Token-Level Evidential Support Is Linearly Decodable from the Residual Stream</a></td><td>48</td><td>1</td><td>NLP</td><td>token별 근거 존재 여부가 residual stream에서 선형 복원됨(AUC 0.862)을 통제 실험으로 보임. hallucination 탐지의 해결 가능한 완화이나 4.2B 모델 하나이고 locality 검증이 실패함</td></tr>
<tr><td>110</td><td><a href='https://arxiv.org/abs/2612.17876'>COLORS: Continual Learning with Consolidated Orthogonal LoRA Subspaces</a></td><td>47</td><td>3</td><td>LG</td><td>직교 LoRA 부분공간 continual learning, 로봇 skill 습득 연결 가능하나 일반적임</td></tr>
<tr><td>111</td><td><a href='https://arxiv.org/abs/2612.17681'>GHOST: Geometric Human Out-of-sync Spatio-Temporal Reconstruction</a></td><td>47</td><td>2</td><td>3D Vision</td><td>비동기 멀티뷰 인체 복원 문제 설정은 신선하나 로봇 연관 약함</td></tr>
<tr><td>112</td><td><a href='https://arxiv.org/abs/2612.17981'>BoCon: An Extremely Low-Cost Universal Robot Teleoperation Framework</a></td><td>46</td><td>7</td><td>Teleoperation</td><td>저비용 범용 teleop 프레임워크임. 데이터 수집 도구 기여임</td></tr>
<tr><td>113</td><td><a href='https://arxiv.org/abs/2612.17761'>Mapless Asynchronous Coordination of Heterogeneous Robot Teams via Multi-Agent Reinforcement Learning</a></td><td>46</td><td>6</td><td>RL</td><td>mapless 이종 로봇팀 MARL 조율임. 점진적 기여임</td></tr>
<tr><td>114</td><td><a href='https://arxiv.org/abs/2612.18679'>CoSeek: Belief-Guided Regional Coordination for Decentralized Multi-Robot Target Search under Limited Communication</a></td><td>46</td><td>6</td><td>Multi-Robot</td><td>분산 다중 로봇 target search임. 점진적임</td></tr>
<tr><td>115</td><td><a href='https://arxiv.org/abs/2612.18640'>Flag or Proceed -- Investigating When AI Agents Reach Out to Humans</a></td><td>46</td><td>3</td><td>LG</td><td>agent가 사람에게 알릴지 계속할지를 전달 경로 유무별로 측정함. 전용 도구가 침묵 비율을 57%에서 25%로 낮추는 실용적 발견임. 로봇의 도움 요청 설계에 참고되나 코딩 환경 한정임</td></tr>
<tr><td>116</td><td><a href='https://arxiv.org/abs/2612.17813'>Planeswalkers: Grassmannian Learning for Parameter-Efficient Fine-Tuning</a></td><td>46</td><td>1</td><td>LG</td><td>LoRA 부분공간 도달 문제를 Grassmannian으로 정식화하고 GGCA 어댑터를 유도함. 이론적 정리는 새로우나 성능은 LoRA와 비슷한 수준임</td></tr>
<tr><td>117</td><td><a href='https://arxiv.org/abs/2612.18501'>OpenPhysics-Bench: Measuring Autonomous AI Research at the Frontier of Physics</a></td><td>46</td><td>0</td><td>LG</td><td>물리 미해결 문제 50개 벤치마크에서 agent가 30개를 기존 결과 이상으로 진전시키고 새 결과 35개를 냄. 인상적인 증거이나 로봇과 무관함</td></tr>
<tr><td>118</td><td><a href='https://arxiv.org/abs/2612.18778'>Dynamic Whole-Body Optimization for Humanoid Heavy Lifting: Real-Time Control and Dynamic Retargeting</a></td><td>45</td><td>6</td><td>Humanoid</td><td>휴머노이드 중량물 whole-body 최적화임. 고전 최적화 위주임</td></tr>
<tr><td>119</td><td><a href='https://arxiv.org/abs/2612.17758'>Second-Order Rigid-Body Dynamics Derivatives: A Recursive Method for the Vector-Tensor Product</a></td><td>45</td><td>5</td><td>Dynamics</td><td>2차 동역학 미분 재귀 알고리즘임. 궤적 최적화용 도구 기여이나 학습 주제와 거리 있음</td></tr>
<tr><td>120</td><td><a href='https://arxiv.org/abs/2612.18951'>PINE: Learning Humanoid State Estimation from Collocation Points under Physical Constraints</a></td><td>45</td><td>5</td><td>State Estimation</td><td>물리 제약 collocation으로 humanoid 상태 추정함. 점진적임</td></tr>
<tr><td>121</td><td><a href='https://arxiv.org/abs/2612.17656'>ObjBridge: Bridging Object-Level Language-3D Models to Text-to-Scene Retrieval</a></td><td>45</td><td>3</td><td>3D Vision</td><td>training-free text-to-3D scene retrieval 확장이나 로봇 직접성 약함</td></tr>
<tr><td>122</td><td><a href='https://arxiv.org/abs/2612.17606'>Emergence of Symbolic Proto-Language from Perception via Intrinsic Symmetry</a></td><td>45</td><td>2</td><td>LG</td><td>지각에서 기호 언어가 대칭성으로 창발함을 보임. 개념적으로 흥미로우나 소규모일 가능성 큼</td></tr>
<tr><td>123</td><td><a href='https://arxiv.org/abs/2612.18394'>TailKeep: Query-Agnostic Visual KV-Cache Compression via Spectral-Tail Selection</a></td><td>45</td><td>1</td><td>Multimodal</td><td>시각 KV-cache 압축 효율화임</td></tr>
<tr><td>124</td><td><a href='https://arxiv.org/abs/2612.17680'>EMMA: Energy Matching on Manifolds through Ambient Perturbations</a></td><td>45</td><td>1</td><td>Generative</td><td>inverse imaging용 explicit energy prior를 manifold상에서 학습함. 생성 모델 관점은 새로우나 로봇 거리 있음</td></tr>
<tr><td>125</td><td><a href='https://arxiv.org/abs/2612.17722'>The Arithmetic of LLM Post-Training: Merging and Distillation on a Moving Recipient</a></td><td>45</td><td>0</td><td>NLP</td><td>LLM post-training의 merging과 distillation 산술 분석임. 로봇과 거리 있음</td></tr>
<tr><td>126</td><td><a href='https://arxiv.org/abs/2612.18709'>R3Trace: Inspectable Long-Context Reasoning with Evidence Attribution</a></td><td>45</td><td>0</td><td>NLP</td><td>문서별 작은 과제로 쪼갠 evidence attribution 파이프라인과 앱 공개. 답 정확도 20% 향상이나 뉴스 QA 한정 시스템임</td></tr>
<tr><td>127</td><td><a href='https://arxiv.org/abs/2612.18078'>SCOUT: A Robot-Aware Deployment Framework for Open-Vocabulary Detection on Resource-Constrained Mobile Robots</a></td><td>44</td><td>6</td><td>Perception</td><td>자원 제한 로봇용 open-vocab 검출 배포 프레임워크임. 엔지니어링 위주임</td></tr>
<tr><td>128</td><td><a href='https://arxiv.org/abs/2612.18148'>PolySplat: Workload-Regime-Aware Rasterization for 3D Gaussian Splatting</a></td><td>44</td><td>3</td><td>3D Vision</td><td>3DGS rasterizer를 workload 영역별로 최적화해 1.42~7.87배 가속함. 시스템 엔지니어링이나 3DGS 실시간 사용에 실용적임</td></tr>
<tr><td>129</td><td><a href='https://arxiv.org/abs/2612.18411'>AuscultSafe: Learning When Not to Answer in Medical Audio-Language Models</a></td><td>44</td><td>2</td><td>Multimodal</td><td>입력 이상, audio grounding, 출력 불확실성을 합쳐 답변 보류를 학습함. 입력 단계 실패는 출력 confidence로 안 보인다는 점이 failure detection 설계에 시사점 있으나 청진 도메인 한정임</td></tr>
<tr><td>130</td><td><a href='https://arxiv.org/abs/2612.17741'>SwingState: Benchmarking How AI Forecasters Search, Revise and Commit to Decisions</a></td><td>44</td><td>1</td><td>LG</td><td>선거 예측 agent의 검색·결정 지점을 반사실 정보로 재생해 분석함. 한 번 더 검색하면 Brier loss가 줄어드는 관찰은 흥미로우나 벤치마크 성격이고 로봇과 거리 있음</td></tr>
<tr><td>131</td><td><a href='https://arxiv.org/abs/2612.17897'>When Local Progress Misleads: Reachability Judgment and Premature Completion in Tool-Calling Language Models</a></td><td>44</td><td>1</td><td>NLP</td><td>tool 연쇄에서 국소 성공이 조기 완료 선언을 부르며 residual stream의 완료 방향을 조절하면 줄어듦을 보임. 개입 가능한 기전 분석은 흥미로우나 LLM 한정임</td></tr>
<tr><td>132</td><td><a href='https://arxiv.org/abs/2612.18963'>Keep the Receipts: A Justification Ledger Helps Open LLMs Approach Frontier Performance on Dialogue Revision</a></td><td>44</td><td>0</td><td>NLP</td><td>LLM이 slot 하나만 추출하고 symbolic truth maintenance가 철회·복원을 맡는 구조임. belief revision 발상은 흥미로우나 대화 도메인 한정임</td></tr>
<tr><td>133</td><td><a href='https://arxiv.org/abs/2612.18604'>How Far Can Draft Trees Go? Establishing and Approaching the Throughput Oracle in Speculative Decoding</a></td><td>44</td><td>0</td><td>LG</td><td>speculative decoding에서 throughput 최적 tree를 정확히 푸는 oracle을 제시하고 단일 topology로 91.7% 유지함. 평균 9.2% 향상이라 이득은 보통임</td></tr>
<tr><td>134</td><td><a href='https://arxiv.org/abs/2612.18699'>Pretraining Loss Landscape Predicts Downstream Task Performance of Instruction-tuned and Quantized Large Language Models</a></td><td>44</td><td>0</td><td>NLP</td><td>사전학습 loss landscape의 국소 특징이 instruction-tuned·양자화 LLM 성능을 예측함을 보임. 가치 있는 관찰이나 동일 모델군 내로 한정됨</td></tr>
<tr><td>135</td><td><a href='https://arxiv.org/abs/2612.18291'>Stochastic Rounding Enables End-to-End Low-Precision Asynchronous RL</a></td><td>43</td><td>1</td><td>RL</td><td>stochastic rounding으로 저정밀 비동기 RL 학습함. LLM 중심임</td></tr>
<tr><td>136</td><td><a href='https://arxiv.org/abs/2612.17883'>HiPA: History-Aware Policy Adaptation for the NeurIPS 2026 RoboSynChallenge</a></td><td>42</td><td>8</td><td>Manipulation</td><td>RoboSynChallenge 10개 조작 과제용 ACT·SmolVLA policy 모음 보고서임. history-frame 게이팅 효과는 있으나 시뮬레이션만이고 새 formulation은 약함</td></tr>
<tr><td>137</td><td><a href='https://arxiv.org/abs/2612.17737'>Alpaca: An Interactive Platform for Social Robot Navigation</a></td><td>42</td><td>7</td><td>Navigation</td><td>social navigation 벤치마크 플랫폼 제안임. 시스템/인프라 기여 위주임</td></tr>
<tr><td>138</td><td><a href='https://arxiv.org/abs/2612.17905'>R$^2$EC: A Reasoning-centric Referring Expression Comprehension Benchmark with Progressive Reasoning Agent</a></td><td>42</td><td>2</td><td>Multimodal</td><td>추론 중심 REC 벤치마크로 기여가 벤치마크임</td></tr>
<tr><td>139</td><td><a href='https://arxiv.org/abs/2612.18458'>AnchorWorld: Spatially Controllable 3D World Generation via Optimal Transport</a></td><td>42</td><td>2</td><td>3D Vision</td><td>최적수송 기반 제어 가능 3D 월드 생성임</td></tr>
<tr><td>140</td><td><a href='https://arxiv.org/abs/2612.18685'>Mosaic4D: Ray-Anchored 4D Mesh Generation</a></td><td>42</td><td>2</td><td>3D Vision</td><td>ray 앵커 4D 메시 생성임</td></tr>
<tr><td>141</td><td><a href='https://arxiv.org/abs/2612.18731'>Faithful Observation-Grounded 3D Mesh Generation via Latent Forcing</a></td><td>42</td><td>2</td><td>3D Vision</td><td>관측 충실 3D 메시 생성 latent forcing임</td></tr>
<tr><td>142</td><td><a href='https://arxiv.org/abs/2612.17997'>The Power of Memory: Memory-Computation Tradeoffs in Semi-Amortized Parametric Optimization</a></td><td>42</td><td>2</td><td>LG</td><td>semi-amortized 최적화의 memory-computation tradeoff 이론임. 로봇 연결 약함</td></tr>
<tr><td>143</td><td><a href='https://arxiv.org/abs/2612.17699'>Video-GRASP: Learning to Compose Evidence for Detailed Human Activity Understanding</a></td><td>42</td><td>1</td><td>Video</td><td>근거 조합 방식 VLM 영상 이해로 일반적인 개선임</td></tr>
<tr><td>144</td><td><a href='https://arxiv.org/abs/2612.17731'>Disentanglement from Nonlinear Task Sparsity</a></td><td>42</td><td>1</td><td>LG</td><td>task sparsity에서 disentanglement 이론임. 이론적이나 로봇 거리 있음</td></tr>
<tr><td>145</td><td><a href='https://arxiv.org/abs/2612.17960'>Distinguishing Public and Private Routes in Latent Planning</a></td><td>42</td><td>1</td><td>NLP</td><td>latent planning에서 public/private route 구분 분석임. 해석가능성 흥미로우나 로봇 거리 있음</td></tr>
<tr><td>146</td><td><a href='https://arxiv.org/abs/2612.18022'>Budget-Distribution Reinforcement Learning (BDRL)</a></td><td>42</td><td>1</td><td>RL</td><td>RLVR에서 다회 샘플링 budget 분포 목표 제안임. LLM 중심이라 로봇 약함</td></tr>
<tr><td>147</td><td><a href='https://arxiv.org/abs/2612.18035'>Spectral Test-Time Adaptation for Multivariate Time Series Forecasting</a></td><td>42</td><td>1</td><td>LG</td><td>시계열 TTA에 spectral 접근임. test-time adaptation 주제이나 시계열 한정임</td></tr>
<tr><td>148</td><td><a href='https://arxiv.org/abs/2612.17463'>When Should Agents Build Reusable Tools?</a></td><td>42</td><td>1</td><td>LG</td><td>도구를 언제 만들지 순차 투자 문제로 정식화하고 최적 정책을 유도함. 이론은 깔끔하나 이득이 6.7%로 작음</td></tr>
<tr><td>149</td><td><a href='https://arxiv.org/abs/2612.18321'>How Humans Could Tame AI Agents: Contract-Based, Ontology-Grounded and Verifiable Governance of LLM Agents</a></td><td>42</td><td>1</td><td>LG</td><td>LLM을 비신뢰 제안자로 두고 결정적 monitor가 모든 효과를 판정하는 계약 기반 통제를 Lean 4로 증명함. 31개 공격 차단하나 개념 설계 위주이고 로봇과 거리 있음</td></tr>
<tr><td>150</td><td><a href='https://arxiv.org/abs/2612.17604'>Starved by Attention: Mitigating Silent Expert Death in Sparse MoEs via Transient Language-Modeling Auxiliary Loss</a></td><td>42</td><td>0</td><td>NLP</td><td>sparse MoE expert death 완화용 보조 loss임. 분석은 흥미로우나 로봇 무관함</td></tr>
<tr><td>151</td><td><a href='https://arxiv.org/abs/2612.18000'>Logits Don&#x27;t Lie: Simple Supervision Rapidly Calibrates Reasoning Models</a></td><td>42</td><td>0</td><td>NLP</td><td>단순 supervision으로 추론 모델 보정함. 보정 아이디어는 유용함</td></tr>
<tr><td>152</td><td><a href='https://arxiv.org/abs/2612.17446'>Proof-carrying hypothesis testing: certified statistical inference by AI</a></td><td>42</td><td>0</td><td>LG</td><td>AI가 형식 증명이 붙은 가설검정을 만드는 프로토콜 제안. 신선한 formulation이나 선형모형 한정이고 학계가 다름</td></tr>
<tr><td>153</td><td><a href='https://arxiv.org/abs/2612.17769'>CALM: Construct Alignment in Language Models</a></td><td>42</td><td>0</td><td>LG</td><td>construct alignment를 정식화하고 원자적 semantic intervention으로 평가가 측정 대상과 맞는지 점검함. 평가 방법론 발상은 좋으나 효과 검증은 제한적임</td></tr>
<tr><td>154</td><td><a href='https://arxiv.org/abs/2612.18252'>DartMoQP: A Unified Framework for Mixed-Precision Quantization and Pruning of Mixture-of-Experts Models</a></td><td>42</td><td>0</td><td>LG</td><td>양자화와 pruning을 0-bit 후보로 통합해 동적계획법으로 할당함. 1bpw에서 0.30에서 0.50대로 오르는 새 formulation임. MoE 압축 한정임</td></tr>
<tr><td>155</td><td><a href='https://arxiv.org/abs/2612.18543'>SROT: Semi-Relaxed Optimal Transport for Targeted Instruction Data Selection</a></td><td>42</td><td>0</td><td>NLP</td><td>semi-relaxed optimal transport로 instruction 데이터를 전역 경쟁 방식으로 선택함. 수렴·regret 이론이 있으나 데이터 선택 기법 개선임</td></tr>
<tr><td>156</td><td><a href='https://arxiv.org/abs/2612.19022'>PolyCoSci: A Recurrent Agent Harness for Polymer Discovery with Molecular Dynamics</a></td><td>42</td><td>0</td><td>LG</td><td>LLM agent가 MD 결과를 보고 고분자 후보군을 바꾸며 목표를 27~30회 평가로 달성함. 무작위 대비 근거는 명확하나 캠페인 2회 규모임</td></tr>
<tr><td>157</td><td><a href='https://arxiv.org/abs/2612.17858'>Adaptive Event Detection and Communication for Multi-Robot Supervision</a></td><td>40</td><td>5</td><td>HRI</td><td>다중 로봇 감독용 이벤트 탐지·통신임. HRI 시스템 위주임</td></tr>
<tr><td>158</td><td><a href='https://arxiv.org/abs/2612.18815'>Reinforcement Learning of Reduced-Order Models for Frontal-Plane Stability of Bipedal Systems</a></td><td>40</td><td>5</td><td>Locomotion</td><td>이족 보행 frontal plane RL 축소 모델임. 특정 문제임</td></tr>
<tr><td>159</td><td><a href='https://arxiv.org/abs/2612.18471'>HistoGym: Benchmarking Whole-Slide Navigation Agents Against Pathologists under an Observation Budget</a></td><td>40</td><td>3</td><td>Navigation</td><td>whole-slide 탐색 에이전트 벤치마크, active perception 유사하나 병리 도메인임</td></tr>
<tr><td>160</td><td><a href='https://arxiv.org/abs/2612.18710'>Adaptive Frame-Rate for Real-Time Streaming Vision-Language Models</a></td><td>40</td><td>3</td><td>Video</td><td>스트리밍 VLM 적응 frame rate 효율화임</td></tr>
<tr><td>161</td><td><a href='https://arxiv.org/abs/2612.17843'>Policy-Governed Progressive Autonomy for Vision Agents</a></td><td>40</td><td>3</td><td>CV</td><td>vision agent의 자율 실행 권한을 검증 근거로 부여하고 신뢰도 하락 시 회수하는 거버넌스임. 회수로 오류 38% 감소하나 MVTec 이상 탐지 한정이고 이상적 리뷰어를 가정함</td></tr>
<tr><td>162</td><td><a href='https://arxiv.org/abs/2612.17965'>Owl-AuraID 2.0: An Intelligent System for Scientific Understanding and Closed-Loop Instrumentation</a></td><td>40</td><td>3</td><td>LG</td><td>현미경·분광 결과를 해석해 다음 획득 동작을 정하는 closed-loop 계측 agent임. active acquisition 성격이나 정량 비교가 약한 시연 위주임</td></tr>
<tr><td>163</td><td><a href='https://arxiv.org/abs/2612.17984'>PACE: Progressive Arbitration of Clicks with Evidence for Training-Free GUI Grounding</a></td><td>40</td><td>2</td><td>Multimodal</td><td>GUI grounding training-free 테스트타임 개선임</td></tr>
<tr><td>164</td><td><a href='https://arxiv.org/abs/2612.18683'>Photometric Stereo Prior Boosted Sparse Multi-View Stereo</a></td><td>40</td><td>2</td><td>3D Vision</td><td>photometric stereo prior로 sparse MVS 개선임</td></tr>
<tr><td>165</td><td><a href='https://arxiv.org/abs/2612.18115'>Bayesian Hamiltonian Neural Networks for Scalable Probabilistic Dynamics Learning</a></td><td>40</td><td>2</td><td>LG</td><td>Bayesian Hamiltonian NN으로 동역학 불확실성 학습함. 로봇 dynamics에 응용 가능하나 증분적임</td></tr>
<tr><td>166</td><td><a href='https://arxiv.org/abs/2612.17878'>HARVEST: Harnessing Analogical Rescue from Verified Experience for Self-Training Language Agents</a></td><td>40</td><td>2</td><td>NLP</td><td>검증된 경험의 유추로 agent self-training함. 약간의 agent 학습 관련성 있음</td></tr>
<tr><td>167</td><td><a href='https://arxiv.org/abs/2612.17862'>Where Does 4-Bit Quantization Break the Safety of Vision-Language Models?</a></td><td>40</td><td>1</td><td>Multimodal</td><td>4-bit 양자화가 VLM 안전성에 미치는 영향 분석임</td></tr>
<tr><td>168</td><td><a href='https://arxiv.org/abs/2612.18134'>From Critique to Credit: Grounding VLM Feedback for Image Editing</a></td><td>40</td><td>1</td><td>Generative</td><td>VLM 피드백 기반 편집 RL credit assignment임</td></tr>
<tr><td>169</td><td><a href='https://arxiv.org/abs/2612.18327'>UniVAD: A Unified Framework for Detecting Unseen Anomalies with Visual Test-Time Prompts</a></td><td>40</td><td>1</td><td>CV</td><td>test-time visual prompt 기반 통합 이상 탐지임</td></tr>
<tr><td>170</td><td><a href='https://arxiv.org/abs/2612.18497'>An Approach and Evaluation of Visual Counterfactual Explanations Using Semantic Parts Metadata</a></td><td>40</td><td>1</td><td>CV</td><td>시각 counterfactual 설명 semantic parts 기반임</td></tr>
<tr><td>171</td><td><a href='https://arxiv.org/abs/2612.18510'>SketchSmith: Seeing What Should Be There, Not Just What Is Drawn</a></td><td>40</td><td>1</td><td>Multimodal</td><td>스케치 누락 부분 추론 벤치마크임</td></tr>
<tr><td>172</td><td><a href='https://arxiv.org/abs/2612.17688'>Local Beats Global: Exploiting Low-Fidelity Structure in High-Dimensional Multi-Fidelity Bayesian Optimisation</a></td><td>40</td><td>1</td><td>LG</td><td>고차원 multi-fidelity BO에서 local 구조를 활용함. 로봇 직접 관련 없음</td></tr>
<tr><td>173</td><td><a href='https://arxiv.org/abs/2612.18021'>Sample-Wise Optimisation Geometry for Discovering Domain Specialists Around Pretrained Models</a></td><td>40</td><td>1</td><td>LG</td><td>사전학습 모델 주변 domain specialist 탐색 기하임. 로봇 거리 있음</td></tr>
<tr><td>174</td><td><a href='https://arxiv.org/abs/2612.18094'>How Editable Is OOD Generalization? Exploring Beyond Trained Weights</a></td><td>40</td><td>1</td><td>LG</td><td>OOD 일반화 편집 가능성을 weight 공간 탐색으로 분석함. 로봇 거리 있음</td></tr>
<tr><td>175</td><td><a href='https://arxiv.org/abs/2612.18399'>Accelerating Neural Network Training with Augmented Koopman Dynamics</a></td><td>40</td><td>1</td><td>LG</td><td>Koopman으로 신경망 학습 가속임. 참신하나 로봇 무관함</td></tr>
<tr><td>176</td><td><a href='https://arxiv.org/abs/2612.18839'>Learning Inference Clocks for Finite-Step Generative ODEs</a></td><td>40</td><td>1</td><td>Generative</td><td>generative ODE solver 평가 시점을 학습함. 샘플링 효율 관련임</td></tr>
<tr><td>177</td><td><a href='https://arxiv.org/abs/2612.18841'>How Much Perceptual Information Does a Question Need? A Cumulative Textual-Information Audit of Multimodal Benchmarks</a></td><td>40</td><td>1</td><td>Multimodal</td><td>질문마다 필요한 텍스트 설명 수준을 재서 멀티모달 벤치마크의 19.4%가 미디어 없이 풀림을 보임. 평가 신뢰성 점검에 유용하나 방법은 단순함</td></tr>
<tr><td>178</td><td><a href='https://arxiv.org/abs/2612.17616'>TCut: Biadjacency Transpose Graphs and Degree-Based Cluster Estimation for Unsupervised Zero-Shot Image Segmentation</a></td><td>40</td><td>0</td><td>CV</td><td>SD self-attention 그래프 기반 zero-shot 분할이나 incremental임</td></tr>
<tr><td>179</td><td><a href='https://arxiv.org/abs/2612.17785'>READ: Evidence-Grounded Memorization Mitigation in Vision-Language Models</a></td><td>40</td><td>0</td><td>Multimodal</td><td>LoRA VLM 암기 완화로 로봇 연관 약함</td></tr>
<tr><td>180</td><td><a href='https://arxiv.org/abs/2612.17983'>C2F-GRPO: Coarse-to-Fine Prompt Exploration and Selective Trajectory Projection for Diverse Text-to-Image Generation</a></td><td>40</td><td>0</td><td>Generative</td><td>T2I GRPO 다양성 개선으로 로봇 무관함</td></tr>
<tr><td>181</td><td><a href='https://arxiv.org/abs/2612.17821'>Learning Controllable Trade-offs in Language Models</a></td><td>40</td><td>0</td><td>NLP</td><td>LM 정확도-비용 trade-off 제어 학습임. 로봇 무관함</td></tr>
<tr><td>182</td><td><a href='https://arxiv.org/abs/2612.17909'>Manifold Recrystallization: Phase Transitions, Geometric Barriers, and Capability Survival in Large Language Models</a></td><td>40</td><td>0</td><td>NLP</td><td>LLM 지식 구조 manifold 위상전이 이론임. 로봇 무관함</td></tr>
<tr><td>183</td><td><a href='https://arxiv.org/abs/2612.17911'>Two-Stage Manifold Condensation and Re-Expansion: A Geometric Account of Emergence in Pre-Training</a></td><td>40</td><td>0</td><td>NLP</td><td>사전학습 emergence의 기하학적 설명임. 로봇 무관함</td></tr>
<tr><td>184</td><td><a href='https://arxiv.org/abs/2612.18616'>Treecode Attention: Multipole Far-Field Approximations for Sub-Linear Long-Context LLM Decoding on GPUs</a></td><td>40</td><td>0</td><td>NLP</td><td>multipole 근사로 long-context decoding 가속함. 효율화이나 로봇 무관함</td></tr>
<tr><td>185</td><td><a href='https://arxiv.org/abs/2612.17467'>DSALT: Sparse Attention with Adaptive Windows and Content-Selected Landmarks</a></td><td>40</td><td>0</td><td>LG</td><td>sparse attention 적응 window 제안임. 효율 연구이나 로봇 무관함</td></tr>
<tr><td>186</td><td><a href='https://arxiv.org/abs/2612.18774'>The Language Energy Tax: Tokenization, Prompt Language, and Inference Cost in Multilingual LLMs</a></td><td>40</td><td>0</td><td>NLP</td><td>토큰 수가 언어별 추론 에너지 차이를 거의 설명함(R2 92~99%)을 측정함. 측정 감사 성격이고 방법 novelty 낮음</td></tr>
<tr><td>187</td><td><a href='https://arxiv.org/abs/2612.17689'>Autonomous LLM-Guided Search Translates 2D Chemical Probing into Accurate 3D RNA Tertiary Ensembles</a></td><td>40</td><td>0</td><td>LG</td><td>frozen LLM agent가 2D 화학 probing을 3D 거리 제약으로 바꿔 RNA를 접음. LLM 유도 탐색 사례이나 생물 도메인임</td></tr>
<tr><td>188</td><td><a href='https://arxiv.org/abs/2612.17986'>RetroGraft: Verifier-Guided Multi-Scale Repair for LLM-Based Retrosynthesis Planning</a></td><td>40</td><td>0</td><td>LG</td><td>verifier 피드백으로 역합성 경로를 단계별 수리하고 test-time scaling으로 성공률 94.2%를 냄. 검증기 기반 수리 구조는 좋으나 화학 한정임</td></tr>
<tr><td>189</td><td><a href='https://arxiv.org/abs/2612.18238'>Management-Driven AI Agent Teams for Accelerating Computational Engineering Research</a></td><td>40</td><td>0</td><td>LG</td><td>LLM agent 팀과 관리자 루프로 공학 문제 방법 개발을 자동화해 전문가 방법을 앞섬. 3개 문제 한정이고 일반성 근거는 약함</td></tr>
<tr><td>190</td><td><a href='https://arxiv.org/abs/2612.18257'>Micro-Level Inductive Bias Enables Macro-Level Learning of Neural Agent-Based Models</a></td><td>40</td><td>0</td><td>LG</td><td>잘못 지정된 고전 ABM으로 neural ABM을 사전학습해 macro-only 학습의 식별 문제를 완화함. 이론 보장이 있으나 장난감 모델 실험임</td></tr>
<tr><td>191</td><td><a href='https://arxiv.org/abs/2612.18592'>ELDA: Repair-Free Autoregressive Generation of Gate-Level Circuit Graphs via Endpoint-Level Demand Assignment</a></td><td>40</td><td>0</td><td>LG</td><td>endpoint 단위 demand 할당으로 repair 없이 게이트 수준 회로를 생성함. 100% 유효하나 EDA 도메인임</td></tr>
<tr><td>192</td><td><a href='https://arxiv.org/abs/2612.18077'>DiffusionPack: Offline Bin Packing with Custom Human Preferences</a></td><td>38</td><td>3</td><td>Planning</td><td>선호 반영 3D bin packing diffusion임. 로봇 학습 관련성 낮음</td></tr>
<tr><td>193</td><td><a href='https://arxiv.org/abs/2612.17632'>UnsupTissueFlow: Motion-guided Unsupervised Soft Tissue Segmentation</a></td><td>38</td><td>2</td><td>CV</td><td>수술영상 모션 기반 비지도 분할로 응용 한정적임</td></tr>
<tr><td>194</td><td><a href='https://arxiv.org/abs/2612.17744'>EmbroiderAnything: Machine-Ready Embroidery Patterns from Images in the Wild</a></td><td>38</td><td>2</td><td>CV</td><td>이미지에서 자수 패턴 생성 응용으로 흥미롭지만 핵심 주제와 거리 있음</td></tr>
<tr><td>195</td><td><a href='https://arxiv.org/abs/2612.17788'>Recovering Variable-Level Sensitivities in Controlled Koopman Models</a></td><td>38</td><td>2</td><td>LG</td><td>제어 Koopman 모델 변수 민감도 복원임. 로봇 연결 약함</td></tr>
<tr><td>196</td><td><a href='https://arxiv.org/abs/2612.18434'>Surface-Anchored Correspondence Injection for Video Reshooting</a></td><td>38</td><td>1</td><td>Video</td><td>비디오 reshooting 대응 주입임</td></tr>
<tr><td>197</td><td><a href='https://arxiv.org/abs/2612.18674'>SLA: Sample- and Layer-Adaptive Acceleration for Multimodal In-Context Learning Models</a></td><td>38</td><td>1</td><td>Multimodal</td><td>M-ICL 샘플 및 층 적응 가속임</td></tr>
<tr><td>198</td><td><a href='https://arxiv.org/abs/2612.18990'>What, Where, Why: Explainable Weight-Space Debiasing of Vision-Language Models</a></td><td>38</td><td>1</td><td>Multimodal</td><td>VLM weight-space debiasing 설명 가능성 개선임. 로봇과 거리 있고 증분적임</td></tr>
<tr><td>199</td><td><a href='https://arxiv.org/abs/2612.17617'>Neural Networks for the Representation of Physical Systems: What Do They Learn?</a></td><td>38</td><td>1</td><td>LG</td><td>물리계 표현용 신경망 설계 선택 분석임. 로봇 연결 약함</td></tr>
<tr><td>200</td><td><a href='https://arxiv.org/abs/2612.18323'>ColorGUI Technical Report: A Robust Real-Device Mobile GUI Agent Built on Model-Harness Co-Evolution</a></td><td>38</td><td>1</td><td>LG</td><td>모바일 GUI agent에 실패 기반 SOP 진화와 offline·online RL을 결합한 기술 보고서임. 성공률 76.7%이나 내부 벤치마크 의존 엔지니어링임</td></tr>
<tr><td>201</td><td><a href='https://arxiv.org/abs/2612.18362'>Language Models Monitor but Avoid Epistemic Uncertainty Mediated by Instruction</a></td><td>38</td><td>1</td><td>NLP</td><td>LLM이 epistemic uncertainty를 감시하면서도 회피함을 bandit 과제와 steering으로 보임. 탐색 실패 원인 분석은 흥미로우나 장난감 과제 한정임</td></tr>
<tr><td>202</td><td><a href='https://arxiv.org/abs/2612.18617'>A Meta Framework for Passive Learning</a></td><td>38</td><td>1</td><td>LG</td><td>DFA·LTL·CFG 등 passive learning을 SAT로 통합하는 meta framework임. 보상 기계 학습과 이론적으로 닿으나 실험이 없음</td></tr>
<tr><td>203</td><td><a href='https://arxiv.org/abs/2612.18341'>Separate and Calibrate: Training-Free Same-Object Recognition with MLLMs</a></td><td>38</td><td>0</td><td>Multimodal</td><td>MLLM same-object 인식 training-free 개선임</td></tr>
<tr><td>204</td><td><a href='https://arxiv.org/abs/2612.17933'>MinCPSD: Distillation of a Black-Box Model into a Thinking Model with Minimal Contrastive On-Policy Self-Distillation</a></td><td>38</td><td>0</td><td>NLP</td><td>black-box 모델을 thinking model로 distill함. 로봇 무관함</td></tr>
<tr><td>205</td><td><a href='https://arxiv.org/abs/2612.18371'>Discrete Weight Updates for Extreme Low-Bit Training without Master Weights</a></td><td>38</td><td>0</td><td>LG</td><td>master weight 없는 극저비트 학습임. 효율 학습이나 로봇 거리 멈</td></tr>
<tr><td>206</td><td><a href='https://arxiv.org/abs/2612.18451'>Config2Weights: Generating LLM Initializations from Architecture Configurations</a></td><td>38</td><td>0</td><td>NLP</td><td>아키텍처 config로 LLM 초기 weight 생성함. 검증 범위 불명임</td></tr>
<tr><td>207</td><td><a href='https://arxiv.org/abs/2612.18878'>Multi-Stream Residuals Carry Their Own Bias</a></td><td>38</td><td>0</td><td>NLP</td><td>multi-stream residual의 게이트 bias 분석임</td></tr>
<tr><td>208</td><td><a href='https://arxiv.org/abs/2612.17562'>Accelerating Learned Sparse Attention via Low-bit Indexing with Grouped Execution and Refinement</a></td><td>38</td><td>0</td><td>LG</td><td>저비트 indexing sparse attention 가속임. 효율 연구임</td></tr>
<tr><td>209</td><td><a href='https://arxiv.org/abs/2612.17704'>Depth Without Composition: Why Pretrained Looped Language Models Fail Latent Two-Hop Reasoning</a></td><td>38</td><td>0</td><td>NLP</td><td>looped LM 2-hop 추론 실패 분석임</td></tr>
<tr><td>210</td><td><a href='https://arxiv.org/abs/2612.17422'>Disentangling Answer Correctness and Evidence Provenance in Retrieval-Augmented Generation for Engineering Standards</a></td><td>38</td><td>0</td><td>NLP</td><td>RAG에서 정답 정확도와 출처 추적 성공이 따로 움직임(90% 대 4%)을 보임. 평가 층 분리는 유용하나 단일 모델 소규모 실험임</td></tr>
<tr><td>211</td><td><a href='https://arxiv.org/abs/2612.17425'>Parasitic-Free Three-Frequency Laws for Positive Relaxation Ports</a></td><td>38</td><td>0</td><td>LG</td><td>기생 성분을 소거하는 세 주파수 닫힌 형식 법칙을 제시함. 아이디어는 깔끔하나 전기화학 임피던스 도메인임</td></tr>
<tr><td>212</td><td><a href='https://arxiv.org/abs/2612.17588'>The Agreement Trap in Human-AI Decision-Making</a></td><td>38</td><td>0</td><td>LG</td><td>screener와 전문가의 과도한 일치가 무작위보다 나쁠 수 있음을 분석 모형으로 보임. 흥미로운 이론이나 채용 도메인 한정임</td></tr>
<tr><td>213</td><td><a href='https://arxiv.org/abs/2612.18044'>GOAT: Learning Geometry-Guided Mapping via Optimal Transport for Fast Adsorption Configuration Identification</a></td><td>38</td><td>0</td><td>LG</td><td>텍스트 descriptor에서 구조로 가는 optimal transport로 흡착 에너지를 기하 없이 12배 빠르게 예측함. 발상은 좋으나 촉매 도메인 한정임</td></tr>
<tr><td>214</td><td><a href='https://arxiv.org/abs/2612.18227'>Separating Weight-Derived and Activation-Dependent Components of Adjacent-Layer KV Dependencies for KV Cache Compression</a></td><td>38</td><td>0</td><td>LG</td><td>인접 층 KV 의존을 가중치 유래와 활성 의존으로 분해해 저비트 KV 압축을 개선함. 관찰은 깔끔하나 LLM 추론 효율 한정임</td></tr>
<tr><td>215</td><td><a href='https://arxiv.org/abs/2612.18356'>Beyond Outcome: Trajectory-Driven Prompt Optimization via Multi-Dimensional Rewards</a></td><td>38</td><td>0</td><td>NLP</td><td>prompt 최적화 과정 자체를 process reward로 학습하는 ProPO임. GRPO 기반으로 개선하나 prompt 최적화 틈새 분야임</td></tr>
<tr><td>216</td><td><a href='https://arxiv.org/abs/2612.18769'>RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recursive Self-Improvement</a></td><td>38</td><td>0</td><td>LG</td><td>자율 연구와 recursive self-improvement 평가 프레임워크. 순진한 진화가 negative transfer를 낳는다는 발견은 있으나 벤치마크 성격임</td></tr>
<tr><td>217</td><td><a href='https://arxiv.org/abs/2612.18956'>Containing Rogue AI Swarms with Defender Agents</a></td><td>38</td><td>0</td><td>LG</td><td>방어 agent가 rogue agent swarm의 장악 시간을 45%에서 4%로 줄임. 흥미로운 설정이나 사이버 레인지 한정이고 측정 오염 문제가 있음</td></tr>
<tr><td>218</td><td><a href='https://arxiv.org/abs/2612.18633'>Uncertainty-Guided Path Planning for Robust Underwater Localization</a></td><td>36</td><td>5</td><td>Localization</td><td>수중 위치추정용 불확실성 경로 계획임. 응용 특화임</td></tr>
<tr><td>219</td><td><a href='https://arxiv.org/abs/2612.18940'>Asymptotically Optimal Sampling-Based Motion Planning by Anytime Incremental Lazy Bidirectional Heuristic Search</a></td><td>36</td><td>3</td><td>Planning</td><td>점근 최적 sampling 기반 경로 계획임. 고전 알고리즘임</td></tr>
<tr><td>220</td><td><a href='https://arxiv.org/abs/2612.17794'>RivetAR: Continuous Dynamic Anchoring for Mobile Augmented Reality</a></td><td>36</td><td>2</td><td>CV</td><td>모바일 AR 객체 포즈 추적 엔지니어링 성격임</td></tr>
<tr><td>221</td><td><a href='https://arxiv.org/abs/2612.18843'>ImIBR: Inter-modal Information Bottleneck Reconstruction Framework for Robust Multimodal Learning with Incomplete Modalities</a></td><td>36</td><td>1</td><td>Multimodal</td><td>결측 modality 강건 multimodal 학습임. 증분적임</td></tr>
<tr><td>222</td><td><a href='https://arxiv.org/abs/2612.18124'>CardKS: Residual Key-Structure Modeling for Long-Horizon Decisions</a></td><td>36</td><td>1</td><td>RL</td><td>카드게임 잔여 패 구조를 탐색해 후보를 거르고 PPO를 학습함. long-horizon 결정이나 게임 특화 설계임</td></tr>
<tr><td>223</td><td><a href='https://arxiv.org/abs/2612.18712'>AAFT: Anatomy-Aware Federated Fine-Tuning for Communication-Efficient VLM Adaptation</a></td><td>36</td><td>1</td><td>Multimodal</td><td>VLM 연합 미세조정에서 모듈별 적응 비대칭을 근거로 통신량을 63% 줄임. 효율화 기법이고 incremental함</td></tr>
<tr><td>224</td><td><a href='https://arxiv.org/abs/2612.17974'>A Conditional Diffusion-based Model with Adaptive Transformation Fields for Probabilistic Forecasting</a></td><td>36</td><td>0</td><td>Generative</td><td>확률 예측용 conditional diffusion임. 증분적임</td></tr>
<tr><td>225</td><td><a href='https://arxiv.org/abs/2612.18209'>Beyond the Gate: Contribution-Aware Expert Skipping for MoE LLMs</a></td><td>36</td><td>0</td><td>NLP</td><td>MoE expert skipping임. 효율화 증분적임</td></tr>
<tr><td>226</td><td><a href='https://arxiv.org/abs/2612.18466'>Active Preference Learning Under Deployment Shift and Ties</a></td><td>36</td><td>0</td><td>NLP</td><td>active preference learning임. 로봇 연결 약함</td></tr>
<tr><td>227</td><td><a href='https://arxiv.org/abs/2612.18631'>Can We Linearize Transformers without Training? An Analysis of Random Feature Approximation for Attention Maps</a></td><td>36</td><td>0</td><td>NLP</td><td>training-free attention linearization 분석임</td></tr>
<tr><td>228</td><td><a href='https://arxiv.org/abs/2612.18111'>Gordian: Cutting the Knot to Upcycle Transformers into Position-Free Long-Context Hybrids</a></td><td>36</td><td>0</td><td>LG</td><td>Transformer를 position-free 하이브리드로 변환함</td></tr>
<tr><td>229</td><td><a href='https://arxiv.org/abs/2612.19027'>True Friends: Cross-Lingual Alignment for Similar Words in Subword, Character-Based and PIXEL Models</a></td><td>36</td><td>0</td><td>NLP</td><td>subword·character·PIXEL 입력 표현의 교차언어 정렬을 true friends 데이터로 비교함. 표현 분석이나 소규모 probing임</td></tr>
<tr><td>230</td><td><a href='https://arxiv.org/abs/2612.17756'>SpectraNet: An Experimental Multimodal Spectroscopy Benchmark for Material Identification</a></td><td>36</td><td>0</td><td>LG</td><td>Raman·XRD 등 분광 24만 건 벤치마크와 LLM 식별 평가(정답 2.26%). 자원은 유용하나 도메인이 다름</td></tr>
<tr><td>231</td><td><a href='https://arxiv.org/abs/2612.17823'>Representing Unseen Tokens by Direct Weight Editing: An LLM-Agent Study on Security-Patch Classifiers</a></td><td>36</td><td>0</td><td>LG</td><td>LLM agent가 가중치를 직접 편집해 미학습 토큰 임베딩 결함을 고침. 발상은 특이하나 F1 상승이 2.3점 이하이고 적용 범위가 좁음</td></tr>
<tr><td>232</td><td><a href='https://arxiv.org/abs/2612.17853'>CaliDoc: Calibrated Field-Level Risk and Annotation Auditing for Document Information Extraction</a></td><td>36</td><td>0</td><td>CV</td><td>문서 추출에 field 단위 conformal risk control과 annotation audit를 적용함. 문제 지적은 타당하나 도메인이 좁음</td></tr>
<tr><td>233</td><td><a href='https://arxiv.org/abs/2612.17898'>SPIFFY-MCMC: Speed-Partitioned InFerence with Fidelity laYers for MCMC</a></td><td>36</td><td>0</td><td>LG</td><td>다중 fidelity와 fast-slow MCMC를 결합하고 수렴 보장을 증명함. 이론은 탄탄하나 로봇과 무관함</td></tr>
<tr><td>234</td><td><a href='https://arxiv.org/abs/2612.18054'>RefCompiler: Compiling Declarative Specifications over Opaque Data References for Tool-Augmented LLM Agents</a></td><td>36</td><td>0</td><td>LG</td><td>opaque 데이터 handle과 선언적 spec 컴파일로 표 데이터 시각화 agent의 수치 충실도 97.9%를 냄. 토큰 99.3% 절감은 좋으나 도메인 특화 엔지니어링임</td></tr>
<tr><td>235</td><td><a href='https://arxiv.org/abs/2612.18093'>FATES: Training-Free Multi-Scale Evidence Aggregation for Time-Series Anomaly Detection</a></td><td>36</td><td>0</td><td>LG</td><td>세 witness 통계를 다중 스케일로 합치는 training-free 시계열 이상 탐지임. 학습 기반과 유의차 없고 transductive 보정에 의존함</td></tr>
<tr><td>236</td><td><a href='https://arxiv.org/abs/2612.18185'>Convergence-Aware Temporal Exit for Efficient Spiking Neural Network Inference</a></td><td>36</td><td>0</td><td>LG</td><td>SNN 예측 일관성으로 조기 종료해 timestep 67.6% 절감함. 효율화 기법이나 SNN 틈새 분야임</td></tr>
<tr><td>237</td><td><a href='https://arxiv.org/abs/2612.18531'>Edge-Authored, Cloud-Advised: Sparse Candidate Guidance for Collaborative LLM Decoding</a></td><td>36</td><td>0</td><td>NLP</td><td>클라우드가 sparse 후보를 주고 edge가 logit bias로 반영하는 협력 디코딩임. 준수율 96~98%이나 설정이 좁음</td></tr>
<tr><td>238</td><td><a href='https://arxiv.org/abs/2612.18807'>Axiomatic Bridge Worlds: A Resource for Evaluating Conceptual Bridge Formation in Large Language Models</a></td><td>36</td><td>0</td><td>LG</td><td>공리 세계에서 추상 bridge 형성을 평가하는 합성 벤치마크. 표현에 따른 admissibility 격차는 흥미로우나 수학 창의성 한정임</td></tr>
<tr><td>239</td><td><a href='https://arxiv.org/abs/2612.19017'>Mathematica Incognita: Characterizing Open-Ended Mathematical Exploration in Language Models</a></td><td>36</td><td>0</td><td>LG</td><td>방정식 이론에서 LM의 열린 탐색의 유용성과 아이디어 다양성을 측정함. 평가 설계는 신선하나 수학 한정임</td></tr>
<tr><td>240</td><td><a href='https://arxiv.org/abs/2612.18388'>MANTA: A Rideable Mobile Manipulator Equipped with a Hyper-Redundant Tail Shared for Manipulation, Transport, and Mobility Assistance</a></td><td>35</td><td>5</td><td>Mobile Manipulation</td><td>tail 장착 rideable 모바일 매니퓰레이터임. 하드웨어 설계 위주임</td></tr>
<tr><td>241</td><td><a href='https://arxiv.org/abs/2612.19001'>Monocular-Inertial Multi-Gate State Estimation for Real-Time Autonomous Drone Racing</a></td><td>35</td><td>4</td><td>Drone</td><td>드론 레이싱 단안-관성 상태 추정임. 특수 응용임</td></tr>
<tr><td>242</td><td><a href='https://arxiv.org/abs/2612.18814'>When Does a Learned Residual Help a Physics-Based EKF? A Leak-Free Study on NCLT</a></td><td>35</td><td>3</td><td>State Estimation</td><td>학습 잔차 EKF 유용성 연구임. 로봇 학습 관련성 낮음</td></tr>
<tr><td>243</td><td><a href='https://arxiv.org/abs/2612.18182'>H-SynerFlow: Learning Synergetic Spatio-Temporal Flows via Hypergraph Structures for Action Quality Assessment</a></td><td>35</td><td>1</td><td>Video</td><td>장기 action quality assessment hypergraph 모델링임</td></tr>
<tr><td>244</td><td><a href='https://arxiv.org/abs/2612.18273'>Prior Learning for Variational Human Pose Generation</a></td><td>35</td><td>1</td><td>CV</td><td>변분 인체 포즈 생성 prior 학습임</td></tr>
<tr><td>245</td><td><a href='https://arxiv.org/abs/2612.18287'>Solving PDEs on Spaces of Probability Measures: Applications to HJB and Mean Field Game Master Equations</a></td><td>35</td><td>1</td><td>LG</td><td>확률측도 공간 PDE를 GP로 풂. 수학적임</td></tr>
<tr><td>246</td><td><a href='https://arxiv.org/abs/2612.18345'>Constrained Online Feature Refreshing for Distributed Inference with Stale Inputs</a></td><td>35</td><td>1</td><td>LG</td><td>stale feature 갱신 제약 최적화임. 분산 추론 문제임</td></tr>
<tr><td>247</td><td><a href='https://arxiv.org/abs/2612.18348'>DROVER: Diffusion-Based Routing with Verbal Preferences</a></td><td>35</td><td>1</td><td>Generative</td><td>vehicle routing diffusion과 verbal preference임. 로봇 연결 약함</td></tr>
<tr><td>248</td><td><a href='https://arxiv.org/abs/2612.18964'>Forgetting in Continual Kernel Ridge Regression with a Fixed Coreset</a></td><td>35</td><td>1</td><td>LG</td><td>고정 coreset 연속 kernel ridge forgetting 분석임. 이론임</td></tr>
<tr><td>249</td><td><a href='https://arxiv.org/abs/2612.17605'>Physics First Exam: Can Frontier Agents Complete Foundational Physics Experiments?</a></td><td>35</td><td>1</td><td>NLP</td><td>물리 실험 수행 agent 평가임. 벤치마크 위주임</td></tr>
<tr><td>250</td><td><a href='https://arxiv.org/abs/2612.17735'>Left Is Not Right: Training Flips Decide the Side Cue, and Test-Time Flips Must Match It</a></td><td>35</td><td>0</td><td>CV</td><td>좌우 flip augmentation 분석 의료 분할 중심으로 범위 좁음</td></tr>
<tr><td>251</td><td><a href='https://arxiv.org/abs/2612.17929'>Fast Cross-Domain Image Composition via One-Step Inversion</a></td><td>35</td><td>0</td><td>Generative</td><td>one-step inversion 이미지 합성, 속도 개선 위주임</td></tr>
<tr><td>252</td><td><a href='https://arxiv.org/abs/2612.18943'>Qwen-Image-2.1: A General, Fast, and Strong Open Image Generation Foundation Model</a></td><td>35</td><td>0</td><td>Generative</td><td>오픈 이미지 생성 파운데이션 모델 기술보고임</td></tr>
<tr><td>253</td><td><a href='https://arxiv.org/abs/2612.17661'>Label-Free Corrections for Embedding Routers and Decision Models</a></td><td>35</td><td>0</td><td>LG</td><td>embedding router label-free 보정임. 로봇 무관함</td></tr>
<tr><td>254</td><td><a href='https://arxiv.org/abs/2612.17720'>Poisoning Preference Learning through Indirect Behavioral Comparisons</a></td><td>35</td><td>0</td><td>NLP</td><td>preference learning 데이터 poisoning 공격임. 로봇 무관함</td></tr>
<tr><td>255</td><td><a href='https://arxiv.org/abs/2612.17825'>FourKoopNet: Learning Reusable Representations of Weather Dynamics with Koopman Evolution</a></td><td>35</td><td>0</td><td>LG</td><td>날씨 Koopman 표현임. 로봇 무관함</td></tr>
<tr><td>256</td><td><a href='https://arxiv.org/abs/2612.18001'>Back to Reverse-Time Dynamics: Quantifying Intrinsic Text-Conditioned Jailbreak Sensitivity in Text-to-Image Generative Models</a></td><td>35</td><td>0</td><td>Generative</td><td>T2I jailbreak 민감도 분석임. 로봇 무관함</td></tr>
<tr><td>257</td><td><a href='https://arxiv.org/abs/2612.18354'>Thermodynamic Approach and Saddle-Dominated Capacity of the LSE Dense Associative Memory</a></td><td>35</td><td>0</td><td>LG</td><td>dense associative memory 용량 이론임. 로봇 memory와 거리 멈</td></tr>
<tr><td>258</td><td><a href='https://arxiv.org/abs/2612.17468'>Millrace: Efficient Pipelined Training for Speculative Decoding</a></td><td>35</td><td>0</td><td>LG</td><td>speculative decoding 파이프라인 학습임. 엔지니어링 위주임</td></tr>
<tr><td>259</td><td><a href='https://arxiv.org/abs/2612.17915'>ECS: Error-Clustered Steering for Post-Training Correction of Language Models</a></td><td>35</td><td>0</td><td>NLP</td><td>오류 군집 steering 사후 교정임</td></tr>
<tr><td>260</td><td><a href='https://arxiv.org/abs/2612.17973'>Learning to Revise When Updates Arrive Mid-Reasoning</a></td><td>35</td><td>0</td><td>NLP</td><td>추론 중 업데이트 수정 학습임</td></tr>
<tr><td>261</td><td><a href='https://arxiv.org/abs/2612.18003'>Self-Awareness in Frontier Language Models</a></td><td>35</td><td>0</td><td>NLP</td><td>frontier 모델 자기 인식 분석임</td></tr>
<tr><td>262</td><td><a href='https://arxiv.org/abs/2612.18590'>Characterizing Native-Language Variation in Learner English Representations</a></td><td>35</td><td>0</td><td>NLP</td><td>frozen encoder에서 L1 변이가 선형 복원됨을 통제 실험으로 보인 probing 분석임. 발견은 깔끔하나 영향 범위가 좁음</td></tr>
<tr><td>263</td><td><a href='https://arxiv.org/abs/2612.17801'>How Humans Search the Scientific Landscape: Exploration, Impact, and Lessons for Autonomous AI Scientists</a></td><td>35</td><td>0</td><td>LG</td><td>논문·인용 데이터로 인간 과학의 탐색 패턴을 분석하고 AI scientist에 시사점을 논함. 관찰 연구이고 방법 기여는 약함</td></tr>
<tr><td>264</td><td><a href='https://arxiv.org/abs/2612.19037'>SCHetch: Benchmarking VLMs for Verifiable PCB Schematic Reconstruction from Images</a></td><td>34</td><td>1</td><td>Multimodal</td><td>PCB 회로도 복원 VLM 벤치마크임. 벤치마크 위주이며 로봇 관련성 낮음</td></tr>
<tr><td>265</td><td><a href='https://arxiv.org/abs/2612.17666'>A Neural Network-based Framework for Non-convex Multistage Stochastic Optimization</a></td><td>34</td><td>1</td><td>LG</td><td>비볼록 다단계 확률 최적화 신경망 프레임워크임. 일반 최적화 주제임</td></tr>
<tr><td>266</td><td><a href='https://arxiv.org/abs/2612.18046'>DraftCAD-Bench: Every DrawingCounts inParametricCADGeneration</a></td><td>34</td><td>1</td><td>CV</td><td>CAD 생성 벤치마크임. 벤치마크 위주임</td></tr>
<tr><td>267</td><td><a href='https://arxiv.org/abs/2612.18425'>An Epistemic First-Order Modal Logic for Actual Causality</a></td><td>34</td><td>1</td><td>LG</td><td>actual causality를 1차 modal logic ES로 단순하게 다룸. 인과 추론 이론이나 순수 논리 연구라 실험이 없음</td></tr>
<tr><td>268</td><td><a href='https://arxiv.org/abs/2612.18557'>FedIBS: Federated Vision-Language Adaptation via Intrinsic Bias Selection</a></td><td>34</td><td>0</td><td>Multimodal</td><td>federated VLM adaptation임. 증분적임</td></tr>
<tr><td>269</td><td><a href='https://arxiv.org/abs/2612.18660'>Towards reliable label-free performance estimation under distribution shift</a></td><td>34</td><td>0</td><td>CV</td><td>분포 이동 label-free 성능 추정임. 의료 응용임</td></tr>
<tr><td>270</td><td><a href='https://arxiv.org/abs/2612.17470'>FitKV: Fitting the KV Cache Budget to Each Inputfor Long Context Inference</a></td><td>34</td><td>0</td><td>LG</td><td>입력별 KV cache 예산 조절임. 점진적임</td></tr>
<tr><td>271</td><td><a href='https://arxiv.org/abs/2612.18312'>Adaptive-TIR: Mitigating Tool Overuse in Tool-Integrated Reasoning through Latent Knowledge Probing</a></td><td>34</td><td>0</td><td>NLP</td><td>도구 과다 사용 완화임</td></tr>
<tr><td>272</td><td><a href='https://arxiv.org/abs/2612.17669'>Putting Out-of-Distribution Detection into Clinical Practice: Safeguarding ADFICE_IT Fall Risk Predictions for Underrepresented Patients</a></td><td>34</td><td>0</td><td>LG</td><td>autoencoder OOD 탐지를 낙상 위험 모델에 적용한 임상 사례로 방법이 기성 기법임</td></tr>
<tr><td>273</td><td><a href='https://arxiv.org/abs/2612.18004'>Ontology-Driven Agents for Industrial Asset Operations</a></td><td>34</td><td>0</td><td>LG</td><td>자산·시간 binding을 보존하는 ontology 구조로 산업 진단 agent 정답률 93.6%를 냄. 도메인 특화 엔지니어링임</td></tr>
<tr><td>274</td><td><a href='https://arxiv.org/abs/2612.18142'>GenByCode: Can Coding Agents Do the Job of Image Generation Models?</a></td><td>34</td><td>0</td><td>CV</td><td>코딩 agent와 이미지 생성 모델을 비교하는 EaselBench와 harness 제안. 벤치마크와 harness 엔지니어링 위주임</td></tr>
<tr><td>275</td><td><a href='https://arxiv.org/abs/2612.18215'>RedRSI-RL: Recursive Self-Improvement of Post-Training Infrastructure via Memory-Driven Evolving Workflows and Runtime Co-Design</a></td><td>34</td><td>0</td><td>LG</td><td>post-training 인프라를 coding agent로 자기개선하는 시스템. 처리량 1.34~3.18배이나 엔지니어링 보고서임</td></tr>
<tr><td>276</td><td><a href='https://arxiv.org/abs/2612.18401'>How Much Delegation State Must Language Model Agents Carry Across CLI and MCP Calls?</a></td><td>34</td><td>0</td><td>LG</td><td>CLI와 MCP 호출 간 위임 상태 최소 개수를 유도함. 이론은 명확하나 권한 정책 특수 문제임</td></tr>
<tr><td>277</td><td><a href='https://arxiv.org/abs/2612.18405'>Translating Research to Slides: Audience-Grounded Presentation Generation via Verifiable Transduction Graphs</a></td><td>34</td><td>0</td><td>NLP</td><td>논문을 청중 맞춤 슬라이드로 바꾸는 transduction graph 제안. 평가 지표 의존이고 응용 특화임</td></tr>
<tr><td>278</td><td><a href='https://arxiv.org/abs/2612.18432'>LedgerSVG: Requirement-Ledger Evaluation for Broad-Coverage SVG Generation and Stateful Editing</a></td><td>34</td><td>0</td><td>Multimodal</td><td>요구사항 장부 방식의 SVG 생성·편집 벤치마크와 4B judge. 평가 자원 위주이고 RL 효과는 작음</td></tr>
<tr><td>279</td><td><a href='https://arxiv.org/abs/2612.18560'>Who Gets the Better Model? Opportunity-Aware LLM Routing Under a Shared Premium Budget</a></td><td>34</td><td>0</td><td>LG</td><td>공유 premium 예산 LLM 라우팅을 primal-dual로 풀음. 문제 설정은 새로우나 영향 범위가 좁음</td></tr>
<tr><td>280</td><td><a href='https://arxiv.org/abs/2612.18644'>A Two-Axis Evaluation Metric for Trustworthiness in Sparse Autoencoders for Mechanistic Interpretability</a></td><td>34</td><td>0</td><td>LG</td><td>SAE 설명의 신뢰성을 범위와 recovery-gap 두 축으로 점검함. 한 개념 사례 위주의 존재 증명 수준임</td></tr>
<tr><td>281</td><td><a href='https://arxiv.org/abs/2612.18704'>Tractable Probabilistic Datalog Using Low-Rank Tensor Factorizations</a></td><td>34</td><td>0</td><td>LG</td><td>저랭크 Boolean tensor로 probabilistic Datalog 추론을 tractable하게 함. 이론 중심의 기호 추론 연구임</td></tr>
<tr><td>282</td><td><a href='https://arxiv.org/abs/2612.18742'>Evaluating LLM Translation into First-Order Logic: Surface Similarity and Prover Accuracy</a></td><td>34</td><td>0</td><td>NLP</td><td>FOL 번역 평가에서 BLEU와 prover 정확도가 번역 품질을 못 잡음을 보임. 평가 분석이고 범위가 FOLIO에 한정됨</td></tr>
<tr><td>283</td><td><a href='https://arxiv.org/abs/2612.18756'>MechAudit: Mechanistic Auditing of Gender Bias in AI-assisted Asylum Adjudication using Sparse Autoencoders</a></td><td>34</td><td>0</td><td>NLP</td><td>SAE steering으로 망명 심사 BERT의 성별 신호를 반전하는 감사 틀임. 응용 감사 사례이고 일반성이 약함</td></tr>
<tr><td>284</td><td><a href='https://arxiv.org/abs/2612.18871'>ITDRBench: An Agent in a China Shop</a></td><td>34</td><td>0</td><td>LG</td><td>침해 대응 agent의 속도와 서비스 보호 긴장을 보는 벤치마크로 429회 중 2회만 통과함. 시뮬레이션 11건 규모이고 보안 도메인임</td></tr>
<tr><td>285</td><td><a href='https://arxiv.org/abs/2612.18958'>Targeted Neuron Editing Reduces Group Performance Gaps in Trained Risk Models</a></td><td>34</td><td>0</td><td>LG</td><td>Taylor 점수로 뉴런을 잘라 그룹 간 오류 격차를 31~47% 줄임. 재학습 없는 편집이나 MLP 표 데이터 한정임</td></tr>
<tr><td>286</td><td><a href='https://arxiv.org/abs/2612.17836'>FQD-R1: Fine-Grained Quality Decision via Ambiguity-Aware Memory and Saliency-Grounded Reasoning</a></td><td>33</td><td>0</td><td>Multimodal</td><td>LMM 기반 IQA 개선으로 로봇 무관함</td></tr>
<tr><td>287</td><td><a href='https://arxiv.org/abs/2612.17569'>Mix Once, Learn Together: Budgeted Latent Mixing for One-Shot Federated Learning</a></td><td>33</td><td>0</td><td>LG</td><td>one-shot federated learning 증분적 기법임</td></tr>
<tr><td>288</td><td><a href='https://arxiv.org/abs/2612.17576'>Lightweight Transformer Autoencoders Efficiently Compress 3D Molecular Structures</a></td><td>33</td><td>0</td><td>LG</td><td>3D 분자 구조 transformer autoencoder 압축임. 로봇 무관함</td></tr>
<tr><td>289</td><td><a href='https://arxiv.org/abs/2612.17647'>SIS-NODE: A Physics-Informed Graph Neural ODE for Spatiotemporal Traffic Propagation</a></td><td>33</td><td>0</td><td>LG</td><td>교통 전파용 physics-informed GNN ODE임. 로봇 무관함</td></tr>
<tr><td>290</td><td><a href='https://arxiv.org/abs/2612.17696'>P4Ms: Privacy Measurements for Multistage and Multimodal Models</a></td><td>33</td><td>0</td><td>Multimodal</td><td>멀티모달 모델 privacy 측정임. 로봇 무관함</td></tr>
<tr><td>291</td><td><a href='https://arxiv.org/abs/2612.18672'>Refusal Beyond Training Depth: Representation-Behavior Dissociation in Looped Language Models</a></td><td>33</td><td>0</td><td>NLP</td><td>looped LM 안전성 표현-행동 불일치 분석임</td></tr>
<tr><td>292</td><td><a href='https://arxiv.org/abs/2612.17398'>Auditing Semantic Fidelity in Autonomous Formalisation: Evidence from Anthropic&#x27;s Lean Mechanisation of Fermat&#x27;s Last Theorem</a></td><td>33</td><td>0</td><td>LG</td><td>Lean 형식화의 semantic fidelity를 사례 감사한 방법론 연구로 표본이 작고 positive control이 없음</td></tr>
<tr><td>293</td><td><a href='https://arxiv.org/abs/2612.17913'>Tensorized Anytime Coverage Planning for Dubins Vehicles</a></td><td>32</td><td>4</td><td>Planning</td><td>Dubins 차량 커버리지 계획 텐서화임. 로봇 학습과 거리 있음</td></tr>
<tr><td>294</td><td><a href='https://arxiv.org/abs/2612.18295'>SurgAnon: Out-of-Body Detection in Robotic Surgical Video via Gated Multi-Prompt Text Fusion with Temporal Modeling</a></td><td>32</td><td>2</td><td>CV</td><td>수술 영상 체외 프레임 검출임</td></tr>
<tr><td>295</td><td><a href='https://arxiv.org/abs/2612.18217'>ADMIT: Support-Gated Memory-Write Admission for Document QA Agents</a></td><td>32</td><td>2</td><td>NLP</td><td>문서 QA agent 메모리 쓰기 관문임. memory admission 아이디어 있음</td></tr>
<tr><td>296</td><td><a href='https://arxiv.org/abs/2612.18067'>ViRAN: Coordinating Task-Aware Video Delivery and RAN Capacity Control</a></td><td>32</td><td>2</td><td>LG</td><td>task 인식 영상 선택과 RAN 용량 제어를 연결해 영상 크기 68% 감소시킴. 통신 시스템 기여이고 로봇은 응용 예시일 뿐임</td></tr>
<tr><td>297</td><td><a href='https://arxiv.org/abs/2612.18659'>Missing Modality Is Not Vital: Bidirectional Shared-Coordinate Imputation for Robust RGB-IR Detection</a></td><td>32</td><td>1</td><td>CV</td><td>결측 모달리티 RGB-IR 검출 강건화임</td></tr>
<tr><td>298</td><td><a href='https://arxiv.org/abs/2612.18387'>Human-like Color Discrimination in Vision-Language Models: Hue-Chroma Asymmetries, Color-Space Dependence, and Scaling</a></td><td>32</td><td>0</td><td>Multimodal</td><td>VLM 색 구별 분석임</td></tr>
<tr><td>299</td><td><a href='https://arxiv.org/abs/2612.18495'>Don&#x27;t Disconnect, Just Redirect: Rotation-Based Residual Steering for Multi-Instance Image Editing</a></td><td>32</td><td>0</td><td>Generative</td><td>다중 인스턴스 이미지 편집 steering임</td></tr>
<tr><td>300</td><td><a href='https://arxiv.org/abs/2612.17505'>Predicting Neural Network Accuracy from Early Training: Activation-Based Taylor Importance and Input Redundancy</a></td><td>32</td><td>0</td><td>LG</td><td>초기 학습 신호로 신경망 정확도 예측함. 로봇 무관하고 활용 범위 제한적임</td></tr>
<tr><td>301</td><td><a href='https://arxiv.org/abs/2612.17675'>From Performance to Decision: Evaluation, Not Architecture, Drives Virtual-Screening Conclusions</a></td><td>32</td><td>0</td><td>LG</td><td>가상 스크리닝 평가 방법 지적임. 로봇 무관함</td></tr>
<tr><td>302</td><td><a href='https://arxiv.org/abs/2612.17707'>DIET-PATE: PATE without Public In-Distribution Data for Centralized and Distributed Private Learning</a></td><td>32</td><td>0</td><td>LG</td><td>public data 없는 PATE임. 로봇 무관함</td></tr>
<tr><td>303</td><td><a href='https://arxiv.org/abs/2612.18233'>CrashDefNet: Autoregressive Crash Prediction on Finite Element Meshes with Contact and Material State in the Loop</a></td><td>32</td><td>0</td><td>LG</td><td>충돌 FE mesh surrogate임. 도메인 특화임</td></tr>
<tr><td>304</td><td><a href='https://arxiv.org/abs/2612.18746'>Beyond Multiple Proxies: Bivariate Latent Causal Discovery from Mixed Data</a></td><td>32</td><td>0</td><td>LG</td><td>잠재 변수 인과 방향 발견임. 이론 위주임</td></tr>
<tr><td>305</td><td><a href='https://arxiv.org/abs/2612.18954'>The Scar of RL: Membership Inference Attack for Reasoning Models</a></td><td>32</td><td>0</td><td>NLP</td><td>추론 모델 RL membership inference임</td></tr>
<tr><td>306</td><td><a href='https://arxiv.org/abs/2612.17475'>Language Reshapes Experiential Learning in Humans and Machines</a></td><td>32</td><td>0</td><td>NLP</td><td>언어가 경험 학습에 미치는 영향 연구임</td></tr>
<tr><td>307</td><td><a href='https://arxiv.org/abs/2612.18073'>PivotDraft: Redrafting Beyond the First Tree in Speculative Decoding</a></td><td>32</td><td>0</td><td>LG</td><td>speculative decoding 재드래프트임</td></tr>
<tr><td>308</td><td><a href='https://arxiv.org/abs/2612.18838'>CoreEnt: Semantic Coreset Construction for Entity Summarization in Knowledge Graphs</a></td><td>32</td><td>0</td><td>NLP</td><td>coreset 구성과 Bhattacharyya 융합으로 KG entity 요약을 함. 좁은 task의 incremental 개선임</td></tr>
<tr><td>309</td><td><a href='https://arxiv.org/abs/2612.17917'>QuantEL: Quantization-Informed Activation Editing Localization for Hallucination Mitigation in Quantized LLMs</a></td><td>32</td><td>0</td><td>NLP</td><td>양자화 열화를 반영해 activation editing 대상 head를 고름. TruthfulQA 개선 26.1%이나 작은 module 추가 수준임</td></tr>
<tr><td>310</td><td><a href='https://arxiv.org/abs/2612.17996'>Policy Placement and Evidence Access in Multi-Agent EHR Workflows</a></td><td>32</td><td>0</td><td>LG</td><td>EHR multi-agent에서 정책과 증거 접근 위치가 중요함을 단일 벤치마크로 보임. 결과는 명확하나 소규모 사례 연구임</td></tr>
<tr><td>311</td><td><a href='https://arxiv.org/abs/2612.18168'>DRPAD: A Dynamic-Aware and Robust Paradigm for Time Series Anomaly Detection</a></td><td>32</td><td>0</td><td>LG</td><td>시계열 이상 탐지기에 붙이는 세 가지 보정 모듈로 평균 11.6% 개선함. 작은 module 추가 수준임</td></tr>
<tr><td>312</td><td><a href='https://arxiv.org/abs/2612.18582'>MDO: A File Format for Teaching LLMs to Define a Design Space</a></td><td>32</td><td>0</td><td>NLP</td><td>Markdown에 설계 공간과 제약을 넣는 MDO 포맷과 SAT 솔버임. 도구 제안이고 실험 규모가 작음</td></tr>
<tr><td>313</td><td><a href='https://arxiv.org/abs/2612.18852'>Beyond Single-Turn Safety: Evaluating Privacy and Documentation Boundaries in Multi-Turn Clinical AI Interactions</a></td><td>32</td><td>0</td><td>NLP</td><td>다회차 임상 업무 프라이버시 벤치마크와 judge 불일치 분석. 합성 데이터이고 모델 2개만 평가함</td></tr>
<tr><td>314</td><td><a href='https://arxiv.org/abs/2612.18760'>Highly Stretchable Additively Manufactured Capacitive Proximity and Tactile Sensors for Soft Robotic Systems</a></td><td>30</td><td>4</td><td>Tactile</td><td>신축 정전용량 근접·촉각 센서임. 하드웨어 위주임</td></tr>
<tr><td>315</td><td><a href='https://arxiv.org/abs/2612.18392'>Monocular Vision-Based Flood Depth Assessment for Autonomous Aerial Search and Rescue: A Unified Segmentation and Depth Estimation Framework</a></td><td>30</td><td>3</td><td>3D Vision</td><td>드론 홍수 깊이 단안 추정 응용임</td></tr>
<tr><td>316</td><td><a href='https://arxiv.org/abs/2612.18553'>AntiUAV3D: A Large-Scale Benchmark for Monocular 3D UAV Detection in the Wild</a></td><td>30</td><td>1</td><td>3D Vision</td><td>단안 3D UAV 검출 벤치마크임</td></tr>
<tr><td>317</td><td><a href='https://arxiv.org/abs/2612.17474'>Selective Tool-Context Calibration for MCP Agents</a></td><td>30</td><td>1</td><td>NLP</td><td>MCP agent 도구 맥락 보정임. 점진적임</td></tr>
<tr><td>318</td><td><a href='https://arxiv.org/abs/2612.17594'>KnitDraft: A Benchmark of Expert Revisions for Learning Industrial Knitting-Machine Programming</a></td><td>30</td><td>1</td><td>LG</td><td>편물기 프로그램 전문가 수정 158건 벤치마크 공개. 데이터 규모가 작고 baseline이 단순함</td></tr>
<tr><td>319</td><td><a href='https://arxiv.org/abs/2612.17732'>ReWARD: Cross-Domain Reward Estimation with Aligned Representation Directions for Level Generation via Reinforcement Learning</a></td><td>30</td><td>1</td><td>RL</td><td>언어 조건 PCGRL의 도메인 간 reward 추정 정렬로 제어성 12.1% 상승. 게임 레벨 생성 한정 incremental 개선임</td></tr>
<tr><td>320</td><td><a href='https://arxiv.org/abs/2612.18784'>A Transformer-Based Architecture for Reinforcement Learning in Tales of Tribute</a></td><td>30</td><td>1</td><td>RL</td><td>transformer 기반 RL agent를 카드게임에 적용함. 표준 구성이고 게임 특화임</td></tr>
<tr><td>321</td><td><a href='https://arxiv.org/abs/2612.17838'>Robust Multi-Exposure HDR Reconstruction via Hierarchical Bracket Synthesis and Feature Adaptation</a></td><td>30</td><td>0</td><td>CV</td><td>multi-exposure HDR 복원 개선임</td></tr>
<tr><td>322</td><td><a href='https://arxiv.org/abs/2612.17921'>Dependency-Aware Propagation of Radiologist Corrections in Chest X-Ray Report Generation</a></td><td>30</td><td>0</td><td>Multimodal</td><td>흉부 X선 보고서 교정 전파로 도메인 특화임</td></tr>
<tr><td>323</td><td><a href='https://arxiv.org/abs/2612.17931'>HiBranch: Hierarchical Implicit Representations for Anatomical Tree Modeling</a></td><td>30</td><td>0</td><td>3D Vision</td><td>해부학적 트리 암시 표현 의료 응용임</td></tr>
<tr><td>324</td><td><a href='https://arxiv.org/abs/2612.18026'>ReVARE: Scale-Routed Concept Erasure via Residual Alignment in Visual Autoregressive Models</a></td><td>30</td><td>0</td><td>Generative</td><td>VAR 개념 삭제 안전성 연구임</td></tr>
<tr><td>325</td><td><a href='https://arxiv.org/abs/2612.18270'>Continual Facial Deepfake Detection Using Relative Representations</a></td><td>30</td><td>0</td><td>CV</td><td>딥페이크 continual 검출임</td></tr>
<tr><td>326</td><td><a href='https://arxiv.org/abs/2612.18297'>ViPDA: Harness Pre-trained Visual Priors with Dual-Path Adaptation for Improved VLM Industrial Anomaly Detection</a></td><td>30</td><td>0</td><td>CV</td><td>산업 이상 탐지 VLM 적응임</td></tr>
<tr><td>327</td><td><a href='https://arxiv.org/abs/2612.18322'>ProtoQPM: General, Backbone-Aligned Prototypes for Globally Interpretable Image Classification</a></td><td>30</td><td>0</td><td>CV</td><td>prototype 해석 가능 분류임</td></tr>
<tr><td>328</td><td><a href='https://arxiv.org/abs/2612.18421'>ArchaeoRestore: 3D Archaeological Restoration via Text-Guided Video Generation</a></td><td>30</td><td>0</td><td>3D Vision</td><td>고고 유물 복원 비디오 생성임</td></tr>
<tr><td>329</td><td><a href='https://arxiv.org/abs/2612.18500'>EO-DINO: Self-Distillation with No Labels for Earth Observation</a></td><td>30</td><td>0</td><td>CV</td><td>지구관측 DINO 파운데이션임</td></tr>
<tr><td>330</td><td><a href='https://arxiv.org/abs/2612.18609'>Decoding JEPAs in Ultrasound Imaging</a></td><td>30</td><td>0</td><td>Representation</td><td>초음파 JEPA 디코딩임</td></tr>
<tr><td>331</td><td><a href='https://arxiv.org/abs/2612.18661'>From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars</a></td><td>30</td><td>0</td><td>Generative</td><td>talking-head 실시간 distillation임</td></tr>
<tr><td>332</td><td><a href='https://arxiv.org/abs/2612.18687'>FluxLoRA: Flux-Limited Dynamical Low-Rank Adaptation under Noisy Pseudo-Labels</a></td><td>30</td><td>0</td><td>LG</td><td>노이즈 pseudo-label LoRA임</td></tr>
<tr><td>333</td><td><a href='https://arxiv.org/abs/2612.17504'>GLSense: Continual WiFi Sensing under Activity and Domain Changes</a></td><td>30</td><td>0</td><td>LG</td><td>WiFi sensing continual learning임. 로봇과 무관함</td></tr>
<tr><td>334</td><td><a href='https://arxiv.org/abs/2612.17515'>Geometry-Agnostic Atom Segmentation with Blob-Net</a></td><td>30</td><td>0</td><td>CV</td><td>원자 이미지 segmentation 도메인 응용임. 로봇 무관함</td></tr>
<tr><td>335</td><td><a href='https://arxiv.org/abs/2612.17584'>LENS: A Log-Evidence-Grounded Neuro-Symbolic Agent for Large-Scale Analytics over 5G Log Traces</a></td><td>30</td><td>0</td><td>NLP</td><td>5G 로그 분석용 neuro-symbolic agent임. 도메인 특화임</td></tr>
<tr><td>336</td><td><a href='https://arxiv.org/abs/2612.17610'>CoMask: Collaborative Masking in Cluster-based Decentralized Learning</a></td><td>30</td><td>0</td><td>LG</td><td>decentralized FL masking 기법임. 증분적임</td></tr>
<tr><td>337</td><td><a href='https://arxiv.org/abs/2612.17627'>Is Multi-View Always Better? PRISM-ECG:Evaluating Representations for ECG Classification</a></td><td>30</td><td>0</td><td>LG</td><td>ECG 다중 view 표현 평가임. 로봇 무관함</td></tr>
<tr><td>338</td><td><a href='https://arxiv.org/abs/2612.17774'>Distilling Tabular Outlier Foundation Models into Efficient Logic Circuits</a></td><td>30</td><td>0</td><td>LG</td><td>tabular outlier 모델을 logic circuit으로 distill함. 로봇 무관함</td></tr>
<tr><td>339</td><td><a href='https://arxiv.org/abs/2612.17816'>Answer likelihood and person-specific recall after a training context change</a></td><td>30</td><td>0</td><td>NLP</td><td>LM 사실 기억 학습 맥락 변화 실험임. 로봇 무관함</td></tr>
<tr><td>340</td><td><a href='https://arxiv.org/abs/2612.17854'>Group-wise Geometric Guidance for RFdiffusion</a></td><td>30</td><td>0</td><td>LG</td><td>RFdiffusion inference-time guidance임. 단백질 설계 도메인임</td></tr>
<tr><td>341</td><td><a href='https://arxiv.org/abs/2612.17990'>Optimal Private Learning and Prediction from Representations</a></td><td>30</td><td>0</td><td>LG</td><td>private prediction 표현 이론임. 로봇 무관함</td></tr>
<tr><td>342</td><td><a href='https://arxiv.org/abs/2612.18285'>Right Genes, Wrong Experiment: How Much Do LLM Gene Rankings Depend on the Assay?</a></td><td>30</td><td>0</td><td>LG</td><td>LLM 유전자 순위 assay 의존성 분석임</td></tr>
<tr><td>343</td><td><a href='https://arxiv.org/abs/2612.18595'>Poisoned Keys or Erased Weights? Gradient-Free Auditing of LLM Unlearning</a></td><td>30</td><td>0</td><td>NLP</td><td>LLM unlearning 감사임</td></tr>
<tr><td>344</td><td><a href='https://arxiv.org/abs/2612.18619'>A Modular Framework for Disruption-Aware Infrastructure Maintenance Planning: Endogenous Project Formation, Counterfactual Service Loss, and Evidence from Copenhagen</a></td><td>30</td><td>0</td><td>LG</td><td>인프라 유지보수 계획임. counterfactual 사용하나 도메인 특화임</td></tr>
<tr><td>345</td><td><a href='https://arxiv.org/abs/2612.18781'>Causal Effect Identifiability in Linear Structural Causal Models with Cycles</a></td><td>30</td><td>0</td><td>LG</td><td>순환 선형 SCM 인과효과 식별 이론임</td></tr>
<tr><td>346</td><td><a href='https://arxiv.org/abs/2612.18909'>Traveling Light: A Bayesian Optimization Layer for Parallel Experimental Design</a></td><td>30</td><td>0</td><td>LG</td><td>병렬 실험 설계 BO 층임</td></tr>
<tr><td>347</td><td><a href='https://arxiv.org/abs/2612.19029'>Paradifferential Neural Operators: Better Call Bony for Non-Linear PDEs</a></td><td>30</td><td>0</td><td>LG</td><td>paradifferential neural operator임</td></tr>
<tr><td>348</td><td><a href='https://arxiv.org/abs/2612.17469'>Text-Enhanced Mask Probability Optimization for Long-Horizon Span-to-Span Attribution</a></td><td>30</td><td>0</td><td>NLP</td><td>장거리 span 귀속용 mask 확률 최적화임</td></tr>
<tr><td>349</td><td><a href='https://arxiv.org/abs/2612.17471'>Reasoning and learning about injected concepts in language models</a></td><td>30</td><td>0</td><td>NLP</td><td>주입된 개념에 대한 추론 분석임</td></tr>
<tr><td>350</td><td><a href='https://arxiv.org/abs/2612.17970'>Removing Position Bias in Decision Models</a></td><td>30</td><td>0</td><td>NLP</td><td>decision model 위치 편향 제거임</td></tr>
<tr><td>351</td><td><a href='https://arxiv.org/abs/2612.18311'>Routers Route Routers: Your MoE&#x27;s Internal Router Is Secretly an External LLM Router</a></td><td>30</td><td>0</td><td>LG</td><td>MoE router를 LLM 라우터로 활용함</td></tr>
<tr><td>352</td><td><a href='https://arxiv.org/abs/2612.18366'>DADR: Dependence-Aware Drafting and Revision for Sampling Text from Masked Diffusion Language Models</a></td><td>30</td><td>0</td><td>NLP</td><td>masked diffusion LM 샘플링 개선임</td></tr>
<tr><td>353</td><td><a href='https://arxiv.org/abs/2612.17521'>Reading the Bench: Forecasting Appellate Outcomes from Judges&#x27; Words and Voices with Large Language Models</a></td><td>30</td><td>0</td><td>NLP</td><td>항소심 구두변론의 적대성이 판결을 예측함을 보인 사회과학형 분석으로 방법 novelty 낮음</td></tr>
<tr><td>354</td><td><a href='https://arxiv.org/abs/2612.17989'>SplitFT: Device-Server Pipeline Parallelism for Heterogeneity-Aware Split Federated Fine-Tuning</a></td><td>30</td><td>0</td><td>LG</td><td>split federated fine-tuning에 pipeline 병렬화를 도입해 1.65~2.98배 가속함. 시스템 최적화이고 incremental함</td></tr>
<tr><td>355</td><td><a href='https://arxiv.org/abs/2612.18167'>MolParser-2-Evolving: A Self-Evolving OCSR System without Human Annotation</a></td><td>30</td><td>0</td><td>CV</td><td>화학 구조 OCR을 자기 진화시키는 시스템으로 도메인 특화이고 정량 근거가 약함</td></tr>
<tr><td>356</td><td><a href='https://arxiv.org/abs/2612.18450'>ReachabilityBench: Diagnosing LLMs on Controlled Method-Reachability Tasks</a></td><td>30</td><td>0</td><td>LG</td><td>Java 메서드 도달성 벤치마크로 LLM이 trace 생성에 약함을 보임. 소프트웨어 공학 진단 벤치마크임</td></tr>
<tr><td>357</td><td><a href='https://arxiv.org/abs/2612.18861'>Dual-View Temporal-Spectral-Spatial Coupling with Logit-Level Fusion for MI-EEG Decoding</a></td><td>30</td><td>0</td><td>LG</td><td>MI-EEG 디코딩의 이중 뷰 logit 융합으로 소폭 SOTA. 모듈 조합 성격의 incremental 개선임</td></tr>
<tr><td>358</td><td><a href='https://arxiv.org/abs/2612.18949'>When Should a NOVA Classifier Abstain? Benchmarking Model Uncertainty Against Expert Disagreement</a></td><td>30</td><td>0</td><td>LG</td><td>NOVA 분류기 불확실성이 전문가 불일치와 상관(rho 0.85)함을 보임. 식품 도메인의 abstention 사례 연구임</td></tr>
<tr><td>359</td><td><a href='https://arxiv.org/abs/2612.18894'>Autonomous Blood Suction in Robot-Assisted Minimally Invasive Surgery via a Continuum Robot</a></td><td>28</td><td>3</td><td>Medical Robotics</td><td>수술용 혈액 흡입 연속체 로봇임. 응용 특화임</td></tr>
<tr><td>360</td><td><a href='https://arxiv.org/abs/2612.18926'>Simulation and Planning of Soft Growing Robots with Movable Objects</a></td><td>28</td><td>3</td><td>Soft Robotics</td><td>vine robot 시뮬레이션·계획임. 특수 분야임</td></tr>
<tr><td>361</td><td><a href='https://arxiv.org/abs/2612.18503'>FIND: Boosting Gloss-Free Sign Language Translation with Fine-Grained Action Descriptions</a></td><td>28</td><td>1</td><td>Video</td><td>수어 번역 동작 기술 보강임</td></tr>
<tr><td>362</td><td><a href='https://arxiv.org/abs/2612.18534'>Agentic Artificial Intelligence for Distributed Large Multimodal Models</a></td><td>28</td><td>1</td><td>LG</td><td>edge LMM 배포를 위한 agentic RL 제어 개관 리뷰로 새 실험이 없음</td></tr>
<tr><td>363</td><td><a href='https://arxiv.org/abs/2612.17634'>RGB vs. Landmark Based Deep Learning for Word Level ASL Recognition</a></td><td>28</td><td>0</td><td>CV</td><td>ASL 인식 RGB 대 landmark 비교로 novelty 낮음</td></tr>
<tr><td>364</td><td><a href='https://arxiv.org/abs/2612.17964'>Blind One-to-Any Image Restoration via a Degradation-Aligned Feature Frame</a></td><td>28</td><td>0</td><td>CV</td><td>all-in-one 이미지 복원 개선임</td></tr>
<tr><td>365</td><td><a href='https://arxiv.org/abs/2612.18055'>CamoPoint: Learning Mask-Aware Corrective Point Prompting for Camouflaged Object Detection</a></td><td>28</td><td>0</td><td>CV</td><td>위장 객체 검출 point prompt 개선임</td></tr>
<tr><td>366</td><td><a href='https://arxiv.org/abs/2612.18177'>Towards Few-Shot Sign Language Recognition</a></td><td>28</td><td>0</td><td>Video</td><td>few-shot 수어 인식임</td></tr>
<tr><td>367</td><td><a href='https://arxiv.org/abs/2612.18922'>TRACER: Dual Evidence Modeling for Generalizable Image Forgery Detection</a></td><td>28</td><td>0</td><td>CV</td><td>이미지 위조 검출임</td></tr>
<tr><td>368</td><td><a href='https://arxiv.org/abs/2612.19012'>FaceDiP: Identity-Level Differential Privacy for Massive Scale Open-Set Face Recognition</a></td><td>28</td><td>0</td><td>CV</td><td>얼굴인식 differential privacy 기법임. 로봇과 무관함</td></tr>
<tr><td>369</td><td><a href='https://arxiv.org/abs/2612.17671'>Benchmarking Neural Architectures and Conditioning Strategies for Virtual Analog Modeling of Guitar Overdrive Pedals</a></td><td>28</td><td>0</td><td>LG</td><td>기타 오디오 페달 모델링 벤치마크임. 로봇 무관함</td></tr>
<tr><td>370</td><td><a href='https://arxiv.org/abs/2612.17802'>Learning Gaussian mixtures with deep networks: a near optimal classification accuracy</a></td><td>28</td><td>0</td><td>LG</td><td>AI 생성 수학 논증 해설임. 연구 기여 약함</td></tr>
<tr><td>371</td><td><a href='https://arxiv.org/abs/2612.17860'>CHARMED: Coordinating Harnesses and Agentic Retrieval for Medication Recommendation</a></td><td>28</td><td>0</td><td>NLP</td><td>약물 추천 agent 파이프라인임. 도메인 특화임</td></tr>
<tr><td>372</td><td><a href='https://arxiv.org/abs/2612.18347'>Spatial Operators Converge, Temporal Operators Diverge: A Factorial Study of Representational Identity in Traffic Forecasting</a></td><td>28</td><td>0</td><td>LG</td><td>교통 예측 STGNN 요인 연구임</td></tr>
<tr><td>373</td><td><a href='https://arxiv.org/abs/2612.18591'>Bias in Quantized MLLMs: Abstention Shifts and Output Instability</a></td><td>28</td><td>0</td><td>Multimodal</td><td>양자화 MLLM bias 평가임</td></tr>
<tr><td>374</td><td><a href='https://arxiv.org/abs/2612.18771'>Resolvent-Preconditioned Conformal Prediction for DeepONet Surrogates of Stochastic Partial Differential Equations under Distribution Shift</a></td><td>28</td><td>0</td><td>LG</td><td>DeepONet conformal prediction임</td></tr>
<tr><td>375</td><td><a href='https://arxiv.org/abs/2612.18824'>Sharp Nucleus Probability Bounds: Algorithms, Hardness, and Certified LLM Sampling</a></td><td>28</td><td>0</td><td>NLP</td><td>nucleus sampling 확률 bound임</td></tr>
<tr><td>376</td><td><a href='https://arxiv.org/abs/2612.18836'>Causal Fairness under Distribution Shifts: Invariance Classes</a></td><td>28</td><td>0</td><td>LG</td><td>인과 공정성 분포 이동 이론임</td></tr>
<tr><td>377</td><td><a href='https://arxiv.org/abs/2612.18872'>Balancing Stability and Expressivity in Reservoir Computing</a></td><td>28</td><td>0</td><td>LG</td><td>reservoir computing 안정성-표현력 분석임</td></tr>
<tr><td>378</td><td><a href='https://arxiv.org/abs/2612.17625'>Learning How to Ask: Closing the User Information Gap through Multi-Turn Interactions</a></td><td>28</td><td>0</td><td>NLP</td><td>다중 턴 사용자 정보 질문 학습임</td></tr>
<tr><td>379</td><td><a href='https://arxiv.org/abs/2612.17405'>LLMs as Automated Trading Strategy Generators</a></td><td>28</td><td>0</td><td>LG</td><td>LLM으로 거래 전략 코드를 생성하고 백테스트함. 단순화된 가정 하 평가이고 일반화 근거 약함</td></tr>
<tr><td>380</td><td><a href='https://arxiv.org/abs/2612.17946'>Temporal Dynamics of Semantic Lenia: From Autoregressive Senescence in Large Language Models to Certified Positive-Entropy Invariant Subsystems</a></td><td>28</td><td>0</td><td>NLP</td><td>Lenia에서 착안한 logit 피드백으로 LLM 반복 생성을 늦춤. 이론 서술은 과하고 실용 이득 근거가 약함</td></tr>
<tr><td>381</td><td><a href='https://arxiv.org/abs/2612.18013'>MERGE: Learning Multidimensional Generative Rewards for Emotional Support Conversations</a></td><td>28</td><td>0</td><td>NLP</td><td>감정 지원 대화용 다차원 생성형 reward model로 시뮬레이션 평가에서만 개선을 보임</td></tr>
<tr><td>382</td><td><a href='https://arxiv.org/abs/2612.18066'>Gleaner: A Searchable Catalogue of What a Large AI-Written Proof Leaves Behind</a></td><td>28</td><td>0</td><td>LG</td><td>AI가 쓴 거대 Lean 증명을 검색 가능한 카탈로그로 만드는 도구임. 유용하나 연구 기여는 데이터 정리 성격임</td></tr>
<tr><td>383</td><td><a href='https://arxiv.org/abs/2612.18163'>RedRSI-Serve: A Trustworthy, High-Efficiency, and Self-Evolving Multi-Agent RSI System for Production LLM Serving</a></td><td>28</td><td>0</td><td>LG</td><td>LLM serving 최적화를 위한 multi-agent 자기개선 시스템 엔지니어링 보고서임</td></tr>
<tr><td>384</td><td><a href='https://arxiv.org/abs/2612.18198'>SycoFarm: A Benchmark for LLM Sycophancy on Agricultural Knowledge</a></td><td>28</td><td>0</td><td>NLP</td><td>농업 도메인 LLM 아첨 벤치마크 공개와 DPO 완화. 평가 자원 위주이고 방법은 표준적임</td></tr>
<tr><td>385</td><td><a href='https://arxiv.org/abs/2612.18309'>Identifiability Limits and Native Signal Preservation inPhysics-Based Pre-Contrast MRI Synthesis</a></td><td>28</td><td>0</td><td>CV</td><td>pre-contrast MRI 합성의 비식별성을 합성 phantom으로만 분석함. 임상 검증 없고 영향 범위가 좁음</td></tr>
<tr><td>386</td><td><a href='https://arxiv.org/abs/2612.18357'>MeTeoR++: Parallel Materialisation of DatalogMTL Programs</a></td><td>28</td><td>0</td><td>LG</td><td>DatalogMTL 추론 병렬화와 열차 시간표 벤치마크. 기호 추론 속도 개선으로 로봇과 무관함</td></tr>
<tr><td>387</td><td><a href='https://arxiv.org/abs/2612.17759'>Diagnosing and Mitigating Uneven Response-Space Recovery in Yeast Gene-Deletion Phenotype Prediction</a></td><td>27</td><td>0</td><td>LG</td><td>효모 유전자 결실 예측 진단임. 로봇 무관함</td></tr>
<tr><td>388</td><td><a href='https://arxiv.org/abs/2612.17958'>FragBART: fragment-masked denoising for molecular generation with SAFE</a></td><td>27</td><td>0</td><td>LG</td><td>분자 생성 FragBART임. 로봇 무관함</td></tr>
<tr><td>389</td><td><a href='https://arxiv.org/abs/2612.18315'>TAILOR: Tailoring Tree Ensembles with LLM-Elicited Tail Priors</a></td><td>27</td><td>0</td><td>LG</td><td>tree ensemble 외삽을 LLM prior로 보정함</td></tr>
<tr><td>390</td><td><a href='https://arxiv.org/abs/2612.18374'>Robustness and adaptation in rotation-based subspace tracking</a></td><td>27</td><td>0</td><td>LG</td><td>streaming PCA subspace tracking 분석임</td></tr>
<tr><td>391</td><td><a href='https://arxiv.org/abs/2612.18695'>Efficient Online Decision Trees with Rademacher Bounds</a></td><td>27</td><td>0</td><td>LG</td><td>online decision tree Rademacher bound임</td></tr>
<tr><td>392</td><td><a href='https://arxiv.org/abs/2612.18853'>Fully Physics-Informed Neural Operator Learning for Inverse Helmholtz Scattering with Geometry Encoding</a></td><td>27</td><td>0</td><td>LG</td><td>physics-informed neural operator 역산란임</td></tr>
<tr><td>393</td><td><a href='https://arxiv.org/abs/2612.17564'>Quantum vs. Pseudo-Random Number Generation in Randomized Machine Learning Algorithms: A Controlled Empirical Study</a></td><td>26</td><td>0</td><td>LG</td><td>QRNG와 PRNG 비교 실증 연구임. 기여 약함</td></tr>
<tr><td>394</td><td><a href='https://arxiv.org/abs/2612.18038'>Context-Guided Churn Prediction: Explainable Farmer Engagement in Agricultural Chatbots</a></td><td>26</td><td>0</td><td>LG</td><td>농업 챗봇 이탈 예측에 행동 분석과 LLM 신호를 융합함. 응용 사례 위주이고 방법 novelty 낮음</td></tr>
<tr><td>395</td><td><a href='https://arxiv.org/abs/2612.18377'>Experimental Validation of a Hybrid Geometric Computed Torque Controller for a Quadrotor with an Attached 2-DOF Robot Manipulator</a></td><td>25</td><td>4</td><td>Control</td><td>쿼드로터 매니퓰레이터 제어 실험 검증임. 고전 제어 위주임</td></tr>
<tr><td>396</td><td><a href='https://arxiv.org/abs/2612.18126'>Design, Shape Sensing and Control of an AGF-Integrated Hybrid Robotic Cannula for Neurosurgery</a></td><td>25</td><td>2</td><td>Medical Robotics</td><td>신경외과용 cannula 설계·제어임. 우리 주제와 거리 멂</td></tr>
<tr><td>397</td><td><a href='https://arxiv.org/abs/2612.17566'>Exposure timing ambiguity in GNSS-assisted self-calibrating UAV photogrammetry: invariances, identifiability, and timing without exposure feedback</a></td><td>25</td><td>1</td><td>3D Vision</td><td>UAV 사진측량 시간태그 오차 보고서로 새 방법론 약함</td></tr>
<tr><td>398</td><td><a href='https://arxiv.org/abs/2612.18809'>Exact-Geometry Retrieval of Mechanical Parts from B-rep CAD Files</a></td><td>25</td><td>1</td><td>3D Vision</td><td>B-rep CAD 부품 검색임</td></tr>
<tr><td>399</td><td><a href='https://arxiv.org/abs/2612.18889'>MALiBU3D: A Multitask Aerial LiDAR Benchmark for Large-Scale 3D Scene Understanding</a></td><td>25</td><td>1</td><td>3D Vision</td><td>항공 LiDAR 벤치마크임</td></tr>
<tr><td>400</td><td><a href='https://arxiv.org/abs/2612.18082'>CAMEL Framework: A Comprehensive Framework for Scaling Agent Systems and Applications</a></td><td>25</td><td>1</td><td>NLP</td><td>CAMEL agent 프레임워크임</td></tr>
<tr><td>401</td><td><a href='https://arxiv.org/abs/2612.17833'>Dual-Stream Text-Guided Generation for Paired Radiographs and Segmentation Masks in Low-Data Settings</a></td><td>25</td><td>0</td><td>CV</td><td>저데이터 의료영상 텍스트 유도 생성으로 무관함</td></tr>
<tr><td>402</td><td><a href='https://arxiv.org/abs/2612.17893'>FAU CAAI at FathomNetCLEF 2026: Multi-Architecture Ensembling with Distribution-Aware Test-Time Augmentation</a></td><td>25</td><td>0</td><td>CV</td><td>챌린지 참가 보고서 앙상블 위주임</td></tr>
<tr><td>403</td><td><a href='https://arxiv.org/abs/2612.17895'>Demographic-Preserving Face Obfuscation via Constrained Latent Editing</a></td><td>25</td><td>0</td><td>CV</td><td>얼굴 비식별화 응용임</td></tr>
<tr><td>404</td><td><a href='https://arxiv.org/abs/2612.17928'>Training-Free Exact-Budget Haar-Guided Allocation with Graph Conditioning for Two-Stage Image Compressive Sensing</a></td><td>25</td><td>0</td><td>CV</td><td>압축센싱 할당 기법으로 무관함</td></tr>
<tr><td>405</td><td><a href='https://arxiv.org/abs/2612.17971'>DILUT: Difference-Indexed Look-Up Tables for Efficient Image Restoration</a></td><td>25</td><td>0</td><td>CV</td><td>LUT 기반 복원 효율화임</td></tr>
<tr><td>406</td><td><a href='https://arxiv.org/abs/2612.17998'>Exposing Lattice-Consistent Generative Traces via Sine-Based Nonlinear Embedding</a></td><td>25</td><td>0</td><td>CV</td><td>생성 이미지 포렌식임</td></tr>
<tr><td>407</td><td><a href='https://arxiv.org/abs/2612.18041'>ScoreLens: Unified Image Scoring via Domain Conditioning</a></td><td>25</td><td>0</td><td>CV</td><td>이미지 미적 점수 예측 통합임</td></tr>
<tr><td>408</td><td><a href='https://arxiv.org/abs/2612.18129'>Information-Shared Transformer for Efficient Image Super-Resolution</a></td><td>25</td><td>0</td><td>CV</td><td>초해상도 transformer 효율화임</td></tr>
<tr><td>409</td><td><a href='https://arxiv.org/abs/2612.18234'>PTLUT-Fuse: Persistent State-Conditioned Lookup Dynamics for Efficient Infrared-Visible Video Fusion</a></td><td>25</td><td>0</td><td>CV</td><td>적외선-가시광 영상 융합임</td></tr>
<tr><td>410</td><td><a href='https://arxiv.org/abs/2612.18363'>Correspondence-Preserving Bézier Splines for Editable Video Rotoscoping</a></td><td>25</td><td>0</td><td>CV</td><td>영상 rotoscoping Bezier spline임</td></tr>
<tr><td>411</td><td><a href='https://arxiv.org/abs/2612.18541'>Learning What to Transfer: Permission-Routed Mechanism Experts for Multimodal Short-Video Misinformation Detection</a></td><td>25</td><td>0</td><td>Multimodal</td><td>단편 영상 허위정보 탐지임</td></tr>
<tr><td>412</td><td><a href='https://arxiv.org/abs/2612.18818'>Finding CAD Parts from Pictures: A Training-Free Benchmark of Open Image Encoders</a></td><td>25</td><td>0</td><td>CV</td><td>CAD 부품 검색 이미지 인코더 벤치마크임</td></tr>
<tr><td>413</td><td><a href='https://arxiv.org/abs/2612.18891'>MOD-ISP: A Modular, Open, and Differentiable Image Signal Processor</a></td><td>25</td><td>0</td><td>CV</td><td>미분 가능 ISP 도구임</td></tr>
<tr><td>414</td><td><a href='https://arxiv.org/abs/2612.17513'>Physics-Based Machine Learning: Lecture Notes</a></td><td>25</td><td>0</td><td>LG</td><td>physics-based ML 강의 노트임. 연구 기여 아님</td></tr>
<tr><td>415</td><td><a href='https://arxiv.org/abs/2612.18087'>LoRA Rank Allocation from a Searched Mixture of Three Layer Signals Gives No Gain over Uniform Rank: A Controlled Study</a></td><td>25</td><td>0</td><td>LG</td><td>LoRA rank 할당이 이득 없다는 음성 결과임</td></tr>
<tr><td>416</td><td><a href='https://arxiv.org/abs/2612.18162'>Energy-Efficient Inference of Multi-Model Workloads on Mixed-Precision Accelerator Systems</a></td><td>25</td><td>0</td><td>LG</td><td>가속기 에너지 효율 추론 스케줄링임. 로봇 무관함</td></tr>
<tr><td>417</td><td><a href='https://arxiv.org/abs/2612.18221'>Robust Lithology Identification Across Unseen Wells and Missing Log Curves via Missingness-Explicit Dual-View Fusion</a></td><td>25</td><td>0</td><td>LG</td><td>암석 분류 도메인 응용임</td></tr>
<tr><td>418</td><td><a href='https://arxiv.org/abs/2612.18241'>A Cycle-Consistent Generative Meta Learning Model Using Limited Data for Intelligent Fault Diagnosis</a></td><td>25</td><td>0</td><td>LG</td><td>고장 진단 meta learning임. 증분적임</td></tr>
<tr><td>419</td><td><a href='https://arxiv.org/abs/2612.18335'>PERLE : A Rule-Based Interpretable Approach for Detecting Peer Effects</a></td><td>25</td><td>0</td><td>LG</td><td>peer effect 규칙 기반 탐지임</td></tr>
<tr><td>420</td><td><a href='https://arxiv.org/abs/2612.18457'>On the Computational Complexity of Explaining Graph Neural Networks</a></td><td>25</td><td>0</td><td>LG</td><td>GNN 설명 계산 복잡도 이론임</td></tr>
<tr><td>421</td><td><a href='https://arxiv.org/abs/2612.18572'>Certified Frame Pruning for CTC-Based Speech and Text Recognition</a></td><td>25</td><td>0</td><td>LG</td><td>CTC frame pruning 인증임</td></tr>
<tr><td>422</td><td><a href='https://arxiv.org/abs/2612.18623'>Sparse Mixture of Experts for Accelerating Machine-Learned Interatomic Potentials</a></td><td>25</td><td>0</td><td>LG</td><td>MLIP용 sparse MoE임</td></tr>
<tr><td>423</td><td><a href='https://arxiv.org/abs/2612.18850'>GReDI: Relational Database Imputation via Conditional Heterogeneous Graph Diffusion</a></td><td>25</td><td>0</td><td>LG</td><td>관계형 DB imputation임</td></tr>
<tr><td>424</td><td><a href='https://arxiv.org/abs/2612.17348'>The Answer Is Always First, and That Is Where Small Models Are Weakest: Position Bias in LLM Tool Selection on MetaTool Task2</a></td><td>25</td><td>0</td><td>NLP</td><td>tool 선택 position bias 분석임. 로봇과 무관함</td></tr>
<tr><td>425</td><td><a href='https://arxiv.org/abs/2612.17349'>Not All Linguistic Capabilities Degrade Equally Under Quantization</a></td><td>25</td><td>0</td><td>NLP</td><td>양자화가 언어 능력에 미치는 영향 분석임</td></tr>
<tr><td>426</td><td><a href='https://arxiv.org/abs/2612.17483'>SEISMOS: A Statistical Signal Detection Framework for Semantic Chunking</a></td><td>25</td><td>0</td><td>NLP</td><td>semantic chunking 통계 탐지임</td></tr>
<tr><td>427</td><td><a href='https://arxiv.org/abs/2612.17492'>What Is Language? An Algebraic Approach to Its Geometry</a></td><td>25</td><td>0</td><td>NLP</td><td>언어 대수 기하 이론임. 검증 불명확함</td></tr>
<tr><td>428</td><td><a href='https://arxiv.org/abs/2612.17493'>DAG-KBQA: Generating and Retrieving Logical Forms for Knowledge Base Question Answering via Directed Acyclic Graph Topology</a></td><td>25</td><td>0</td><td>NLP</td><td>KBQA logical form 생성·검색임</td></tr>
<tr><td>429</td><td><a href='https://arxiv.org/abs/2612.17597'>EfficientJev: Data-Free Typed Decision Acceleration with Binary Balanced Permutations</a></td><td>25</td><td>0</td><td>NLP</td><td>typed decision 가속임</td></tr>
<tr><td>430</td><td><a href='https://arxiv.org/abs/2612.18539'>Less Effort, More Gains: Back-Briefing for Efficient Human-AI Collaboration</a></td><td>25</td><td>0</td><td>NLP</td><td>인간-AI 협업 back-briefing임</td></tr>
<tr><td>431</td><td><a href='https://arxiv.org/abs/2612.18568'>When Safety and Task Accuracy Diverge in Language Models with Circuit Breakers</a></td><td>25</td><td>0</td><td>NLP</td><td>안전과 정확도 괴리 분석임</td></tr>
<tr><td>432</td><td><a href='https://arxiv.org/abs/2612.17751'>IIT Patna at &quot;ICDAR 2026 Competition on Information Extraction from Atomic Layer Deposition/Etching (ALD/E) Scientific Figures&quot;</a></td><td>25</td><td>0</td><td>CV</td><td>ALD/E 논문 그림 패널 분류 대회 보고서로 기존 VLM 세 방식 비교뿐임</td></tr>
<tr><td>433</td><td><a href='https://arxiv.org/abs/2612.17797'>IIT Patna at &quot;ICMI 2026 Grand Challenge on Cross-Cultural Misogynistic Meme Detection (CC-MMD)&quot;</a></td><td>24</td><td>0</td><td>Multimodal</td><td>밈 혐오 탐지 챌린지 참가 보고서로 CLIP·XLM-R 융합의 표준 구성임</td></tr>
<tr><td>434</td><td><a href='https://arxiv.org/abs/2612.17814'>Artificial Intelligence and Machine Learning in Emergency Evacuation Systems: State-of-Art, Challenges and Opportunities</a></td><td>24</td><td>0</td><td>LG</td><td>비상 대피 AI 문헌 리뷰로 새 방법·실험이 없음</td></tr>
<tr><td>435</td><td><a href='https://arxiv.org/abs/2612.18201'>Quantitative Competency Referential Alignment for Curriculum-Labor Market Analysis</a></td><td>24</td><td>0</td><td>LG</td><td>교육과정과 노동시장 역량 정렬 지표 제안으로 AI 연구 기여가 약함</td></tr>
<tr><td>436</td><td><a href='https://arxiv.org/abs/2612.18254'>The Space of Fitting Queries for Temporal Data Examples</a></td><td>24</td><td>0</td><td>LG</td><td>시간 데이터 fitting query의 계산 복잡도 이론 연구로 ML·로봇과 무관함</td></tr>
<tr><td>437</td><td><a href='https://arxiv.org/abs/2612.18461'>TBDM: Temporal Boundary Distillation Module for Surgical Gesture Segmentation</a></td><td>22</td><td>1</td><td>Video</td><td>수술 제스처 경계 distillation임</td></tr>
<tr><td>438</td><td><a href='https://arxiv.org/abs/2612.17867'>Clinical Prompt-Guided Region-Adaptive Low-quality Fundus Image Enhancement with Uncertainty-Aware Fusion</a></td><td>22</td><td>0</td><td>CV</td><td>안저 영상 향상 의료 응용임</td></tr>
<tr><td>439</td><td><a href='https://arxiv.org/abs/2612.17881'>From Pretext Tasks to Clinical Scores: Investigating Self-Supervised Representation Transfer for Fazekas Score Prediction</a></td><td>22</td><td>0</td><td>CV</td><td>SSL 의료 점수 예측 응용 연구임</td></tr>
<tr><td>440</td><td><a href='https://arxiv.org/abs/2612.17882'>Demographic-Guided Representation Learning with Diagnostic Consistency for Multi-Label Fundus Classification</a></td><td>22</td><td>0</td><td>CV</td><td>안저 다중라벨 인구통계 표현학습 의료 응용임</td></tr>
<tr><td>441</td><td><a href='https://arxiv.org/abs/2612.18150'>Cross-modal Heterogeneous Privileged Policy Optimization for Medical Image Understanding</a></td><td>22</td><td>0</td><td>CV</td><td>의료영상 policy optimization 응용임</td></tr>
<tr><td>442</td><td><a href='https://arxiv.org/abs/2612.18621'>DAMoE-DETR: Adaptive Mixture-of-Experts Feature Transformation for Density-Heterogeneous Tiny Object Detection</a></td><td>22</td><td>0</td><td>CV</td><td>항공영상 소형 객체 검출임</td></tr>
<tr><td>443</td><td><a href='https://arxiv.org/abs/2612.18657'>Risk-Budgeted Action Posterior Matching for Semi-Supervised 3D Medical Image Segmentation</a></td><td>22</td><td>0</td><td>CV</td><td>반지도 3D 의료 분할임</td></tr>
<tr><td>444</td><td><a href='https://arxiv.org/abs/2612.17852'>Interpretable Bangla Fake News Classification Using BERT and Traditional Machine Learning Approaches</a></td><td>22</td><td>0</td><td>NLP</td><td>벵골어 가짜뉴스 분류임. 증분적임</td></tr>
<tr><td>445</td><td><a href='https://arxiv.org/abs/2612.18601'>Privacy and Release Size in Synthetic Data: Optimal Disclosure Power</a></td><td>22</td><td>0</td><td>LG</td><td>합성 데이터 privacy 이론임</td></tr>
<tr><td>446</td><td><a href='https://arxiv.org/abs/2612.18647'>TREK: Benchmarking Reaction-Level Transition-State Ensemble Recovery</a></td><td>22</td><td>0</td><td>LG</td><td>반응 전이상태 벤치마크임</td></tr>
<tr><td>447</td><td><a href='https://arxiv.org/abs/2612.18877'>FHT: Federated Hoeffding Trees for Distributed Stream Mining</a></td><td>22</td><td>0</td><td>LG</td><td>federated Hoeffding tree임</td></tr>
<tr><td>448</td><td><a href='https://arxiv.org/abs/2612.18908'>cNODE: A Continuous-Time Neural ODE Transformer for Early Sepsis Prediction</a></td><td>22</td><td>0</td><td>LG</td><td>패혈증 예측 neural ODE임</td></tr>
<tr><td>449</td><td><a href='https://arxiv.org/abs/2612.17472'>Language Models Demand New Computer Science</a></td><td>22</td><td>0</td><td>NLP</td><td>LM 시대 컴퓨터 과학 입장 논문임. 근거 약함</td></tr>
<tr><td>450</td><td><a href='https://arxiv.org/abs/2612.17649'>Relevance Is Not Admissibility: When Does Source Conditioning Help Web Fact Verification?</a></td><td>22</td><td>0</td><td>NLP</td><td>웹 사실 검증 근거 조건화임</td></tr>
<tr><td>451</td><td><a href='https://arxiv.org/abs/2612.18116'>Proof-Carrying Claims: Claim-Level Verification for LLM Data Statements</a></td><td>22</td><td>0</td><td>NLP</td><td>LLM 통계 주장 검증임</td></tr>
<tr><td>452</td><td><a href='https://arxiv.org/abs/2612.18153'>Multi-Candidate Verbalization as a Reactive Measurement Instrument: Taxonomy, Reconciliation, and Bounds under Homogenization and Knowledge Collapse</a></td><td>22</td><td>0</td><td>NLP</td><td>다중 후보 verbalization 측정 분류임</td></tr>
<tr><td>453</td><td><a href='https://arxiv.org/abs/2612.18440'>How Does Context Reach the Decision? A Mechanistic Analysis of LLM-based Entity Disambiguation</a></td><td>22</td><td>0</td><td>NLP</td><td>개체 중의성 해소 기계적 분석임</td></tr>
<tr><td>454</td><td><a href='https://arxiv.org/abs/2612.18548'>A Galois-Inspired Box Geometry for Ordered Semantic Relation</a></td><td>22</td><td>0</td><td>NLP</td><td>Galois 상자 기하 의미 관계임</td></tr>
<tr><td>455</td><td><a href='https://arxiv.org/abs/2612.18607'>Regional Language and Artificial Intelligence in the Era of Digital Transformation: Position Paper on the Future of Regional Language Research</a></td><td>22</td><td>0</td><td>NLP</td><td>지역어 연구의 AI 활용 방향을 정리한 position paper로 실험·방법 기여 없음</td></tr>
<tr><td>456</td><td><a href='https://arxiv.org/abs/2612.18915'>Financial Agents in the Wild: Architectures, Evaluation, and Open Challenges</a></td><td>22</td><td>0</td><td>NLP</td><td>금융 agent 튜토리얼 소개문으로 연구 기여 없음</td></tr>
<tr><td>457</td><td><a href='https://arxiv.org/abs/2612.17804'>From Chatbot to Agent Fleet: A Deployment Pattern Taxonomy for Enterprise LLM Systems</a></td><td>22</td><td>0</td><td>LG</td><td>기업 LLM 배포 패턴 분류와 성숙도 모델을 제시한 개념 정리로 실험 근거가 없음</td></tr>
<tr><td>458</td><td><a href='https://arxiv.org/abs/2612.17670'>UruBots RoboCup@Home 2027 Team Description Paper</a></td><td>20</td><td>6</td><td>Navigation</td><td>RoboCup@Home 팀 기술 설명 문서임. 연구 기여 아님</td></tr>
<tr><td>459</td><td><a href='https://arxiv.org/abs/2612.18029'>OmniSAR: A Unified Dataset and Benchmark for Few-Shot SAR Image Classification</a></td><td>20</td><td>0</td><td>CV</td><td>SAR few-shot 데이터셋임</td></tr>
<tr><td>460</td><td><a href='https://arxiv.org/abs/2612.18156'>MedITRP: Medical Image-Tabular Role-Conditioned Prompting with Biomedical Vision-Language Models</a></td><td>20</td><td>0</td><td>Multimodal</td><td>의료 이미지-표 데이터 분류임</td></tr>
<tr><td>461</td><td><a href='https://arxiv.org/abs/2612.18253'>Transforming Commodity IP Cameras into Smart Biometric Vision Nodes: A Production Hybrid Edge-Cloud Architecture for Real-Time Face Recognition</a></td><td>20</td><td>0</td><td>CV</td><td>CCTV 생체인식 시스템 보고임</td></tr>
<tr><td>462</td><td><a href='https://arxiv.org/abs/2612.18370'>TNI-Seg: Textual Non-Interference for Medical Vision-Language Segmentation under Prompt Interventions (Extended Version)</a></td><td>20</td><td>0</td><td>CV</td><td>의료 VL 분할 prompt 간섭임</td></tr>
<tr><td>463</td><td><a href='https://arxiv.org/abs/2612.18406'>GestaltHeart: Mending a Broken Heart from Fragments That Never Align</a></td><td>20</td><td>0</td><td>CV</td><td>심장 모델 의료 응용임</td></tr>
<tr><td>464</td><td><a href='https://arxiv.org/abs/2612.18634'>SQuARe: Robust Study-Level Radiology Models from Any Frozen Volume Encoder</a></td><td>20</td><td>0</td><td>CV</td><td>방사선 study-level 모델임</td></tr>
<tr><td>465</td><td><a href='https://arxiv.org/abs/2612.18635'>GUTooth: 3D Teeth Segmentation via Geometric Unwrapping</a></td><td>20</td><td>0</td><td>3D Vision</td><td>치아 3D 분할임</td></tr>
<tr><td>466</td><td><a href='https://arxiv.org/abs/2612.18799'>Compact Crack Skeletal Graph Vectorization via Learned Structural-Node Localization for Engineering Analysis</a></td><td>20</td><td>0</td><td>CV</td><td>균열 skeleton 벡터화임</td></tr>
<tr><td>467</td><td><a href='https://arxiv.org/abs/2612.18360'>Linking Biological Spatial Progression to Time to Dementia in Alzheimer&#x27;s Disease</a></td><td>20</td><td>0</td><td>LG</td><td>알츠하이머 진행 모델링임</td></tr>
<tr><td>468</td><td><a href='https://arxiv.org/abs/2612.18566'>Beyond Arithmetic Averaging: Comparator-Aware Evaluation of Adaptive Routing for Wearable Heart-Rate Estimation</a></td><td>20</td><td>0</td><td>LG</td><td>웨어러블 심박 라우팅 평가임</td></tr>
<tr><td>469</td><td><a href='https://arxiv.org/abs/2612.18692'>Benchmarking Language Models on Registered Clinical Trial Analyses</a></td><td>20</td><td>0</td><td>NLP</td><td>임상시험 분석 벤치마크임</td></tr>
<tr><td>470</td><td><a href='https://arxiv.org/abs/2612.18768'>Failure of Correlation Filters in Selecting Contributing Features</a></td><td>20</td><td>0</td><td>LG</td><td>상관 필터 한계 지적임</td></tr>
<tr><td>471</td><td><a href='https://arxiv.org/abs/2612.17476'>SynthDocQA: Infinite Ground Truth for File-Grounded Enterprise LLM Evaluation</a></td><td>20</td><td>0</td><td>NLP</td><td>기업 문서 QA 벤치마크임</td></tr>
<tr><td>472</td><td><a href='https://arxiv.org/abs/2612.17478'>A Biomedical Text Corpora Dataset for Interpreting Clinical Vision-Language Models</a></td><td>20</td><td>0</td><td>NLP</td><td>생체의학 코퍼스 데이터셋임</td></tr>
<tr><td>473</td><td><a href='https://arxiv.org/abs/2612.17673'>From Patient Journeys to Medical Evidence Graphs - Optimizing Clinical Question Answering with Structured Memory</a></td><td>20</td><td>0</td><td>NLP</td><td>의료 근거 그래프 QA임</td></tr>
<tr><td>474</td><td><a href='https://arxiv.org/abs/2612.17773'>The Semantic Structure of Frame-Based Embedding Spaces</a></td><td>20</td><td>0</td><td>NLP</td><td>frame 기반 임베딩 공간 분석임</td></tr>
<tr><td>475</td><td><a href='https://arxiv.org/abs/2612.18456'>AI for the Energy System - Review of a joint Workshop by IEA Wind Tasks 51 and 63</a></td><td>20</td><td>0</td><td>LG</td><td>에너지 시스템 AI 워크숍 보고서로 연구 기여가 없음</td></tr>
<tr><td>476</td><td><a href='https://arxiv.org/abs/2612.18630'>musicspace: Interactive Visualization of Music Recommendation Embedding Spaces</a></td><td>20</td><td>0</td><td>LG</td><td>음악 추천 embedding 공간 시각화 도구로 연구 기여와 평가가 거의 없음</td></tr>
<tr><td>477</td><td><a href='https://arxiv.org/abs/2612.18688'>Artificial Intelligence for Decision Support in Command and Control Systems</a></td><td>20</td><td>0</td><td>LG</td><td>2018년 군 지휘통제 AI 활용 서술 보고로 현재 연구 기여가 없음</td></tr>
<tr><td>478</td><td><a href='https://arxiv.org/abs/2612.17980'>Refocus-Consistent Watermarking for Light-Field Images via DC-QIM Embedding in the Sub-Aperture Image Domain</a></td><td>18</td><td>0</td><td>CV</td><td>라이트필드 워터마킹으로 무관함</td></tr>
<tr><td>479</td><td><a href='https://arxiv.org/abs/2612.18544'>How Much Annotation Does Automatic Road Condition Scoring Need? A Compact Action-Camera Dataset and Kilometer-Level Validation of the Brazilian Maintenance Condition Index</a></td><td>18</td><td>0</td><td>CV</td><td>도로 상태 점수 데이터셋임</td></tr>
<tr><td>480</td><td><a href='https://arxiv.org/abs/2612.18862'>LesionCompass: Probing Location Understanding in Text-Prompted 3D Medical Models</a></td><td>18</td><td>0</td><td>Multimodal</td><td>의료 3D 위치 이해 probing임</td></tr>
<tr><td>481</td><td><a href='https://arxiv.org/abs/2612.17473'>BIAS-LL: Understanding Bias in Legal Natural Language Processing</a></td><td>18</td><td>0</td><td>NLP</td><td>법률 NLP 편향 분석임</td></tr>
<tr><td>482</td><td><a href='https://arxiv.org/abs/2612.17477'>When High Accuracy Misleads: Unequal False-Positive Risk and Bias in AI-Text Detection</a></td><td>18</td><td>0</td><td>NLP</td><td>AI 텍스트 탐지 편향 분석임</td></tr>
<tr><td>483</td><td><a href='https://arxiv.org/abs/2612.17480'>On-Device Adaptation of Whisper to East African Accented English for an Offline Personal Assistant</a></td><td>18</td><td>0</td><td>Speech</td><td>Whisper 억양 적응임</td></tr>
<tr><td>484</td><td><a href='https://arxiv.org/abs/2612.17639'>Luxical 2.0: Upgraded Lexical-Dense Embeddings</a></td><td>18</td><td>0</td><td>NLP</td><td>경량 임베딩 업그레이드임</td></tr>
<tr><td>485</td><td><a href='https://arxiv.org/abs/2612.17771'>Cultural Alignment in Large Language Models: Temporal Shifts and Version Effects Across Languages and Subcultures</a></td><td>18</td><td>0</td><td>NLP</td><td>LLM 문화 정렬 시간 변화임</td></tr>
<tr><td>486</td><td><a href='https://arxiv.org/abs/2612.17869'>Slot-Filling Machines? Type frequency and distributional skewness condition learning of abstract slots in English NPN constructions</a></td><td>18</td><td>0</td><td>NLP</td><td>slot-filling 구문 학습 연구임</td></tr>
<tr><td>487</td><td><a href='https://arxiv.org/abs/2612.17886'>Benchmarking Chinese Database Question Answering from Source Discovery to Final Answers</a></td><td>18</td><td>0</td><td>NLP</td><td>중국어 DB QA 벤치마크임</td></tr>
<tr><td>488</td><td><a href='https://arxiv.org/abs/2612.18258'>Personalising language embeddings reveals structured individual differences in how humans represent meaning</a></td><td>18</td><td>0</td><td>NLP</td><td>개인별 의미 차이 임베딩임</td></tr>
<tr><td>489</td><td><a href='https://arxiv.org/abs/2612.18242'>Microcontroller-Based Automatic Winding System for Improved Accuracy and Productivity in Coil Manufacturing</a></td><td>15</td><td>1</td><td>Hardware</td><td>코일 권선 마이크로컨트롤러 시스템임. 무관함</td></tr>
<tr><td>490</td><td><a href='https://arxiv.org/abs/2612.18637'>Physics-Based Modeling and Simulation Framework for Variable-Topology Planetary Aerobot Analyses</a></td><td>15</td><td>1</td><td>Aerospace</td><td>금성 aerobot 모델링임. 무관함</td></tr>
<tr><td>491</td><td><a href='https://arxiv.org/abs/2612.18159'>An Automated Pipeline for Building Family Trees from Scanned Chinese Genealogies</a></td><td>15</td><td>0</td><td>CV</td><td>족보 스캔 가계도 구축 파이프라인임</td></tr>
<tr><td>492</td><td><a href='https://arxiv.org/abs/2612.18892'>No More Half Measures: CT Report Generation Needs Location, Size, and Better Baselines</a></td><td>15</td><td>0</td><td>Multimodal</td><td>CT 보고서 생성임</td></tr>
<tr><td>493</td><td><a href='https://arxiv.org/abs/2612.18797'>What Can Machine Learning Learn About Bitcoin&#x27;s Next-Day Direction?</a></td><td>15</td><td>0</td><td>LG</td><td>비트코인 방향 예측임. 무관함</td></tr>
<tr><td>494</td><td><a href='https://arxiv.org/abs/2612.17579'>SMSPsych: Automated Multi-Label Mapping of Psychological Techniques and Factors in SMS Texts</a></td><td>15</td><td>0</td><td>NLP</td><td>SMS 피싱 심리 기법 분류임</td></tr>
<tr><td>495</td><td><a href='https://arxiv.org/abs/2612.17593'>Transformer-in-Paper and The Next Word Lab: An open hands-on resource for language-model literacy</a></td><td>15</td><td>0</td><td>NLP</td><td>교육용 LM 학습 자원임</td></tr>
<tr><td>496</td><td><a href='https://arxiv.org/abs/2612.17648'>How Widespread Is Accent-Language Confusion in MMS-LID? A Broad Sweep Across African Accents in AfriSpeech-200</a></td><td>15</td><td>0</td><td>Speech</td><td>억양-언어 혼동 분석임</td></tr>
<tr><td>497</td><td><a href='https://arxiv.org/abs/2612.18339'>EventBound-Lit: What Do Narrative Transition Scores Measure?</a></td><td>15</td><td>0</td><td>NLP</td><td>서사 전이 점수 분석임</td></tr>
<tr><td>498</td><td><a href='https://arxiv.org/abs/2612.18376'>Calibrating the weight of normal and abnormal findings in radiology report evaluation</a></td><td>15</td><td>0</td><td>NLP</td><td>방사선 보고서 평가 지표임</td></tr>
<tr><td>499</td><td><a href='https://arxiv.org/abs/2612.18583'>Reading the Chat Room: Classifying Intents within an Irish Casual Football Community for Use in Automated Admin</a></td><td>12</td><td>0</td><td>NLP</td><td>아일랜드 축구 채팅 의도 분류임</td></tr>
<tr><td>500</td><td><a href='https://arxiv.org/abs/2612.18911'>Filament-Level Fusion of Whole-Disk U-Nets with a Learned Candidate-Quality Head</a></td><td>10</td><td>0</td><td>CV</td><td>태양 필라멘트 챌린지 보고임</td></tr>
</tbody></table>

</details>
