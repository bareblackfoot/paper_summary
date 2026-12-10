# 오늘의 arXiv Top 15: 2026-12-10 (목)

> 대상: cs.CV, cs.LG, cs.RO, cs.CL, cs.AI 의 **New submissions 전수 평가**

**신규 논문 수: 전체 563편 → 중복 제거 후 563편 (이번 평가 대상 563편)**

| 카테고리 | New submissions |
|---|---|
| cs.CV | 203 |
| cs.LG | 125 |
| cs.RO | 80 |
| cs.CL | 55 |
| cs.AI | 100 |

---

## Top 15

### 1. Follow the BEEP: Belief over Entities for Embodied Spatial Perception (82점)

[arXiv](https://arxiv.org/abs/2612.14252) · [PDF](https://arxiv.org/pdf/2612.14252) · [alphaXiv](https://www.alphaxiv.org/abs/2612.14252)

- **저자**: Daniel Wang, Lan Wang, Yu-Jhe Li, Ayush Jain, Phillip Lee, Ruxiao Duan, Patrick Rim, Jui-Hsin Lai 외 3명
- **분야**: Embodied AI · robotics relevance 9/10 · 1차 스크리닝 80점
- **읽은 원문**: PDF 전문

> RGB view만 받아 장면의 물체·방·카메라마다 3D 위치와 크기를 확률분포로 예측하는 모델 BEEP를 만들고, 고정된 VLM agent가 이 분포를 유일한 공간 인식 도구로 쓰게 함. 새 benchmark BEEP-Bench에서 정답률이 가장 강한 baseline의 39.0%에서 63.9%로 오름.

**무슨 문제인가**

VLM은 장면의 metric 3D 구조를 다루는 데 약함. VLM을 공간 QA 데이터로 직접 fine-tuning하면 데이터가 적어 overfitting과 catastrophic forgetting이 생김. 대안으로 VLM을 고정하고 depth·mask 도구, object map, scene graph, 3D box 예측기를 붙이는 방법이 쓰임. 이 방법들은 모두 화면에 보인 표면에서 물체를 만들기 때문에 가려진 부분이나 아직 안 본 물체에 대해서는 아무 추정도 갖지 않음. 그래서 agent가 어디를 더 봐야 하는지, 언제 멈춰도 되는지를 판단할 근거가 없음.

**어떻게 푸나**

BEEP(Belief over Entities for Embodied Spatial Perception)는 RGB view 묶음과 FIND(lamp) 같은 질의를 입력으로 받음. 출력은 질의에 맞는 entity(물체, 방, 카메라)의 개수 분포와, entity마다 이름, 3D 속성 분포, entity 사이 관계 확률임. 속성은 물체의 경우 3D box(중심, log 크기, yaw)이고 각 값은 Student-t 분포의 위치와 scale로 나옴. backbone은 Qwen3.5-4B이고 VGGT-Omega의 3D feature를 앞 3개 attention layer에 더함. entity마다 start, 이름, seg, attr token을 이어 붙이고, 이름만 text로 생성하며 나머지는 seg·attr token의 latent에서 가벼운 head로 회귀함. 추론 때는 decoder가 낸 box를 prior로 두고, entity에 매칭된 3D 점을 포함하고 빈 공간을 침범하지 않도록 L-BFGS로 box를 다시 맞춤. 학습은 QA 쌍 없이 시뮬레이션 집, 실제 RGB-D scan, 3DGS 재구성에서 만든 642k 시퀀스의 3D annotation에 대한 log-likelihood 최대화로만 함. 고정된 Qwen3.8-27B agent는 BEEP에 질의하거나, 카메라를 움직이거나, 답을 내는 세 행동 중 하나를 매 step 고름.

**결과**

- 능동 탐색 QA 5개 benchmark 모두에서 정답률과 SPL(경로 길이로 가중한 성공 점수)이 가장 높음. BEEP-Bench(처음 view에 필요한 물체가 안 보이는 상태에서 집을 돌아다니며 3D 거리·크기를 답하는 과제)의 정답률은 63.9%로, 가장 강한 baseline Pred-EQA는 39.0%임. GOAT-Bench(여러 형태의 목표를 차례로 찾아가는 navigation benchmark) 목표 도달률은 70.3% 대 52.5%(3D-Mem)이고, 목표당 view 수는 4.0 대 20.9임.
- 카메라 pose 없이 view만 주는 수동 QA인 ReVSI에서 82.6%로, 같은 agent에 segmentation·depth 도구를 준 SpatialClaw의 74.5%보다 8.1퍼센트포인트 높음. view가 주어지는 수동 공간 QA 7개 benchmark 중에서는 MindCube-Tiny만 GeoThinker(93.7% 대 86.4%)에 짐.
- 예측한 불확실성으로 box 예측이 틀렸는지를 가려내는 능력을 AUROC로 잼. 같은 RGB 입력에서 BEEP의 AUROC는 0.83이고 Boxer는 0.63임. Boxer에 sensor depth와 pose를 더 줘도 0.84 대 0.80으로 BEEP가 높음.
- 학습 data를 1/4로 줄인 ablation에서 안 보인 물체까지 학습 target에 넣으면, 점 추정 head는 mAP가 15.8%에서 14.7%로 내림. 불확실성 head는 17.4%에서 18.8%로 오름. agent에서 BEEP를 빼면 능동 과제 평균 view 수가 12.8에서 28.3으로 늘고 평균 정답률은 65.9%에서 51.7%로 내림.

**한계**

모든 능동 실험은 시뮬레이션 집과 3DGS 재구성 안에서 했고 실로봇 실험은 없음. 저자가 밝힌 대로 장면이 episode 안에서 정적이라고 가정하고, 쌓인 view를 매번 다시 encoding함. pose 없이 12m 이상 걸으면 RGB-only 점수가 57.8%에서 49.7%로 내리고, 40cm 이하 작은 물체는 box가 커지는 경향이 있음. 원문 텍스트에서 코드 공개 주소는 확인 불가함.

**누리랩 연구와의 연결**

- 안 본 물체까지 3D 위치를 분포로 들고 있다가 관측이 들어오면 좁히는 구조라서, active perception과 NBV에서 어디를 볼지 고르는 기준으로 바로 쓸 수 있음. object-centric scene graph나 robot memory를 불확실성 있는 entity 집합으로 만드는 연구의 비교 대상임.
- 공간 인식 모델을 QA 없이 3D annotation으로만 학습하고 VLM은 고정하는 분업 구조는, VLA나 manipulation planner에 metric 3D 상태를 넘기는 인터페이스 설계에 참고가 됨.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 왼쪽은 image encoder와 3D encoder feature를 VLM attention layer에 넣고, 질의 뒤에 count와 entity token을 붙이는 encoding 단계임. 오른쪽은 seg latent로 affinity를, attribute head로 center·extent·rotation 분포를 내고 box를 다시 맞추는 decoding 단계임.*

---

### 2. Dataset as Policy: Generalizing Dexterity through Agentic Composition (82점)

[arXiv](https://arxiv.org/abs/2612.14378) · [PDF](https://arxiv.org/pdf/2612.14378) · [alphaXiv](https://www.alphaxiv.org/abs/2612.14378) · [프로젝트 페이지](https://jingliangli.com/DaP/)

- **저자**: Jingliang Li, Daoyuan Zhu, Jindou Jia, Jiahua Dong, Tuo An, Yuxuan Hu, Yuman Gao, Jianfei Yang
- **분야**: Manipulation · robotics relevance 9/10 · 1차 스크리닝 76점
- **읽은 원문**: PDF 전문

> 22-DoF 촉각 손의 teleoperation dataset을 접촉 단위 조각으로 잘라 두고, coding agent가 이 조각을 새 물체에 맞춰 이어 붙여 새 과제를 policy 학습 없이 수행함. 실로봇 5개 시험 조건 평균 성공률이 80%로, 같은 언어 모델을 쓰되 조각이 없는 coding agent의 18%보다 높음.

**무슨 문제인가**

다지 로봇 손은 teleoperation demonstration으로 imitation learning을 하면 정교한 손가락 동작을 배우지만, 새 물체·장면·과제마다 demonstration과 재학습이 다시 필요함. VLA는 손가락 동작을 학습 때 본 장면과 물체, 과제 순서와 함께 외우므로 조건이 바뀌면 성공률이 크게 내림. 반대로 언어 모델이 로봇 코드를 쓰는 Code as Policy 방식은 새 지시를 데이터 없이 따르지만 손가락 동작을 처음부터 탐색해야 함. 22 DoF 손은 접촉 조합이 매우 많고 성공하는 동작은 좁으므로, 이 탐색이 실로봇에서 잘 되지 않음.

**어떻게 푸나**

DaP(Dataset as Policy)는 공개 teleoperation dataset을 손가락 동작의 출처로 쓰고, coding agent가 그 동작을 조합해 과제 프로그램을 씀. 먼저 SharpaDex v1.0(두 손 22-DoF 촉각 손으로 모은 300시간, 59개 과제)의 각 demonstration을 손별로 접촉 변화 지점에서 자름. 손끝 힘이 1N을 넘는 순간과 내려가는 순간을 기준으로 잡기(grasp)·조작(manipulation)·놓기(release) 조각(contact snippet)을 만듦. 각 조각은 시작과 끝의 손 상태(빈 손, 또는 어떤 물체 종류를 어느 손가락으로 잡았는지)를 가지며, 앞 조각의 끝 상태와 뒤 조각의 시작 상태가 맞으면 graph의 edge로 이음. 실행할 때는 stereo point cloud에 단순 도형을 맞춰 물체 자세와 크기를 구하고, agent가 고른 접촉 위치로 조각의 손목 궤적을 옮김. 이어서 손가락별 굽힘 비율을 조절해 손끝 촉각 힘이 기준을 넘고 균형이 맞을 때까지 쥐며, 실패하면 다른 접촉 위치로 다시 시도함. agent는 지시와 장면 이미지를 입력으로 받아 손마다 graph 위 경로를 정하고, 조각 사이 팔 이동과 dataset에 없는 동작(예: 젓기)은 직접 Python 코드로 씀. 실패한 호출은 원인과 힘·이미지 기록과 함께 agent에게 돌아가 프로그램을 고치게 하고, 성공한 조각과 접촉 위치는 물체별 memory에 저장됨.

**결과**

- 실로봇 5개 시험 조건(처음 보는 병 3개의 뚜껑 열기, 깜박이는 색 조명 아래 pick and place, dataset에 없는 8단계 소금 과제)에서 각 10회씩 잼. 전체 성공률은 DaP 80%(40/50), 손가락 동작까지 실로봇 탐색으로 짜는 coding agent RAX 18%(9/50), π0.5 0%임.
- RAX는 같은 Claude Opus 5.5와 같은 로봇 인터페이스를 쓰고 손가락 동작까지 실로봇 탐색으로 짜는 coding agent임. pick and place는 9/10을 성공했지만 뚜껑 열기와 소금 과제는 한 번도 성공하지 못함. 저자는 이 차이를 contact snippet의 효과로 해석함.
- 59개 SharpaDex 과제 전체로 fine-tuning한 π0.5는 모든 조건에서 0회 성공함. DaP는 병별 뚜껑 열기 9, 4, 9회, 소금 과제 8회를 성공함. 목이 좁은 유리병(Bottle 2)이 가장 어려웠음.
- DaP가 사과와 레몬을 높이가 다른 두 그릇에 담는 새 과제를 10/10 성공하고, 검증된 실행 50개를 demonstration으로 저장함. 이것으로 fine-tuning한 π0.5가 9/10을 성공하고 DaP보다 빨리 끝냄. 시간 수치는 본문에서 확인 불가임.

**한계**

시험 조건마다 10회뿐이고 물체 위치만 시행마다 바꿈. 평가 전에 DaP와 RAX가 실로봇에서 프로그램을 미리 다듬는데, 그 시도 횟수와 비용은 보고되지 않음. dataset을 실험 로봇과 같은 모델의 손으로 모았다는 전제가 있고, 촉각 적응·memory 각각의 기여를 떼어 본 ablation이나 코드 공개 언급은 없음.

**누리랩 연구와의 연결**

- demonstration을 접촉 상태로 자른 조각을 graph로 이어 새 과제를 만드는 방식은 skill chaining과 dexterous manipulation에서 VLA 학습을 대신하는 비교 대상이 됨. 접촉 실패를 촉각으로 검출해 재시도하고 agent가 고치는 구조는 failure detection·recovery 연구와 바로 이어짐.
- 물체별로 성공한 조각과 접촉 위치를 저장하는 memory와, 검증된 실행을 VLA 학습 데이터로 되돌리는 흐름은 robot memory와 데이터 생성 연구에 참고가 됨.

*대표 그림: 회색 천 위 흰색 원통형 거치대에 검은 손잡이의 숟가락이 꽂혀 있는 장면을 잘라 낸 실로봇 사진임. 로봇 손이나 수치는 보이지 않으며, 측정 결과가 아니라 실험 장면 한 컷임.*

---

### 3. Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations (80점)

[arXiv](https://arxiv.org/abs/2612.13810) · [PDF](https://arxiv.org/pdf/2612.13810) · [alphaXiv](https://www.alphaxiv.org/abs/2612.13810) (요약 있음) · [프로젝트 페이지](https://tairos.tencent.com/openSourceModels/hy-embodied-apexio-1.0) · [코드](https://github.com/Tencent-Hunyuan/Hy-Embodied-Apexio-1.0)

- **저자**: Weijie Zhou, Yuyang Zhang, Zibo Zhang, Chengwei Zhu, Yufei Huang, Zeyu Huang, Yuchun Guo, Haitao Lin 외 13명
- **분야**: VLA · robotics relevance 10/10 · 1차 스크리닝 76점
- **읽은 원문**: PDF 전문

> 로봇이 쉬지 않고 돌아가는 동안 느린 추론 모델을 언제 부를지를, 자기 행동의 결과를 예측한 값과 실제 관측의 차이로 정하게 만든 계층형 구조임. 실제 연속 운용에서 고정 주기로 부르는 방식과 같은 95% 성공률을 내면서 추론 모델 입력 token 양을 74% 줄임.

**무슨 문제인가**

열린 환경에서 계속 켜져 있는 로봇은 언제 행동하고, 언제 기다리고, 언제 계획을 다시 세울지를 스스로 정해야 함. VLA는 제어 step마다 VLM으로 바뀌지 않은 지시를 다시 encoding하므로 지연이 VLM 크기에 묶이고, 행동이 실제로 먹혔는지 확인하는 신호도 없음. World-Action Model(WAM)은 미래를 예측하지만 목표를 조건으로 받아 성공했을 때의 장면을 예측하므로, 이상 탐지가 성공 쪽으로 치우치고 목표가 없는 대기 상태에서는 정의되지 않음. 고수준 planner를 정해진 주기로 부르면 아무 일 없을 때 호출이 낭비되고, 주기 사이의 사건은 놓침.

**어떻게 푸나**

Apexio는 필요할 때만 깨어나는 인지 계층과 15Hz 이상으로 항상 도는 PerAction(perception-action) core를 나눔. 인지 계층의 Cognition-Sys2는 복잡한 과제와 올라온 사건을 받아 subgoal을 이어갈지, 멈출지, 새 언어 subgoal을 줄지 정함. Cognition-Sys1은 embodied VLM으로, subgoal이 바뀔 때만 현재 카메라 3개 장면에 맞춰 subgoal을 goal token 32개로 바꾸고 이 token은 제어 loop 밖에 저장되어 재사용됨. PerAction은 하나의 Mixture-of-Transformers 안에 전문가 3개를 둠. Perception은 목표를 보지 않고 관측을 encoding함. Action은 목표를 받아 1초 길이 action chunk와 subgoal 진행도를 냄. Prediction은 실제로 보낸 행동만 받아 1초 뒤 DINOv3 feature와 proprioception을 예측함. attention mask로 Prediction이 목표와 Action 내부 상태를 못 보게 막으므로, 대기 중(행동 0)에도 예측이 정의됨. 예측과 실제 관측의 차이가 정해 둔 기준값을 넘거나 진행도가 높으면 Event Trigger가 Cognition-Sys2를 깨움. 사람·로봇 데이터 약 30.6k시간(유휴 구간을 뺀 실행 시간)으로 0.47B, 1.46B, 3.26B 세 크기를 처음부터 사전학습함.

**결과**

- 실제 환경 연속 운용(차 마시는 방 한 곳, 하나의 지시를 오래 유지)에서 과제 성공률이 95%로 고정 주기 호출과 같음. Cognition-Sys2 입력 token 양은 고정 주기 호출보다 74% 적었고, 장면 사건은 모두 탐지했으며 빈 장면 대기 중 깨움은 5%였음. Cognition-Sys2 호출의 76%가 PerAction 내부의 예측 오차와 진행도 신호로 일어남.
- 목표 token을 loop 밖에 저장하므로 RTX 5090 D v2에서 action 생성 지연(모델 forward 중앙값)이 7.8~28.1ms임. 비교한 VLA와 WAM보다 모두 빠르다고 저자가 보고함.
- RoboTwin 2.0(양팔 조작 시뮬레이션 과제 50개)에서 가장 큰 모델이 Cognition-Sys2 도움을 받아 평균 성공률 79.4%를 냄. 깨끗한 장면으로 학습하고 무작위 장면에서 평가하는 C2R 설정에서는 에피소드 시작 때 생성 모델로 방해 물체를 지운 장면을 한 번 주어 57.8%에서 71.3%로 오름.
- 실로봇 조작에서 fine-tuning한 Apexio의 성공률이 83.3%로 π0.5의 66.7%보다 16.6퍼센트포인트 높음.

**한계**

제공된 원문 텍스트에서는 실험 절 대부분이 빠져 있어, 연속 운용의 trial 수와 baseline 실행 policy 조건은 본문에서 확인 불가임. 이번 버전은 외부 저수준 제어기 위에서 돌고, 100Hz 반사 계층은 구조로만 제시됨. 부록 분석에서 C2R 실패의 대부분은 방해 물체로 인한 시각적 대상 혼동이었고, 저자도 이 shortcut이 해결된 것이 아니라 장면 편집으로 우회한 것이라고 밝힘.

**누리랩 연구와의 연결**

- 목표를 보지 않고 실제로 보낸 행동만 조건으로 하는 예측 오차를 failure detection과 사건 탐지 신호로 쓰는 구조임. 실패 탐지를 성공 궤적 편향 없이 설계하는 연구와 실행 중 언제 VLM planner를 다시 부를지 정하는 연구의 비교 대상이 됨.
- 행동 0과 반대 행동 등으로 예측을 바꿔 보는 counterfactual probe로 action 조건화를 검증한 방법은 world model 평가 절차로 가져다 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 위에서부터 인지 계층(Router, Cognition-Sys2, Cognition-Sys1), 15Hz 이상 Perception-Action 계층, 100Hz 이상 Execution 계층이 놓여 있음. 예측 결과와 실제 결과의 차이(Prediction Error)가 Event Trigger를 거쳐 인지 계층으로 올라가는 경로가 빨간 점선으로 그려져 있음.*

---

### 4. Efficient Real-World RL Post-Training in OOD Environments (80점)

[arXiv](https://arxiv.org/abs/2612.15351) · [PDF](https://arxiv.org/pdf/2612.15351) · [alphaXiv](https://www.alphaxiv.org/abs/2612.15351) · [프로젝트 페이지](https://um-arm-lab.github.io/DEPO/)

- **저자**: Fan Yang, Ziqian Wang, Jialan Wu, Dmitry Berenson
- **분야**: RL · robotics relevance 9/10 · 1차 스크리닝 78점
- **학회**: ICRA·IROS·RA-L 계열 양식 (추정) · 근거: IEEE 2단 양식, 8쪽
- **읽은 원문**: PDF 전문

> SFT 시연으로 dynamics model과 value function을 함께 미리 학습해 두고, 시연이 없는 OOD 환경에서 실로봇 RL의 탐색과 policy 갱신에 씀. SFT 성공률이 0에 가까운 실제 식기 거치 과제에서 75분 학습으로 성공률 96.7%에 도달함.

**무슨 문제인가**

π0.5 같은 VLA를 SFT한 뒤 물체의 자세나 배치가 조금만 바뀌어도 contact-rich 과제의 성공률이 0 가까이 내려감. 실로봇 RL로 이를 보완하는 기존 방법은 SFT policy가 어느 정도 성공한다는 전제에서 동작하므로, 성공이 거의 없으면 학습 신호를 얻지 못함. 그래서 기존 방법은 새 환경마다 시연이나 사람 개입을 다시 모았음. 환경이 자주 바뀌는 과제에서는 이 비용이 매번 반복됨.

**어떻게 푸나**

DEPO(Dynamics-guided Exploration and Policy Optimization)는 원래 환경의 SFT 시연 50개로 latent dynamics model과 value function을 미리 학습함. 저자의 전제는 OOD 환경에서 필요한 행동은 달라도 물체가 움직이는 방식과 과제 진행 정도는 그대로 통한다는 것임. 두 모델은 CNN encoder를 공유하고, H-step latent 예측 loss와 inverse dynamics loss, TD 기반 value loss로 함께 학습함. 탐색 단계에서는 policy가 서로 다른 초기 noise로 action chunk 후보 N개를 만들고, dynamics model이 각 후보 실행 뒤의 latent 상태를 예측함. value function이 그 상태를 점수 매기고, 점수에 대한 softmax 확률로 실제 실행할 후보를 고름. policy 갱신 단계에서는 Q-function 대신 dynamics rollout 끝 상태의 value를 미분해 action chunk의 gradient를 구함. 이 gradient는 Q-VGM(Q-function gradient로 flow policy의 velocity를 보정하는 기존 방법) 방식으로 마지막 몇 개 denoising step의 velocity 보정으로 바뀌어 flow-matching policy 학습에 쓰임. 두 모델은 학습 중에만 쓰고, 배포 때는 policy만 실행함.

**결과**

- 실제 Franka FR3로 식기 거치(dishrack) 180 episode, 콘센트 삽입(socket) 95 episode 학습 후 30회 평가함. DEPO 성공률은 96.7%와 73.3%이고, 가장 강한 baseline인 Q-VGM은 56.7%와 13.3%, policy 입력 noise만 RL로 바꾸는 DSRL은 26.7%와 6.7%임. 학습 전체 시간은 각각 75분과 54분임.
- 시뮬레이션 dishrack·socket 과제(SFT 성공률 0%)에서 320 episode 뒤 DEPO는 69%와 91%에 도달하고 baseline은 모두 20%를 넘지 못함. SFT가 28%에서 시작하는 stacking 과제에서는 240 episode 뒤 DEPO 74%, Q-VGM 79%로 비슷함.
- model-based gradient를 Q-function gradient로 바꾸면 시뮬레이션 dishrack 성공률이 69%에서 6%로, socket이 91%에서 54%로 내림. 두 모델을 시연으로 미리 학습하지 않으면 세 과제 성공률이 19%, 0%, 49%로 내림.

**한계**

실로봇 실험은 과제 2개이고, 각 OOD 환경은 고정된 한 가지 배치(yaw 약 15~20도 회전, 장애물 추가)뿐임. 저자도 탐색이 SFT policy에 기대므로 행동이 크게 달라야 하는 환경과, 미리 학습한 두 모델이 통하지 않을 만큼 큰 분포 변화는 다루지 못한다고 밝힘. 성공 판정은 사람이 하고, 원문 텍스트에서 코드 공개 여부는 확인 불가함.

**누리랩 연구와의 연결**

- VLA를 새 환경에 실로봇 RL로 적응시키는 연구에서, 작은 과제별 world model과 value function으로 탐색 후보를 고르는 구조를 그대로 비교 대상으로 쓸 수 있음.
- SFT policy가 실패만 하는 상황에서 시연 데이터의 dynamics 지식으로 복구 행동을 찾는다는 점은 failure recovery 연구와 직접 이어짐.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 원래 환경 시연으로 policy, dynamics model, value function을 미리 학습해 OOD 식기 거치 환경의 RL을 이끄는 흐름을 보이고, 아래쪽에 SFT policy 약 0%에서 75분 실로봇 RL 뒤 96.7%가 된 결과를 적음.*

---

### 5. DejaWorld: Scaling Action-Conditioned World Models through In-Context Dynamics Grounding (80점)

[arXiv](https://arxiv.org/abs/2612.15199) · [PDF](https://arxiv.org/pdf/2612.15199) · [alphaXiv](https://www.alphaxiv.org/abs/2612.15199) (요약 있음) · [프로젝트 페이지](https://dejaworld.github.io)

- **저자**: Zheng Cao, Yuncong Yang, Jiaben Chen, Kushaan Naskar, Haoyu Zhen, Chuang Gan
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 76점
- **읽은 원문**: PDF 전문

> 같은 action 숫자가 로봇·카메라·좌표 규약마다 다르게 보이는 문제를, 같은 설정에서 기록된 과거 video–action 구간을 골라 context로 넣는 방식으로 다룬 action-conditioned video world model임. 파라미터를 고정한 채 experience bank를 추가 episode 0개에서 64개로 늘리면 세 데이터셋 평균 PSNR이 26.48 dB에서 27.79 dB로 오름.

**무슨 문제인가**

action-conditioned video world model은 action 숫자를 받아 미래 영상을 예측하지만, 같은 이동 명령도 카메라 위치나 embodiment, 좌표 규약에 따라 화면에서 다르게 나타남. 그래서 여러 로봇 데이터를 한 모델로 학습하기 어렵고, 처음 보는 설정에서는 action의 뜻을 알 수 없음. 가장 가까운 선행연구 SyncWorld는 따로 찍은 calibration episode와 최근 이력 몇 구간으로 이 대응을 추론함. 이 방식은 calibration episode가 없는 설정에서는 정확도가 낮아지고, 최근 창 밖에 있는 더 유용한 과거 상호작용(다른 episode의 grasp 등)을 쓰지 못함.

**어떻게 푸나**

DejaWorld는 setup(embodiment, 카메라 배치, action 좌표 규약의 조합)마다 과거 video–action 구간을 모은 experience bank를 두고, 예측할 때마다 그중 일부를 골라 context로 씀. query는 현재 관측(anchor frame), 앞으로 실행할 16단계 action, end-effector pose로 이루어지고, 출력은 그 action을 실행했을 때의 미래 영상임. selector는 action 궤적 거리, DINOv2 feature로 잰 3인칭·손목 카메라 외형 유사도, end-effector pose 유사도를 묶은 descriptor에 학습된 선형 가중치를 곱해 후보 구간의 점수를 매김. anchor 바로 앞 구간은 항상 넣고 나머지는 점수 순으로 채워 최대 8개 구간을 generator에 넣음. 학습에서는 action 좌표축을 무작위로 바꾸고 부호를 뒤집어 action 숫자만으로는 뜻을 알 수 없게 만들고, generator가 context에서 대응을 읽도록 함. selector와 generator는 번갈아 학습되며, selector는 구간 하나만 다른 두 context에서 고정된 generator의 denoising loss가 낮은 쪽을 높게 매기도록 갱신됨.

**결과**

- 학습에 없던 설정에서 두 구간(16단계씩)을 이어 예측한 PSNR을 비교함. LIBERO-Pro2.0(시뮬레이션 단일 팔 조작 episode)에서 30.59 dB로, calibration episode를 받은 SyncWorld 29.11 dB, 최근 8구간을 쓰는 Recent-8 28.82 dB보다 높음. 실제 Franka 공개 데이터셋 AnchorZ에서는 26.95 dB 대 25.31 dB(SyncWorld, calibration 없음), 24.35 dB(Recent-8)임.
- 파라미터와 context 8구간을 고정하고 bank의 추가 episode만 0개에서 64개로 늘리면 PSNR이 LIBERO-Pro2.0에서 28.90 dB에서 30.23 dB로, AnchorZ에서 24.98 dB에서 26.64 dB로 오름. 추가 episode 16개의 내용을 바꾸면 같은 과제 episode는 1.2~1.7 dB를 올리고, 다른 setup의 episode는 0.1 dB 이내 차이에 그침.
- 비교 대상은 같은 descriptor를 같은 가중치로 더하는 fixed-weight selector임. 학습된 selector는 이보다 PSNR을 LIBERO-Pro2.0에서 1.11 dB, ManiSkill(시뮬레이션 조작 benchmark)에서 0.53 dB, AnchorZ에서 0.86 dB 높임. 빗나간 grasp를 물체를 든 것처럼 그리는 비율은 11.3%로 비교 모델들의 15.1~28.3%보다 낮음.
- GPT-6.1 Sol 기반 vision-language policy가 실행 전 계획을 미리 보게 한 LIBERO 실험(14개 과제, 70 episode)에서 성공률이 preview 없음 43%에서 DejaWorld 51%로 오름. fixed-weight 버전은 50%이고, 25 episode 부분집합에서는 fixed-weight 56%, DejaWorld 48%로 더 높았음. 시뮬레이터 정답 preview는 84%임.

**한계**

policy 실험은 시뮬레이션 LIBERO 70 episode뿐이고, 실로봇 데이터(AnchorZ와 실로봇 영상 데이터셋 RoboDojo-Real)는 오프라인 영상 예측 평가에만 쓰임. 이득 대부분이 같은 과제 episode에서 나오므로 해당 setup에서 같은 과제를 미리 기록해 두어야 함. 드문 결과 대신 흔한 결과를 그리거나 검색된 구간의 물체 색을 베끼는 실패가 보고됐고, 코드 공개 여부는 본문에서 확인 불가임.

**누리랩 연구와의 연결**

- world model에 parameter 갱신 없이 retrieval memory를 붙여 test-time에 적응시키는 구조라, robot memory와 test-time adaptation을 world model 쪽에서 다루는 연구의 직접 비교 대상임.
- 빗나간 grasp를 성공으로 그리는 fake success 분석은, world model preview를 failure detection이나 계획 선택에 쓸 때 어떤 오류를 따로 재야 하는지 보여 주는 평가 틀로 가져다 쓸 수 있음.

*대표 그림: 세 패널로 된 Figure 1임. (a)는 단일 팔 시뮬레이션·단일 팔 실로봇·양팔 시뮬레이션 데이터를 한 world model로 학습하는 구조를, (c)는 policy가 낸 action chunk 후보 세 개 중 예측 결과가 성공인 것을 실행하는 흐름을 그린 개념도임. (b)는 bank의 episode가 0개, 8개, 64개로 늘 때 예측 프레임의 PSNR이 오르는 예시와, bank 크기에 따른 LIBERO-Pro2.0 평균 PSNR 곡선을 기준선 두 개와 함께 보인 측정 결과임.*

*영상: [실제 Franka 팔이 상자에 물건을 넣는 episode에서 query 하나에 대해 context를 검색하고, 예측 영상을 실제 영상과 비교해 보인 뒤 그 episode가 experience bank에 더해지는 과정을 담은 50초 시연 영상임.](https://blog-media.assets.alphaxiv.org/videos/01a25e10-094a-7c68-b902-fffa8e4d02a3/e16b5c57-1a9a-45e7-8b27-fb755af46703) (alphaXiv 요약에서 가져옴)*

---

### 6. Steer-S1: Scaling World-Action Models via Steerability Pretraining (80점)

[arXiv](https://arxiv.org/abs/2612.15277) · [PDF](https://arxiv.org/pdf/2612.15277) · [alphaXiv](https://www.alphaxiv.org/abs/2612.15277) · [프로젝트 페이지](https://hanyangyu1021.github.io/Steer-S1/) · [코드](https://github.com/hanyangyu1021/Steer-S1.git)

- **저자**: Hanyang Yu, Haitao Lin, Qijin She, Wun Lam Yeung, Yu Liu, Yutong Wang, Jingbo Zhang, Zeyu Huang 외 3명
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> world-action model을 사전학습할 때 subtask 문장, 대상 물체 box, 2D 손끝 경로를 함께 넣어 학습시켜, 외부 VLM이 무엇을 어디로 어떻게 할지 지시하면 따르게 만듦. RoboDojo benchmark 10개 과제에서 GPT-6.1 Terra가 직접 로봇을 움직일 때 성공률 0%였던 것이 Steer-S1을 실행기로 두면 34%로 오름.

**무슨 문제인가**

Frontier VLM은 지시를 해석하고 여러 단계 계획을 세우는 능력은 좋지만, 로봇을 직접 조종하면 동작이 부정확하고 느리며 API 비용이 큼. 반대로 world-action model(WAM: 미래 영상과 행동을 같이 예측하는 policy)이나 VLA는 로봇 데이터에서 배운 action prior 덕분에 세밀하게 움직이지만, 처음 보는 장면이나 과제로는 잘 일반화하지 못함. 두 모델을 위아래로 묶으려면 아래쪽 실행기가 VLM의 지시를 정확히 따라야 하는데, 기존 WAM 사전학습은 지시를 따르는 능력을 따로 목표로 두지 않았음.

**어떻게 푸나**

Steer-S1은 VLM이 준 subtask 문장, 대상 box, 2D 경로를 따라 행동을 내도록 사전학습한 WAM임. 먼저 6개 출처의 robot demonstration 약 70만 episode, 약 6,500시간을 모아 SteerData를 만듦. 각 demonstration에 Gemini 3.8 Flash로 subtask 설명을 달고, SAM 3 물체 추적으로 대상 box를, 기록된 end-effector 위치를 영상에 투영해 2D 경로를 붙임. 서로 다른 로봇의 end-effector 기준점은 손가락 사이의 TCP(tool center point)로 통일함. 모델은 OpenWAM의 Mixture-of-Transformers 구조를 따라 Wan2.2 5B 영상 backbone과 action expert를 묶음. 입력은 box와 경로를 그려 넣은 현재 영상, 로봇 상태, subtask 문장이고 출력은 action chunk와 미래 영상임. GPM(Guidance Progress Modeling)은 미래 영상 목표에 대상 box와 아직 남은 경로만 그려 넣어, 지시를 얼마나 수행했는지를 영상 예측으로 학습시키는 방식임. 사전학습 때 box와 경로를 각각 확률 0.3으로 빼서 지시 없이도 동작하게 하고, 후학습 때는 box 흔들기와 경로 점 줄이기로 VLM의 거친 지시에 대비함. 배포 시에는 VLM(System 2)이 subtask, box, 경로를 내고 Steer-S1(System 1)이 행동을 만들며, VLM은 새 관측을 보고 지시를 갱신함.

**결과**

- 사전학습 데이터를 750시간에서 6,500시간으로 늘리면, randomized RoboTwin 2.0(양팔 조작 시뮬레이션) 과제 8개의 성공률이 Steer-S1은 25%에서 80%로 오르고 지시 없이 사전학습한 vanilla WAM은 28%에서 39%로 오름. 단, Steer-S1 쪽만 평가 때 Gemini 4 Argon의 지시를 받음.
- RoboTwin 2.0 과제 50개의 무작위 장면(C2R) 성공률이 Steer-S1 단독 55.6%에서 VLM 지시를 더하면 69.4%로 오름. 가장 강한 baseline UniWAM은 67.56%임. 깨끗한 장면에서는 단독 90.4%로 지시 유무 차이가 작음.
- RoboDojo 10개 과제에서 같은 VLM이 직접 조종할 때와 비교함. 성공률이 GPT-6 Astra는 26%에서 42%로, GPT-6.1 Terra는 0%에서 34%로 오름. episode당 VLM token은 96% 넘게 줄고, 시간은 Astra 179분에서 18.7분, Terra 118분에서 5.3분으로 줄어듦.
- 실로봇 플랫폼 XTrainer2에서 과제 8개를 과제당 20회 이상 평가함. 단독 조작 4개 모두에서 π0.5와 OpenWAM-α보다 높았음. VLM 지시를 받는 Tic-Tac-Toe 85%, 시연 보고 배치 따라하기 100%와 90%이고, 두 baseline(π0.5, OpenWAM-α)은 Tic-Tac-Toe 0%, 배치 따라하기 두 과제에서 각각 25% 이하와 5% 이하임.

**한계**

실로봇 추론·in-context learning 과제의 baseline은 VLM 없이 단독으로 평가되어, 비교 차이의 상당 부분은 VLM을 붙였는지에서 옴. 데이터 규모 실험도 Steer-S1만 평가 때 지시를 받으므로 사전학습 방식의 효과만 따로 떼어 보인 것은 아님. 저자는 사전학습 데이터에 드문 동작은 지시가 정확해도 실패하고, VLM 호출 약 4초 대 action chunk 약 150ms의 지연 차이가 있다고 밝힘.

**누리랩 연구와의 연결**

- VLM 계획기와 WAM 실행기 사이의 인터페이스를 box와 2D 경로로 정한 사례임. VLA 계층 구조나 test-time에 VLM이 지시를 고쳐 주는 recovery 연구에서 실행기 baseline으로 쓸 수 있음.
- GPM처럼 남은 경로를 미래 영상에 그려 넣는 방식은 world model 예측과 실제 진행을 비교하는 failure detection 신호로 바꿔 볼 여지가 있음.

*대표 그림: 논문 Figure 1로, 대부분은 측정 결과가 아니라 방법 구조를 그린 그림임. 가운데는 VLM이 tic-tac-toe에서 subtask, box, 경로를 주면 Steer-S1이 미래 관측과 행동을 내는 흐름이고, 오른쪽에는 radar plot과 direct VLM 대비 token(20.2M 대 0.69M)·시간(118분 대 5.3분) 막대가 있음.*

---

### 7. Aion: Unified 4D Reconstruction, Tracking, and Forecasting in Continuous Time (80점)

[arXiv](https://arxiv.org/abs/2612.15409) · [PDF](https://arxiv.org/pdf/2612.15409) · [alphaXiv](https://www.alphaxiv.org/abs/2612.15409) · [프로젝트 페이지](https://aion-4d.github.io)

- **저자**: Samuel Li, Jiezhi Yang, Pujith Kachana, Zhengqing Wang, Saurabh Nair, Prajwal Chidananda, Yasutaka Furukawa, Matthew Brown
- **분야**: 3D Vision · robotics relevance 7/10 · 1차 스크리닝 82점
- **읽은 원문**: PDF 전문

> 타임스탬프가 붙은 RGB 영상을 연속 시간 4D 장면 표현 하나로 인코딩하고, 입력 프레임 시점과 그 사이, 마지막 프레임 이후를 같은 query로 디코딩함. 1.5초 뒤 3D 점 궤적 예측 오차를 가장 강한 baseline보다 평균 약 30% 낮춤.

**무슨 문제인가**

VGGT 같은 geometry foundation model(GFM)은 입력 프레임이 찍힌 순간의 형상과 카메라만 복원하고, 프레임 사이와 마지막 프레임 이후의 움직임은 다루지 않음. 점을 프레임 사이로 추적하는 D4RT, 4RC도 query를 입력 프레임 index에서만 받음. 또 LiDAR는 광선마다 다른 시각에 측정하므로, 기존 GFM은 이를 프레임 시각으로 맞춰 쓰는 과정에서 움직이는 물체의 depth가 어긋남. 그래서 실측 metric 데이터를 그대로 쓰지 못하고 합성 데이터와 정적 structure-from-motion에 기대게 됨.

**어떻게 푸나**

Aion은 초 단위 타임스탬프가 붙은 RGB 프레임들을 encoder에 한 번 넣어 전역 4D 장면 표현을 만듦. encoder는 프레임 attention과 전역 attention을 번갈아 쓰고, 전역 attention에 시간 RoPE를, 토큰에 절대 시각 embedding을 더함. query는 (u, v, t_src, t_tgt)이며, 시각 t_src에 픽셀 (u, v)에 보인 점이 시각 t_tgt에 어디 있는지를 묻는 형식임. 두 시각 모두 실수라서 t_src와 t_tgt가 같으면 depth, t_tgt를 바꿔 가면 3D 궤적, t_tgt가 마지막 입력 프레임 시각(0)보다 뒤이면 미래 예측이 됨. decoder는 query마다 독립적으로 cross-attention을 하고, 점의 XYZ(scale이 정해지지 않은 상대 좌표), 가시성, 카메라 상대 pose, 미래 변위를 MLP head로 출력함. 별도의 scale 토큰이 미터 단위 scale 하나를 예측하고, 학습은 LiDAR return, depth, 3D 궤적을 각자 측정된 시각에서 그대로 감독함(native-time supervision). 미래 2초까지의 예측 query는 학습의 마지막 40%에서만 넣음.

**결과**

- TAPVid-3D(실영상 3D 점 추적 benchmark)의 ADT, DriveTrack, Panoptic Studio 전체 길이 영상으로 3D 추적을 평가함. 평균 3D-AJ(3D average Jaccard)가 가장 강한 baseline인 CoTracker3 + VGGT-Ω의 14.4에서 26.3으로 오름. 정렬 없는 metric 조건에서는 baseline 최고 4.6 대비 20.8임.
- TAPVid-3D에서 만든 1.5초 미래 예측 평가에서 Panoptic Studio ADE(예측 궤적의 평균 위치 오차)가 34.5cm로, 가장 좋은 baseline인 video 생성 후 추적의 78.9cm보다 낮음. 세 subset 평균으로 ADE는 32%, FDE(마지막 시점 위치 오차)는 29% 낮음.
- 같은 학습 조건의 ablation에서 프레임 index 대신 실제 타임스탬프와 LiDAR 측정 시각을 쓰면 aligned 3D-AJ가 6.4에서 20.0으로 오르고 AbsRel이 0.176에서 0.077로 내림.
- 1,149~4,325 프레임 길이의 PointOdyssey(합성 장기 점 추적 benchmark) 영상에서 약 9프레임에 1개만 인코딩하고도 3D-AJ 5.8로 CoTracker3 + VGGT-Ω의 5.1보다 높고, 처리 속도는 13.3 FPS 대 7.9 FPS임.

**한계**

예측은 결정적이라서 사람의 의도처럼 관측되지 않는 요인이 있으면 평균 궤적으로 수렴한다고 저자가 밝힘. native-time 학습은 정확한 타임스탬프와 센서 calibration을 전제로 하고, 긴 영상은 더 성기게 샘플링되어 빠른 움직임 복원이 어려워짐. 로봇 policy 학습이나 실로봇 실험은 없고 128개 H100으로 학습해 재현 비용이 큼.

**누리랩 연구와의 연결**

- 관측한 점의 metric 3D 궤적을 미래 1.5초까지 예측하는 4D 표현이므로, manipulation에서 물체 움직임을 예측하는 world model이나 Track2Act 류 점 궤적 기반 policy의 입력으로 비교해 볼 수 있음.
- 비동기 센서를 측정 시각 그대로 감독하는 방식은 object-centric 4D 표현이나 3DGS를 실로봇 다중 센서 데이터로 학습할 때 참고가 됨.

*대표 그림: 실제 영상 세 개(스케이트보드, 난간을 넘는 사람, 회전교차로의 차)의 정성 결과 그림임. 왼쪽부터 입력 프레임, 2D 추적(파랑), 모델에 주지 않은 미래 프레임 위의 2D 예측(주황), 4D 복원 안의 3D 궤적과 예측이 놓임.*

---

### 8. Agentic Progress Estimation for Robotic Tasks (78점)

[arXiv](https://arxiv.org/abs/2612.13848) · [PDF](https://arxiv.org/pdf/2612.13848) · [alphaXiv](https://www.alphaxiv.org/abs/2612.13848) · [프로젝트 페이지](https://mlnha.github.io/agentic-progress-estimation/)

- **저자**: Minha Lee, Jonghoon Lee, Byungwoo Jeon, Seong Hyeon Park, Jinwoo Shin
- **분야**: Embodied AI · robotics relevance 10/10 · 1차 스크리닝 78점
- **읽은 원문**: PDF 전문

> 로봇 실행 중 진행도를 장면 전체를 한 번에 보고 판단하지 않고 그리퍼 움직임, 물체 상태, 실제 파지 여부를 따로 확인하는 VLM agent 3개로 추정하고, 실패 시점·종류·재시작 지점까지 함께 냄. 이 진단으로 복구 skill을 부르면 학습 없이 GR00T N1.5의 PnP 성공률이 24.3%에서 41.4%로 오름.

**무슨 문제인가**

VLA 같은 robot foundation model은 자기 행동이 의도한 효과를 냈는지 확인하지 않고 실행됨. 이를 보완하는 agentic harness는 외부 progress estimator로 실행을 지켜보다가 실패하면 개입함. 기존 estimator는 장면의 겉모습에서 진행도를 읽으므로, 빈 손으로 잡은 그리퍼가 목표 쪽으로 움직이면 진행도가 계속 오름. 또 진행도를 scalar 하나로만 내므로 harness가 언제, 왜 실패했고 어디서 다시 시작할지 알 수 없음.

**어떻게 푸나**

APE(Agentic Progress Estimation)는 학습 없이 기존 VLM(GPT-6.1 Sol)만 쓰는 agent 구성임. 입력은 과제 지시문과 고정 외부 카메라 2대, 손목 카메라 영상이고, robot action·proprioception·simulator state는 쓰지 않음. 실행 전에 과제를 subtask로 나누고, subtask마다 기대 물체 상태(시작, 옮기는 중, 목표 근처, 목표)와 그에 대응하는 진행도 구간을 정함. 실행 중에는 GCT(Gripper-Centric Tracking)가 그리퍼 움직임으로 연속 진행도를 내고, OCT(Object-Centric Tracking)가 첫 프레임과 현재 프레임을 비교해 물체 상태로 가능한 진행도 구간을 정함. Ego-Centric Verification은 필요할 때만 손목 영상으로 그리퍼가 물체를 실제로 쥐었는지 확인해 구간을 좁히고, GCT 값을 이 구간 안으로 잘라(clip) 최종 진행도로 씀. 출력은 subtask별 진행도와 실패 시점(When), 실패 종류(Why), 재시작 지점(Where)을 묶은 structured progress state임. 파지가 확인되지 않거나, 진행도가 급히 내려가거나, 손목 영상에서 손가락 사이에 물체 없이 간격이 좁혀지면 실패 경보를 냄.

**결과**

- RoboCasa365(시뮬레이션 주방 조작 과제 모음)의 PickPlaceCounterToCabinet(PnP) rollout 70개, 표시된 실패 153건에서 실패 진단 F1을 잼. 실패 종류(Why) F1이 71.1로 가장 강한 baseline인 LLM-as-judge의 42.6보다 높음. 실패 시점(When) F1은 82.6으로 VLA-Corrector의 77.4와 차이가 작음.
- 첫 경보에서 한 번 개입하고 개입 전까지의 rollout은 원래대로 똑같이 재현하는 조건에서 GR00T N1.5의 pick-and-place(PnP) 성공률이 24.3%에서 41.4%로 오름. 가장 강한 baseline CycleVLA의 증가는 5.7퍼센트포인트임. 복구는 미리 짜 둔 rule 기반 skill이 수행함.
- APE 진행도로 action chunk에 가중치를 준 offline RL(AWR: advantage-weighted regression)에서 시뮬레이션 PnP 성공률이 50.5%에서 69.0%로 오름. BC는 59.5%, 학습된 reward model Robometer 가중치는 63.5%임.
- 실제 Franka 로봇에서 물체 2개 pick-and-place를 물체당 30회 평가함. 평균 성공률이 base 25.0%, BC 26.7%, Robometer 23.3%, APE 40.0%임.

**한계**

실패 진단과 복구 실험은 시뮬레이션 과제 2개(PnP, ArrangeTea)에서 고정 policy seed로만 했고, 실로봇 실험은 offline RL의 pick-and-place 2개뿐임. 복구는 사람이 미리 짠 rule 기반 skill에 기대므로, skill이 없는 실패 종류에는 진단만 가능함. VLM 호출 지연과 비용, 다른 VLM에서의 성능은 본문에서 확인 불가함.

**누리랩 연구와의 연결**

- failure detection과 recovery 연구에서 실패를 감지만 하지 않고 종류와 재시작 지점까지 내는 비교 대상으로 쓸 수 있음. 물체 상태와 파지 여부를 따로 확인하는 구성은 학습 없이 재현하기 쉬움.
- 학습 없는 진행도 추정을 VLA offline RL의 가중치 신호로 쓴 사례로, test-time 개입과 policy 개선을 같은 신호로 묶는 실험의 출발점이 됨.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림으로, 시뮬레이션 pick-and-place 한 시점에서 세 agent가 진행도를 내는 과정을 보여 줌. GCT가 70%를 내고, OCT가 CHANGING 상태로 [46, 69]% 구간을 정하고, 손목 영상의 HOLDING 확인으로 구간이 유지되어 최종 69%로 잘림.*

---

### 9. Lend Me Your Hands: Exploring Egocentric-Only Pretraining of World Action Models (78점)

[arXiv](https://arxiv.org/abs/2612.15069) · [PDF](https://arxiv.org/pdf/2612.15069) · [alphaXiv](https://www.alphaxiv.org/abs/2612.15069)

- **저자**: Kaiwen Song, Tenghui Wang, Kerui Ren, Yuping He, Jinkai Cui, Haoyu Guo, Chunhua Shen, Tao Lu 외 3명
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 76점
- **읽은 원문**: PDF 전문

> 로봇 데이터 없이 사람 egocentric 영상만으로 world action model을 사전학습할 때 어떤 설계가 이득을 만드는지 하나씩 바꿔 가며 비교함. 정한 방식으로 17.5k시간을 사전학습하면 로봇 데이터 8.3k시간 사전학습이 주는 성능 향상의 약 90%를 얻음.

**무슨 문제인가**

사람 egocentric 영상은 빠르게 늘고 있지만 로봇 학습에 얼마나 쓸모 있는지는 정리되지 않았음. 기존 연구는 egocentric 사전학습이 policy에 도움이 되고 규모가 클수록 이득이 커진다는 것을 보였음. 하지만 연구마다 사람 행동 표현, 쓰는 영상, 사람 손 모습 처리 방식이 다르고, 일부는 사전학습에 로봇 데이터를 섞었음. 그래서 어떤 설계가 이득을 만드는지, 로봇 데이터와 비교해 가치가 얼마인지 따로 떼어 보기 어려웠음.

**어떻게 푸나**

저자는 world action model(WAM: 미래 영상과 행동을 함께 예측하는 policy)의 구조와 로봇 post-training 절차를 고정하고 사전학습 설계만 하나씩 바꿈. 모델은 Wan2.2-TI2V-5B에서 시작한 video expert, action chunk를 내는 action expert, 고정된 RynnBrain(기존 embodied 이해 모델) understanding expert가 attention을 공유하는 구조임. 입력은 현재 관측과 지시문이고, 출력은 미래 8 frame과 32 step action chunk이며, 추론 때는 미래 영상을 만들지 않음. 사람과 로봇은 팔당 40차원(관절 7, end effector 9, gripper 1, 예비 23)인 80차원 행동 공간을 공유하고, 사람 손은 손가락 끝 거리로 개폐를 정한 가상 gripper로 바꿈. 비교한 설계는 행동의 기준 좌표계, 사람 팔 관절 감독, 영상만으로 하는 사전학습, 손을 로봇 팔로 바꿔 그린 영상, 카메라 움직임 조건화(PRoPE)임. 각 설계는 사전학습 뒤 깨끗한 로봇 시연으로 post-training하고, 학습 때 없던 교란 조건의 성공률로 비교함.

**결과**

- LIBERO-Plus는 7가지 교란 축의 10,030개 과제로 out-of-domain 강건성을 재는 시뮬레이션 benchmark임. 90k step 사전학습 뒤 성공률은 scratch 70.83%, egocentric 80.99%, 로봇 81.64%임. RoboTwin C2R(깨끗한 장면에서 학습하고 무작위 장면에서 평가하는 양팔 조작 시뮬레이션)에서는 24.08%, 47.86%, 52.80%임. 로봇 사전학습이 주는 향상의 각각 94%, 83%에 해당함.
- 영상 예측만으로 video expert를 사전학습하면 LIBERO-Plus 성공률이 10k, 20k, 30k step에서 70.42%, 69.86%, 68.03%로 scratch(70.83%)보다 낮음. 같은 영상에 행동 감독을 더한 사전학습은 75.93%, 77.04%, 77.61%로 오름.
- 행동을 각 시점의 카메라 좌표계로 표현하면 LIBERO-Plus 성공률이 scratch보다 5.10퍼센트포인트 오름. 현재 wrist 기준 좌표계는 3.41, chunk 첫 시점 카메라 기준은 2.11퍼센트포인트 오름.
- 머리 움직임이 큰 전체 corpus로 사전학습할 때 PRoPE가 없으면 카메라 교란 조건 성공률이 56.04%로 scratch(68.23%)보다 낮음. PRoPE를 쓰면 66.23%로 오르고, 전체 성공률은 72.32%에서 75.37%로 오름.

**한계**

정량 비교는 모두 시뮬레이션 benchmark이며, 부록에 있다는 실로봇 실험 결과는 본문에서 확인 불가함. LIBERO-Plus의 94%는 egocentric 쪽 post-training에만 주 카메라를 15% 확률로 가린 결과이고, 두 쪽에 모두 적용하면 86%로 내려감. 사람 손을 parallel gripper로 바꾸므로 손가락 동작은 버려지고, 코드와 데이터 공개는 저자의 주장이며 주소는 본문에서 확인 불가함.

**누리랩 연구와의 연결**

- world model 기반 VLA를 사람 시연으로 사전학습할 때 쓸 수 있는 구체적 설정을 줌: 각 시점 카메라 좌표계로 행동을 표현하고 머리 카메라 움직임은 PRoPE로 조건화함.
- 영상 예측만으로는 scratch보다 나아지지 않았다는 결과는, world model을 manipulation policy 사전학습에 쓸 때 행동 감독을 함께 둬야 한다는 실험 근거가 됨.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림으로, (a) 세 expert가 attention을 공유하는 world action model과 (b) 사람·로봇 공용 행동 공간을 그림. (c)는 egocentric 사전학습 뒤 LIBERO와 RoboTwin에서 post-training해 out-of-domain 성공률을 재는 절차를 그림.*

---

### 10. Steering Frozen Vision-Language-Action Policies via Training-Free Instruction Write-Back (76점)

[arXiv](https://arxiv.org/abs/2612.14234) · [PDF](https://arxiv.org/pdf/2612.14234) · [alphaXiv](https://www.alphaxiv.org/abs/2612.14234) · [프로젝트 페이지](https://vanlinlin.github.io/instruction-writeback/)

- **저자**: Yu-Fan Lin, Chih-Chung Hsu, Xin Li, Ming-Ching Chang
- **분야**: VLA · robotics relevance 10/10 · 1차 스크리닝 84점
- **읽은 원문**: PDF 전문

> 고정된 π0.5가 지시문을 이미지 key/value에 약하게만 담는다는 점을 찾고, 그 차이를 일정 크기로 키워 다시 써 넣는 학습 없는 방법을 제안함. 색만 다른 머그 두 개 중 지시한 머그를 집는 비율이 50.8%에서 94.2%로 오름.

**무슨 문제인가**

VLA는 학습한 장면에서는 지시를 잘 따르지만, 익숙한 장면에 새 지시를 주면 학습 때 선호하던 쪽으로 움직이는 경향이 있음. 색만 다른 머그 두 개가 놓인 장면에서 π0.5의 첫 action chunk는 240개 시작 상태 모두에서 지시한 머그 쪽으로 향함. 그런데 closed loop로 실행하면 절반만 지시한 머그를 집고, 실패한 episode는 모두 같은 머그를 집은 경우임. 기존 해결책은 policy나 보조 branch를 fine-tuning하거나, 물체 mask와 경쟁 prompt를 요구하거나, 두 번 rollout한 출력 action을 외삽하는 방식임.

**어떻게 푸나**

저자들은 먼저 지시문 정보가 text token, image token, action expert가 읽는 key/value(K/V), 첫 action chunk, closed loop 중 어디서 사라지는지를 linear probe와 개입 실험으로 추적함. image K/V에 지시 차이가 남는 모델을 Type A(instruction-infused), 남지 않는 모델을 Type B(text-confined)로 나눔. π0.5는 Type A이며, image K/V의 지시 차이를 4배로 키우면 120 episode 중 93.3%에서 집는 머그가 바뀜. 제안 방법 WriteBack(지시 정보를 image K/V에 다시 써 넣는 방법)은 매 호출마다 같은 관측에 대해 원래 지시문과 중립 prompt(예: "put the mug on the plate")로 VLM prefix를 두 번 계산함. 두 결과의 image token K/V 차이를 층별 RMS 중앙값 기준으로 고정 크기(r=0.45)가 되게 키워 중립 prompt 쪽 image K/V에 더함. text K/V는 중립 prompt 그대로 두므로 지시 정보는 이 쓰기로만 들어가고, 고정된 action expert가 편집된 cache를 읽어 action을 만듦.

**결과**

- 처음 쓰는 held-out 시작 상태(색 장면 120 episode)에서 지시한 머그를 집는 비율이 50.8%에서 94.2%로 오름. 다른 머그를 집은 경우는 0건이고 실패 7건은 모두 아무것도 집지 않은 경우임. 같은 크기의 random 방향과 중립 prompt만 쓰는 대조군은 50.0%에 머묾.
- 같은 시작 상태와 noise로 맞춘 비교에서 WriteBack의 지시 물체 선택률은 91.7%임. 튜닝한 action-space classifier-free guidance(다른 지시문을 negative로 씀)는 74.2%임. 개발용 시작 상태에서 튜닝한 PSG(출력 velocity를 명사 mask로 유도하는 기존 방법)도 74.2%임. 차이는 17.5퍼센트포인트임.
- LIBERO-CF(LIBERO 장면에 학습하지 않은 지시를 주는 benchmark, 40개 과제)에서 r을 다시 튜닝하지 않고 세 suite(Spatial, Object, OOD) 평균 성공률이 11.4%에서 22.8%로 오름. OOD suite에서는 6.3%에서 22.1%로 오름.
- 원래 LIBERO 네 suite 평균 성공률은 96.65%에서 92.60%로 4.05퍼센트포인트 내림. 장기 과제인 LIBERO-10에서는 92.40%에서 83.40%로 내림. 한 episode 실행 시간 중앙값은 4.6초에서 7.8초로 늘어남.

**한계**

모든 실험이 LIBERO 시뮬레이션이고 실로봇 실험은 없음. 효과가 뚜렷한 모델은 π0.5뿐이고 AlphaBrain은 10퍼센트포인트 개선에 그치며, OpenVLA-OFT, VLM을 고정한 π0, UD-VLA, GR00T N1.7에서는 효과가 없음. 중립 prompt는 지시문마다 손으로 쓰거나 규칙으로 만들고, 같은 조건 반복 실행 간 차이가 최대 5.8퍼센트포인트임.

**누리랩 연구와의 연결**

- 지시가 첫 action에는 반영되지만 closed loop에서 학습 prior로 돌아가는 현상을 층별 probe와 K/V 개입으로 나눠 보인 사례임. VLA failure diagnosis와 counterfactual instruction 실험 설계에 그대로 쓸 수 있는 측정 절차임.
- 가중치를 바꾸지 않고 매 호출마다 내부 K/V를 고치는 test-time 개입이므로, 우리 VLA의 test-time optimization이나 실패 시 recovery 신호를 어디에 넣을지 정할 때 비교 대상이 됨.

*대표 그림: 왼쪽 열은 "put the red mug on the plate" 지시에서 개입 없는 π0.5가 흰 머그를 집는 장면(위)과 WriteBack(r=0.45)이 빨간 머그를 집는 장면(아래)임. 오른쪽 열은 첫 시점 image patch별 key 차이 크기 지도이며, WriteBack 쪽에서만 빨간 머그 주변이 밝게 칠해짐.*

---

### 11. PAD-WAM: Predict As Needed in World Action Model (76점)

[arXiv](https://arxiv.org/abs/2612.14844) · [PDF](https://arxiv.org/pdf/2612.14844) · [alphaXiv](https://www.alphaxiv.org/abs/2612.14844)

- **저자**: Jun Sun, Hao Guo, Wanjun Cao, Jiaao Li, Yunfeng Wu, Ning Liu, Liang Dong, Liwei Xu 외 3명
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> world action model이 action chunk마다 미래 영상을 만들지 말지를 RL로 학습한 Gate가 먼저 고르게 함. LIBERO-Plus 성공률을 항상 예측하는 Fast-WAM-IDM의 68.4%에서 73.7%로 올리면서 chunk당 지연을 646.76ms에서 480.71ms로 줄임.

**무슨 문제인가**

world action model(WAM)은 미래 영상을 먼저 생성하고 그 영상을 조건으로 행동을 만듦. 미래 영상 생성은 반복 denoising이 필요해서 closed-loop 제어에서 계산 부담이 큼. 또 시각 조건이 바뀌면 예측 영상이 틀릴 수 있고, 틀린 예측이 행동을 잘못 이끔. 반대로 예측을 아예 빼면 현재 관측만으로 부족한 상태에서 성공률이 낮아짐. 그래서 상태마다 예측을 쓸지 말지를 정해야 하는데, 기존 적응형 방법은 annotation이나 단계 라벨처럼 미리 정한 신호에 기대었음.

**어떻게 푸나**

PAD(Predict As Needed)는 Fast-WAM-IDM을 고정한 채 두 branch를 둠. Fast-WAM-IDM은 video DiT가 미래 영상을 만들고 action DiT가 그 K/V를 참조해 행동을 만드는 WAM임. predictive branch는 고정 가중치 그대로 미래 영상을 만든 뒤 행동 32개로 된 action chunk를 생성함. direct branch는 현재 프레임만 한 번 통과시키고, video DiT와 action DiT에 붙인 LoRA adapter로 미래 없이 행동을 생성함. Gate는 현재 프레임의 video DiT K/V, 지시문 embedding, 고유수용 상태와 최근 4개 chunk의 상태를 입력받아 어느 branch를 쓸지 확률로 고름. 이 선택은 미래나 행동 denoising 전에 일어나므로 고르지 않은 branch의 계산은 하지 않음. Gate와 direct adapter는 두 branch를 섞어 실행한 rollout의 공통 return으로 PPO 학습하고, direct chunk에는 같은 상태에서 predictive branch가 낸 행동을 distillation 목표로 씀. 과제별 예측 비율 목표는 시연 궤적의 waypoint(시연에서 waypoint를 뽑는 AWE와 DBSCAN 군집)로 정하고, 이 목표에서 벗어나면 branch 비용을 reward에서 조정함.

**결과**

- LIBERO-Plus(카메라·조명·배경·언어·초기 상태 등 7종 교란을 건 LIBERO 평가 모음) 평균 성공률이 PAD 73.7%, Fast-WAM-IDM 68.4%, 예측을 안 하는 Fast-WAM 49.1%임. 실행한 chunk 중 58.9%에서만 예측을 호출함.
- 같은 행동 policy를 고정하고 Gate만 바꾼 비교에서, 예측 비율을 맞춘 무작위 routing은 69.7%, 시연 기하 라벨로 지도학습한 Gate는 70.5%임. direct branch만 RL로 학습하면 57.3%임.
- RTX 4090, BF16, 컴파일 없는 조건에서 chunk당 지연이 PAD 480.71ms, Fast-WAM-IDM 646.76ms임. Fast-WAM은 320.44ms임. 원래 분포인 LIBERO 성공률은 98.2%로 Fast-WAM-IDM의 98.0%와 비슷함.
- Franka 실로봇 과제 2개(시험관 연속 삽입, 잠금 해제 후 서랍 조작)를 원래·배경 변경·조명 변경 3조건, 방법당 90회로 평가함. 평균 성공률이 PAD 46.7%, Fast-WAM-IDM 14.4%, Fast-WAM 6.7%임.

**한계**

예측 branch는 고정이라 예측 품질 자체는 나아지지 않고, 실험은 Fast-WAM 계열 백본 하나에서만 함. 시뮬레이션 학습은 suite별로 따로 하고 실로봇은 과제 2개, 조건당 15회임. 지연 측정은 컴파일 없는 단일 GPU 조건이며, 코드 공개 여부는 본문에서 확인 불가함.

**누리랩 연구와의 연결**

- world model 예측을 언제 호출할지 상태별로 고르는 문제를 RL로 푼 사례임. test-time 계산 배분과 world model 기반 VLA 연구에서 비교 대상으로 쓸 수 있음.
- 예측 영상이 틀린 상황(잡지 않은 물체를 잡은 것으로 예측)을 정성적으로 보인 부분은 world model 예측 오류 탐지와 failure detection 연구로 이어짐.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 위쪽은 Gate가 현재 상태 특징으로 고정 백본의 predictive 경로와 LoRA를 붙인 direct 경로 중 하나를 고르는 흐름이고, 아래쪽은 과제별 예측 비율 사전 계산과 predictive teacher를 쓰는 학습 단계를 보여 줌.*

---

### 12. Hybrid Episodic-Recurrent Memory-Augmented Vision-Language-Action Models for Long-Horizon Manipulation (72점)

[arXiv](https://arxiv.org/abs/2612.14495) · [PDF](https://arxiv.org/pdf/2612.14495) · [alphaXiv](https://www.alphaxiv.org/abs/2612.14495)

- **저자**: Jiacong Zhou, Jiaxu Miao, Yourun Lin, Tian Xu, Xiaoxing You, Jun Yu
- **분야**: VLA · robotics relevance 10/10 · 1차 스크리닝 76점
- **읽은 원문**: PDF 전문

> VLA backbone 안에 작업 진행 상황을 요약하는 recurrent state와, 지난 카메라 view를 그대로 저장해 두고 결정할 때 골라 읽는 episodic memory를 함께 넣음. 기억이 필요한 조작 과제 9개(RMBench)의 평균 성공률을 가장 강한 기존 방법의 67.8%에서 83.6%로 올림.

**무슨 문제인가**

긴 조작 과제에서는 지금 화면에 없는 물체 위치나 버튼을 몇 번 눌렀는지 같은 과거 정보가 행동을 정함. 최근 몇 frame만 보는 방법은 오래된 정보를 잃고, recurrent state로 압축하는 방법은 먼 과거의 세부 내용이 점점 지워짐. keyframe을 골라 저장하는 방법은 저장할 때 무엇을 남길지 정해야 하지만, 어떤 과거 장면이 필요한지는 나중에 결정할 때에야 드러남. 그래서 진행 상황 추적과 세부 장면 보존을 한 policy가 동시에 하기 어려웠음.

**어떻게 푸나**

HERM-VLA(Hybrid Episodic-Recurrent Memory VLA)는 언어 지시와 여러 카메라의 현재·과거 frame을 받아 action chunk를 출력함. Recurrent Working Memory는 64개 slot으로 된 latent state이며, backbone 입력 맨 앞에 memory token으로 붙음. 입력 끝에 붙인 학습 가능한 write query가 현재 결정의 전체 문맥을 읽고, slot별 gate가 그 출력을 state에 얼마나 반영할지 정함. Episodic Evidence Memory는 매 결정마다 backbone이 계산한 각 카메라 view의 visual key-value를 view 하나당 entry 하나로 저장하며, key 평균을 그 entry의 descriptor로 둠. 32층 backbone 중 4층마다 하나씩 8개 층의 self-attention을 바꿔, 각 query가 descriptor와의 내적으로 상위 4개 entry를 고른 뒤 현재 token과 함께 attention함. 이렇게 하면 기록이 길어져도 query 하나가 보는 과거 token 수는 일정함. 학습은 action L1 loss만 쓰고, 일정 길이 구간 단위로 잘라 recurrent state로 gradient를 흘림(truncated BPTT).

**결과**

- RMBench(ALOHA-AgileX 시뮬레이션에서 과거 기억이 필요한 조작 과제 9개)의 평균 성공률이 83.6%임. 가장 강한 baseline EventVLA는 67.8%, Mem-0는 42.0%임. 여러 단계 정보를 모아야 하는 Press Button은 EventVLA의 3%에서 80%로, Battery Try는 35%에서 76%로 오름.
- 같은 RMBench에서 구성요소를 빼 봄. 과거 frame 입력만 있을 때 52.2%, recurrent memory만 더하면 64.0%, episodic memory만 더하면 76.0%, 둘 다 넣으면 83.6%임. 상위 4개 선택을 무작위 선택으로 바꾸면 60.9%로 내림.
- RoboCasa365(부엌 조작 과제 365개 모음)에서 GR00T N1.5 위에 붙였을 때 학습에 본 복합 과제(Composite Seen) 성공률이 14.8%에서 31.5%로, 처음 보는 복합 과제(Composite Unseen)가 2.7%에서 9.5%로 오름.
- 실제 Piper 로봇팔에서 컵으로 덮인 블록 중 지시한 색 블록을 찾아 상자에 넣는 과제 하나를 12회 시험함. memory 없는 같은 backbone은 3/12, HERM-VLA는 12/12 성공함.

**한계**

episodic memory는 매 결정마다 모든 view를 저장하므로 저장량이 기록 길이에 따라 계속 늘어나며, 저자도 이를 한계로 적음. 실로봇 실험은 과제 하나 12회뿐이고, 본문에서 코드 공개 여부는 확인 불가함. RoboCasa365에서는 memory 없는 GR00T N1.5와만 비교해 다른 memory VLA 대비 효과는 보이지 않음.

**누리랩 연구와의 연결**

- robot memory 연구에서 기억을 진행 상황 요약과 원본 장면 저장으로 나누고, 결정 시점에 attention 안에서 장면을 고르는 구조를 비교 대상으로 쓸 수 있음.
- 지연 측정에서 과거 view가 30개에서 87개로 늘어도 결정당 지연이 약 100~103 ms로 유지됨. memory 크기와 추론 비용을 함께 보고하는 실험 설계의 예로 참고할 만함.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 위쪽은 memory token과 write query 출력이 gate를 거쳐 다음 state가 되는 흐름이고, 아래쪽은 view별 visual KV를 저장한 뒤 Top-K routing으로 골라 현재 token과 함께 attention하는 흐름임.*

---

### 13. SpatialRT: Over 200x Acceleration for Photorealistic Embodied Simulation (72점)

[arXiv](https://arxiv.org/abs/2612.14607) · [PDF](https://arxiv.org/pdf/2612.14607) · [alphaXiv](https://www.alphaxiv.org/abs/2612.14607) (요약 있음) · [코드](https://github.com/xkqin/SpatialRT)

- **저자**: Xukun Qin, Pingrui Zhang, Haotian Wang, Xianqiang Gao, Zhongrui You, Junli Liu, Delin Qu, Jiacheng Bao 외 4명
- **분야**: Embodied AI · robotics relevance 9/10 · 1차 스크리닝 74점
- **읽은 원문**: PDF 전문

> 로봇 시뮬레이션에서 움직이지 않는 배경을 GPU에 한 번만 구워 두고 움직이는 로봇만 CUDA로 그려 합성하는 렌더러를 만듦. RTX 4090 한 장에서 11-link 로봇 8,192개 환경을 405,913 FPS로 렌더링해 같은 GPU의 Isaac Sim 4,847 FPS보다 83.7배 빠름(장면 조건은 다름).

**무슨 문제인가**

online RL이나 DAgger처럼 policy가 직접 움직이며 배우는 방식에서는 카메라 위치가 policy 행동에 따라 바뀌므로 관측 영상을 미리 만들어 둘 수 없음. GPU physics만 쓰면 한 GPU에서 수만 개 환경을 돌릴 수 있지만, 사실적인 카메라를 켜면 환경마다 graphics context와 render target이 필요해 동시 환경 수가 크게 줄어듦. 저자는 이 렌더링 비용이 embodied 학습의 wall-clock 시간을 정하는 주된 병목이라고 봄. GPU 그래픽 출력이 없는 데이터센터 GPU에서는 Isaac Sim의 RTX 렌더링 파이프라인(Hydra RTX)이 아예 돌지 않는 경우도 있음.

**어떻게 푸나**

SpatialRT는 physics 엔진과 렌더링을 분리하고, physics 엔진에서는 로봇 link와 물체의 pose tensor(환경 수 × link 수 × 7)만 받음. 학습 전에 정적 장면을 2~6초 동안 구워 scene cache를 만듦. cache는 공간 격자 위의 360도 RGB·radial depth probe와 충돌 검사용 ESDF(Euclidean signed distance field)로 이루어지고, GPU당 하나를 모든 환경이 읽기 전용으로 공유함. 매 step마다 각 픽셀은 가까운 probe 3개에서 시점 이동을 반영한 배경 색과 깊이를 계산함. 같은 픽셀에서 움직이는 로봇·물체를 rasterize한 결과와 깊이를 비교해 더 가까운 쪽을 고르고, 접촉 그림자를 더함. 이 과정은 그래픽 API 없이 CUDA kernel 4개 안에서 돌고 출력은 FP16 RGB-D tensor임. 학습한 policy는 SpatialRT를 끈 상태의 Unreal Engine 5.8.2 화면과 physics에서 그대로 평가함. 저자는 함께 SpatialWorld라는 UE5 도시 환경도 공개함. 이 환경에는 들어갈 수 있는 2층 실내 공간 17,288개와 자동문 50,202개가 있음.

**결과**

- 한 GPU 렌더링 처리량: RTX 4090에서 11-link 로봇이 있는 128×128 환경 8,192개를 405,913 FPS로 렌더링함. 같은 GPU의 MP3D 실내 장면에서 Isaac Sim은 4,847 FPS, MuJoCo는 2,181 FPS, UE 5.8.2는 408 FPS임. 제목의 1,007,072 FPS는 로봇 없는 80×80 정적 장면 65,535개 기준임.
- 72개 건물 R2R-CE(연속 공간 언어 지시 실내 내비게이션) DAgger 학습 시간이 Habitat-Sim의 48.0시간에서 69.7분으로 줄어듦(41.3배). Val-Unseen 성능은 SPL(경로 길이로 가중한 성공률) 0.222 대 0.220, 성공률 23.9% 대 24.0%로 거의 같음. 비교 쪽은 4 GPU, SpatialRT 쪽은 A800 8장임.
- 1.10B OpenFlyV2 비행 VLA를 SpatialRT에서 flow 기반 policy용 online RL인 Flow-GRPO로 10.8분 학습함. 원래 UE 5.8.2 환경의 unseen 과제 25개의 도착률이 68.0%에서 80.0%로 오르고 충돌률은 4.0%에서 0.0%로 내림.
- SpatialRT와 원래 UE 5.8.2 렌더링의 일치도: 보지 않은 문 근처 시점 영상의 PSNR이 38.23 dB임. 실내 2cm 기준 충돌 판정 일치율은 99.69%임. Panda 파지 정책은 원래 UE5에서 성공률 75.0%를 보임.

**한계**

비교마다 장면, 해상도, GPU 수가 달라 속도 향상 중 공유 scene cache의 몫을 떼어 본 ablation이 없음. 배경 조명과 형상을 미리 굽기 때문에 배경이 바뀌는 상황, 천·유체 변형, 정밀한 반사광은 다루지 않는다고 저자가 밝힘. 모든 평가는 시뮬레이션 안에서 이루어졌고 실로봇 실험은 없으며, 원래 UE5 평가도 과제당 16~100개 episode 규모임.

**누리랩 연구와의 연결**

- 사실적인 RGB-D 관측이 필요한 manipulation·navigation RL이나 VLA online post-training을 할 때 렌더링 비용을 줄이는 도구로 쓸 수 있음. 코드 저장소 주소가 원문에 있음.
- 정적 배경 cache와 동적 물체를 깊이로 합성하는 구조는 object-centric 3D 표현과 비슷해, 3DGS 기반 시뮬레이터와 속도·깊이 정확도를 비교할 기준이 됨.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 정적 장면을 GPU당 하나의 cache로 굽고, physics가 넘긴 로봇 pose로 그린 동적 물체와 깊이 최솟값으로 합쳐 RGB-D를 policy에 주는 흐름을 보여 줌. 오른쪽에는 학습한 weight를 고정해 UE5에 그대로 옮기는 경로가 있음.*

---

### 14. Loss Goes Down, the Robot Picks the Wrong Bowl: Embodied Priors Make Coding Agents Lifelong Robot Learners (70점)

[arXiv](https://arxiv.org/abs/2612.14682) · [PDF](https://arxiv.org/pdf/2612.14682) · [alphaXiv](https://www.alphaxiv.org/abs/2612.14682)

- **저자**: Zirui Li, Zhiqi Mao, Kuiyu Chen, Zhi Hou, Yangang Ren, Dongming Wu, Qihang Huang, Ziwei Liu 외 1명
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 78점
- **학회**: ICRA·IROS·RA-L 계열 양식 (추정) · 근거: IEEE 2단 양식, 7쪽
- **읽은 원문**: PDF 전문

> VLA policy의 continual learning을 맡은 coding agent에게 loss 대신 조작 phase·counterfactual probe·paired 검증을 도구로 줘서, 무엇을 잊었는지 찾고 고치게 함. π0.5의 LIBERO-Spatial 네 번째 과제를 46/50 성공시키면서, 미리 고른 예전 episode 68개 중 53개를 유지함.

**무슨 문제인가**

VLA policy가 새 과제를 배우면 예전 과제 행동이 사라지는데, 이 손실은 training loss나 평균 성공률에 잘 드러나지 않음. 최근에는 coding agent가 training telemetry(loss, gradient 통계, 소수 상태의 성공 수)를 읽고 학습 코드를 고치는 방식이 나왔음. 저자들이 이런 agent에 continual learning을 맡기자, loss는 내려가지만 로봇은 지시와 다른 bowl을 집었음. 무엇을 잊으면 안 되는지 판단하려면 agent가 무엇을 관측해야 하는지가 정해져 있지 않았음.

**어떻게 푸나**

저자들은 agent가 진단·수정·검증 program을 차례로 내는 순차 결정 문제로 continual learning을 정식화하고, agent의 관측 interface를 실험 변수로 둠. PACE(Prior-guided Agentic Continual Embodied learning)는 수정 수단과 계산 예산은 그대로 두고 관측만 세 가지 embodied prior 도구로 바꿈. 첫째, rollout을 approach·lift·transport·place 네 phase event로 나누고 처음 실패한 phase를 찾음. 둘째, instruction swap, layout swap, 같은 simulator 상태에서 weight만 바꾸는 fork, action expert 일부 layer의 attention 출력 교체를 순서대로 돌려 한 요인만 바꾼 효과를 잼. 셋째, 같은 초기 상태·seed에서 얻은 gain과 loss를 세고, 같은 weight를 다시 평가해 얻은 noise 수준을 넘을 때만 후보를 채택함. Claude Opus 5.5 agent가 가설과 수정안을 쓰고 Codex agent가 구현하는 Diagnose–Update–Verify 반복으로 돌아감. 진단에서 나온 수정안은 phase-indexed replay로, 예전 과제 replay frame의 절반을 그 과제가 실패한 phase의 demonstration 구간에서 뽑음.

**결과**

- 실험은 π0.5(rank-64 adapter 학습)가 LIBERO-Spatial(같은 물체로 배치와 목표 bowl만 바꾼 시뮬레이션 조작 과제 모음) 과제 4개를 차례로 배우는 설정임. telemetry만 보는 agent가 고른 adapter channel은 random channel과 예전 episode 유지 수가 같았음(79/150 대 79/150).
- telemetry agent의 weight patch 4개는 모두 calibration loss를 0.1~1.7% 낮췄지만 새 과제 T4 성공은 모두 0/50이었음. 보호 강도를 조절한 설정 중 T4를 배운 것(27~39/50)은 예전 episode를 150개 중 최대 7개만 유지함.
- phase-indexed replay는 T4에서 46/50으로 표 안의 가장 높은 새 과제 점수를 냄. naive fine-tuning이 잊는 예전 episode 68개 중 53개를 유지함. 전체 200 episode 성공 수는 uniform replay와 비슷함(151 대 150).
- action expert layer의 attention 출력을 바꿔 넣는 probe(module substitution)에서 과제마다 잊는 phase가 달랐음. 보호해야 할 demonstration 구간은 T1은 approach, T2는 carry(잡은 채 옮기는 구간), T3는 grasp(잡는 순간 전후)였음. T4를 배운 policy는 지시된 bowl에 먼저 가는 비율이 100/100이었으나 layout swap 뒤 0/100이 되어, 지시 대신 위치를 따른 것으로 드러남.

**한계**

시뮬레이션의 LIBERO-Spatial 과제 4개, π0.5 하나, agent 조합 하나에서만 실험했고 실로봇 실험은 없음. 시작 policy가 풀던 91개 중 유지 수로는 phase-indexed replay가 63으로 uniform replay의 68보다 낮고, 53/68은 uniform replay가 푼 episode로 미리 고른 부분집합에서 잰 값임. 같은 weight를 다시 평가해도 예전 과제 결과 150개 중 24개가 바뀌어 차이 대부분이 noise 수준에 가까움.

**누리랩 연구와의 연결**

- phase 단위로 실패 위치를 찾고 instruction·layout counterfactual probe로 원인을 가르는 진단 절차임. failure detection/diagnosis와 counterfactual reasoning 연구에서 VLA 평가 도구로 쓸 수 있음.
- 지시를 따르는 듯 보이는 VLA 행동이 위치 습관일 수 있다는 진단 결과는, continual VLA adaptation이나 robot memory 실험에서 평균 성공률 외에 layout swap 검사를 넣어야 하는 근거가 됨.

*대표 그림: Fig. 2로, 왼쪽은 네 과제의 bowl 배치, 가운데는 phase structure·counterfactual probe·paired verification 세 도구와 Diagnose–Update–Verify 반복을 그린 방법 구조도임. 오른쪽 산점도는 T4 학습 후 새 과제 성공(/50)과 예전 과제 성공(/150)을 찍은 측정 결과이며, telemetry 전용 agent 점들은 아래쪽이나 왼쪽에 몰리고 PACE는 오른쪽 위에 있음.*

---

### 15. FAWN: Future-Aligned World-Model Navigation (64점)

[arXiv](https://arxiv.org/abs/2612.14854) · [PDF](https://arxiv.org/pdf/2612.14854) · [alphaXiv](https://www.alphaxiv.org/abs/2612.14854) · [프로젝트 페이지](https://rvp-group.github.io/fawn)

- **저자**: Shunmei Dong, Kristjan Jurij Tarantelli, Simone Ferrari, Giorgio Grisetti, Luca Di Giammarino
- **분야**: Navigation · robotics relevance 9/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> 이미지로 목표를 주는 navigation에서 world model이 예측한 미래 latent 상태 하나하나를 waypoint 하나로 바로 바꿔, 후보 궤적 평가 없이 경로를 냄. Habitat MP3D zero-shot 주행에서 0.2m 기준 성공률이 RAE-NWM의 19.33%에서 49.33%로 오름.

**무슨 문제인가**

image-goal navigation은 목표 위치를 찍은 RGB 사진 한 장만 보고 지도 없이 그 위치까지 가야 하는 과제임. 관측을 바로 행동으로 바꾸는 GNM·NoMaD 같은 reactive policy는 앞으로 장면이 어떻게 바뀔지 예측하지 않음. NWM·RAE-NWM 같은 navigation world model은 후보 궤적마다 미래 장면을 생성해 목표 사진과 비교하므로, 한 번 계획하는 데 수백 초가 걸림. WAM-Nav처럼 미래 장면과 행동을 함께 생성하는 diffusion 모델은 모델이 크고 학습 절차가 복잡함.

**어떻게 푸나**

FAWN(Future-Aligned World-Model Navigation)은 현재 프레임, 과거 프레임 3장, 목표 사진을 입력으로 받아 로봇 기준 좌표의 waypoint 8개를 출력함. 다섯 장의 사진은 공유 ResNet-18 encoder를 거쳐 512×7×7 feature map이 됨. causal attention으로 된 transition model이 행동 입력 없이 움직임 feature를 추정함. Transformer forward model은 이 feature로 다음 latent 상태를 예측하고, 이를 8번 자기회귀로 반복함. 예측된 latent 상태마다 spatial softmax로 채널별 2D keypoint를 뽑고, 시간 위치 encoding을 더해 공유 MLP로 그 시점의 waypoint 하나를 냄. 학습은 기록된 로봇 pose와의 waypoint L1 loss와, 실제 미래 프레임을 encoder에 넣은 값(stop-gradient)과의 latent L1 loss를 더해서 함. 주행 중에는 세 번째 waypoint까지 움직인 뒤 새 프레임으로 다시 예측함.

**결과**

- Habitat MP3D(Matterport3D 실내 장면 시뮬레이션) 150개 episode에서 학습 없이 closed-loop로 주행함. 1m 기준 성공률은 66.67%로 가장 강한 world model baseline RAE-NWM의 55.33%보다 높음. 0.2m 기준 성공률은 49.33%로 RAE-NWM과 NoMaD의 19.33%보다 높음.
- 같은 MP3D 실험에서 계획 한 번에 드는 시간은 15ms임. RAE-NWM은 125.175초, NWM-S는 30.158초, NoMaD는 0.028초임.
- world model을 빼고 같은 feature에서 waypoint 8개를 바로 예측하면 MP3D 0.2m 성공률이 49.33%에서 39.33%로 내림. latent loss만 빼면 40.67%임. 반면 실로봇 주행 기록 SACSoN·RECON에서 잰 오프라인 궤적 오차(ATE) 차이는 작음(SACSoN에서 FAWN 1.606, world model 제거 1.751).
- EgoWalk(사람이 걸으며 찍은 egocentric 궤적 데이터, 학습에 안 씀) 100개 구간에서 ATE는 3.111로 NWM-S의 3.210보다 조금 낮음. 평균 지연은 9.0ms로 RAE-NWM의 156.63초, NWM-S의 468.97초보다 짧음.

**한계**

closed-loop 평가는 시뮬레이션 150개 episode뿐이고 실로봇 실험은 없으며, 결과는 seed 하나(17)로 학습한 모델에서 나옴. NWM-S는 시간 문제로 후보를 32개로 줄인 가속 CEM(후보 궤적을 뽑아 고르는 최적화) 설정으로 돌렸고, WAM-Nav·SWAM은 구현이 공개되지 않아 비교에서 빠짐. 저자도 전역 경로 구조와 탐색을 다루지 않아 목표가 시야 밖이거나 급회전이 필요한 경우에 약하다고 적음.

**누리랩 연구와의 연결**

- world model을 후보 궤적 평가용이 아니라 policy 내부의 예측 표현으로 쓰는 설계임. test-time planning 비용을 없애는 대안으로 VLA나 navigation policy에 latent future prediction을 보조 loss로 붙이는 실험의 비교 대상이 됨.
- ablation에서 오프라인 궤적 오차는 비슷한데 closed-loop 성공률은 10퍼센트포인트 차이가 남. world model 평가를 오프라인 지표만으로 하면 안 된다는 근거로 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 위쪽은 위에서 내려다본 실내 3D 장면에 현재 관측, 목표 사진, 지나온 waypoint(보라), 예측 waypoint(주황), 다음 행동(초록)을 표시함. 아래쪽은 과거·현재 프레임 4장과 목표 사진이 world model과 waypoint decoder를 거쳐 세 번째 waypoint로 이동하고 다시 계획하는 흐름을 보여 줌.*

---

## 오늘의 흐름

- **world model 예측을 필요할 때만 씀**: 매 step 미래를 그리지 않고, 예측이 필요한지를 먼저 판단하거나 예측 오차가 클 때만 느린 추론 모델을 부르는 구조가 여럿 나옴. [PAD-WAM](https://arxiv.org/abs/2612.14844), [Hy-Embodied-Apexio](https://arxiv.org/abs/2612.13810), [FAWN](https://arxiv.org/abs/2612.14854)
- **world action model(미래 영상과 action을 함께 예측하는 모델) 사전학습의 데이터와 인터페이스**: 한 논문은 로봇 데이터 대신 사람 egocentric 영상으로, 다른 논문은 box와 2D 경로를 지시로 받게 사전학습함. 과거 video와 action 구간을 context로 넣어 로봇마다 다른 action 규약에 맞추는 방법도 나옴. [Lend Me Your Hands](https://arxiv.org/abs/2612.15069), [Steer-S1](https://arxiv.org/abs/2612.15277), [DejaWorld](https://arxiv.org/abs/2612.15199)
- **실패를 진단하고 고치는 도구**: 진행도를 물체 상태와 파지 여부로 나눠 확인해 실패 시점과 재시작 지점을 내거나, counterfactual probe로 VLA가 무엇을 잊었는지 찾음. 고정된 VLA 내부의 지시 정보를 키워 다시 넣는 학습 없는 개입도 같은 문제를 다룸. [Agentic Progress Estimation](https://arxiv.org/abs/2612.13848), [Loss Goes Down](https://arxiv.org/abs/2612.14682), [Instruction Write-Back](https://arxiv.org/abs/2612.14234)
- **적은 학습으로 새 과제로 넓히기**: 시연 데이터를 접촉 단위 조각으로 잘라 coding agent가 학습 없이 이어 붙이거나, 시연으로 배운 dynamics model과 value function으로 실로봇 RL을 75분 안에 끝냄. [Dataset as Policy](https://arxiv.org/abs/2612.14378), [Real-World RL Post-Training](https://arxiv.org/abs/2612.15351)
- **불확실성과 기억을 가진 공간 표현**: 안 본 물체까지 3D 위치를 분포로 들고 있는 entity belief, 지난 view를 저장해 골라 읽는 VLA memory, 미래 3D 점 궤적까지 내는 연속 시간 4D 표현이 나옴. [BEEP](https://arxiv.org/abs/2612.14252), [Hybrid Episodic-Recurrent Memory VLA](https://arxiv.org/abs/2612.14495), [Aion](https://arxiv.org/abs/2612.15409)

## 해볼 만한 연구

### 행동 조건 예측 오차로 VLA 실패를 조기에 탐지하기

- 질문: 실제로 보낸 action chunk만 조건으로 한 world model 예측 오차가, VLM으로 진행도를 확인하는 방식보다 실패를 더 일찍 잡는지 밝힘.
- 첫 실험: LIBERO(시뮬레이션 조작 과제 모음)의 pick-and-place 실패 rollout에서 예측 오차 기반 탐지기와 VLM 진행도 추정기를 같은 데이터로 돌림. 실패 시점 대비 탐지 지연과 오탐률을 비교함.
- 가장 가까운 연구: [Hy-Embodied-Apexio](https://arxiv.org/abs/2612.13810)는 예측 오차를 상위 추론 호출에 쓰지만 실패 종류는 가르지 않음. [Agentic Progress Estimation](https://arxiv.org/abs/2612.13848)은 실패 종류를 내지만 예측 모델 없이 VLM 확인에 기댐.

### VLA 지시 반영 실패의 counterfactual 진단과 test-time 교정을 한 번에 하기

- 질문: 물체 배치나 지시만 바꿔 보는 counterfactual probe로 실패 원인을 찾음. 그 결과에 따라 지시 정보를 attention key/value에 다시 써 넣는 강도를 바꾸면, 지시 대신 물체 위치에 기대 고르는 실패를 고칠 수 있는지 밝힘.
- 첫 실험: 색만 다른 물체 두 개를 둔 LIBERO 과제에서 π0.5에 probe를 돌림. 다시 써 넣는 강도를 고정한 방식과 probe 결과로 강도를 정하는 방식에서 지시한 물체를 고른 비율을 비교함.
- 가장 가까운 연구: [Instruction Write-Back](https://arxiv.org/abs/2612.14234)은 강도를 고정해 모든 상황에 같은 개입을 함. [Loss Goes Down](https://arxiv.org/abs/2612.14682)은 probe로 진단만 하고 고치는 것은 재학습에 맡김.

### entity belief를 VLA memory로 쓰기

- 질문: 지난 view를 그대로 저장하는 memory 대신 물체별 3D 위치 분포를 memory로 두면, 가려진 물체를 다시 찾는 장기 조작 과제에서 성공률과 지연이 어떻게 바뀌는지 밝힘.
- 첫 실험: RMBench(기억이 필요한 조작 과제 모음) 중 물체가 가려지는 과제에서, view 저장 memory와 BEEP 식 entity belief를 VLA 입력으로 바꿔 넣음. 성공률과 action 한 번을 정하는 데 걸리는 시간을 비교함.
- 가장 가까운 연구: [Hybrid Episodic-Recurrent Memory VLA](https://arxiv.org/abs/2612.14495)는 원본 view를 저장하고, [BEEP](https://arxiv.org/abs/2612.14252)는 entity 분포를 VLM 질의응답과 탐색에만 씀.

## 꼭 읽을 논문

- [Dataset as Policy](https://arxiv.org/abs/2612.14378): 학습 없이 시연 조각을 이어 22-DoF 촉각 손으로 실로봇 5개 조건 평균 80% 성공률을 냄.
- [Efficient Real-World RL Post-Training in OOD Environments](https://arxiv.org/abs/2612.15351): SFT 성공률이 0에 가까운 실제 과제를 75분 RL로 96.7%까지 올림.
- [Agentic Progress Estimation](https://arxiv.org/abs/2612.13848): 학습 없이 진행도를 추정해 실패 시점과 재시작 지점을 내고, 이를 복구 skill 호출에 연결함.
- [BEEP](https://arxiv.org/abs/2612.14252): 물체 위치 분포를 직접 내므로 active perception에서 다음에 볼 곳을 정하는 근거로 바로 쓸 수 있음.
- [Lend Me Your Hands](https://arxiv.org/abs/2612.15069): 사람 egocentric 영상만으로 사전학습해도 로봇 데이터 사전학습 이득의 약 90%를 얻음을 설계 선택을 하나씩 바꾼 실험으로 보임.

---

<details>
<summary><strong>전체 1차 스크리닝 결과 (563편, 점수순)</strong></summary>

<table><thead><tr><th>#</th><th>제목</th><th>점수</th><th>Robotics</th><th>분야</th><th>한 줄 근거</th></tr></thead><tbody>
<tr><td>1</td><td><a href='https://arxiv.org/abs/2612.14234'>Steering Frozen Vision-Language-Action Policies via Training-Free Instruction Write-Back</a></td><td>84</td><td>10</td><td>VLA</td><td>frozen VLA 9종을 탐침해 language cue 약화 원인을 규명하고 training-free instruction write-back으로 선택 성공률 50.8에서 94.2% 개선</td></tr>
<tr><td>2</td><td><a href='https://arxiv.org/abs/2612.15409'>Aion: Unified 4D Reconstruction, Tracking, and Forecasting in Continuous Time</a></td><td>82</td><td>7</td><td>3D Vision</td><td>연속 시간 4D 표현으로 재구성과 추적과 예측을 통합함. 프레임 사이와 미래의 metric 3D 트랙을 예측해 world model 성격이 강하고 baseline 대비 약 30% 앞섬</td></tr>
<tr><td>3</td><td><a href='https://arxiv.org/abs/2612.14252'>Follow the BEEP: Belief over Entities for Embodied Spatial Perception</a></td><td>80</td><td>9</td><td>Embodied AI</td><td>entity 단위 3D belief를 VLM agent 인터페이스로 써서 능동 탐색·EQA·목표 navigation까지 13개 중 12개 benchmark 선두</td></tr>
<tr><td>4</td><td><a href='https://arxiv.org/abs/2612.13848'>Agentic Progress Estimation for Robotic Tasks</a></td><td>78</td><td>10</td><td>Failure Recovery</td><td>다중 VLM agent로 실패 시점·원인·재진입 지점 진단, 학습 없이 성공률 70% 상대 향상, 실로봇 포함</td></tr>
<tr><td>5</td><td><a href='https://arxiv.org/abs/2612.14682'>Loss Goes Down, the Robot Picks the Wrong Bowl: Embodied Priors Make Coding Agents Lifelong Robot Learners</a></td><td>78</td><td>9</td><td>VLA</td><td>VLA continual learning에서 counterfactual probe로 망각 단계를 진단하는 문제 설정이 새로움, 다만 LIBERO-Spatial 4과제 규모의 증거임</td></tr>
<tr><td>6</td><td><a href='https://arxiv.org/abs/2612.15351'>Efficient Real-World RL Post-Training in OOD Environments</a></td><td>78</td><td>9</td><td>RL</td><td>SFT 데모의 dynamics·value를 재사용한 OOD real-world RL(DEPO), 성공률 거의 0에서 96.7%를 75분에 달성하는 강한 실로봇 증거</td></tr>
<tr><td>7</td><td><a href='https://arxiv.org/abs/2612.14495'>Hybrid Episodic-Recurrent Memory-Augmented Vision-Language-Action Models for Long-Horizon Manipulation</a></td><td>76</td><td>10</td><td>VLA</td><td>recurrent working memory와 episodic retrieval을 결합한 memory VLA, RMBench에서 이전 최고 대비 15.8점 개선, robot memory 직결</td></tr>
<tr><td>8</td><td><a href='https://arxiv.org/abs/2612.13810'>Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations</a></td><td>76</td><td>10</td><td>VLA</td><td>always-on 인지 루프와 예측 불일치 기반 wake-up 구조에 실로봇 π0.5 대비 우위 제시, 규모 큼</td></tr>
<tr><td>9</td><td><a href='https://arxiv.org/abs/2612.14378'>Dataset as Policy: Generalizing Dexterity through Agentic Composition</a></td><td>76</td><td>9</td><td>Dexterous Manipulation</td><td>접촉 snippet 그래프와 coding agent 합성으로 학습 없이 실로봇 80% 성공, VLA 0% 대비 강한 증거임</td></tr>
<tr><td>10</td><td><a href='https://arxiv.org/abs/2612.15069'>Lend Me Your Hands: Exploring Egocentric-Only Pretraining of World Action Models</a></td><td>76</td><td>9</td><td>World Model</td><td>egocentric-only WAM pretraining을 한 번에 한 변수씩 통제 연구, 17.5k시간으로 robot 데이터 이득의 약 90% 달성이라는 유용한 증거</td></tr>
<tr><td>11</td><td><a href='https://arxiv.org/abs/2612.15199'>DejaWorld: Scaling Action-Conditioned World Models through In-Context Dynamics Grounding</a></td><td>76</td><td>9</td><td>World Model</td><td>in-context dynamics grounding으로 이종 로봇 action-conditioned world model을 학습·무업데이트 적응, 확장성 측면 새 formulation</td></tr>
<tr><td>12</td><td><a href='https://arxiv.org/abs/2612.14607'>SpatialRT: Over 200x Acceleration for Photorealistic Embodied Simulation</a></td><td>74</td><td>9</td><td>Embodied AI</td><td>물리와 렌더링을 분리한 CUDA 렌더 엔진으로 photorealistic embodied 시뮬레이션을 200배 이상 가속하고 VLA rollout과 world-action model 학습까지 확장함. 인프라 기여이나 RL과 IL 학습 규모에 큰 영향임</td></tr>
<tr><td>13</td><td><a href='https://arxiv.org/abs/2612.14854'>FAWN: Future-Aligned World-Model Navigation</a></td><td>72</td><td>9</td><td>Navigation</td><td>미래 latent에서 waypoint를 직접 예측하는 world model navigation, RGB 생성 없이 8300배 빠르고 Habitat 성공률 크게 개선</td></tr>
<tr><td>14</td><td><a href='https://arxiv.org/abs/2612.14844'>PAD-WAM: Predict As Needed in World Action Model</a></td><td>72</td><td>9</td><td>World Model</td><td>WAM에서 필요할 때만 future prediction을 호출하는 gating, 추론 1.35배 가속과 성공률 개선, 실로봇 과제는 2개뿐</td></tr>
<tr><td>15</td><td><a href='https://arxiv.org/abs/2612.15277'>Steer-S1: Scaling World-Action Models via Steerability Pretraining</a></td><td>72</td><td>9</td><td>VLA</td><td>VLM guidance로 steer 가능한 WAM을 6,500시간 pretraining, 데이터 확장 시 성공률 55포인트 상승 주장과 VLM 토큰 96% 절감, 실로봇 포함</td></tr>
<tr><td>16</td><td><a href='https://arxiv.org/abs/2612.14271'>FreeGround: Unifying 3D Free-Space and Object Grounding with Gaussian Mixture Models</a></td><td>72</td><td>8</td><td>Embodied AI</td><td>3D Gaussian mixture density로 자유공간·표면·객체 grounding을 통합하고 3.2M 데이터 구축, 배치·탐색 과제와 직결</td></tr>
<tr><td>17</td><td><a href='https://arxiv.org/abs/2612.14840'>DUO: Detailing Unknown Objects via Active Mapping on Online Semantic Gaussian Splatting</a></td><td>72</td><td>8</td><td>Embodied AI</td><td>온라인 semantic 3DGS 위에서 객체 완성도 기반 next-best-view와 종료 판단, active perception에 직결</td></tr>
<tr><td>18</td><td><a href='https://arxiv.org/abs/2612.15037'>Latent Geometry Compression for Spatially Intelligent Multimodal LLMs</a></td><td>72</td><td>7</td><td>Multimodal</td><td>3D foundation model의 geometry를 토큰으로 압축해 추론 시 3D encoder 없이 공간 추론을 개선함. embodied spatial reasoning과 직결되고 VSI-Bench 결과가 강함</td></tr>
<tr><td>19</td><td><a href='https://arxiv.org/abs/2612.14879'>DAGR-WAM: Delayed Action-Gradient Release for World Action Models</a></td><td>70</td><td>9</td><td>VLA</td><td>World Action Model 공동 학습에서 action gradient 해제를 늦추는 간단한 레시피, backbone 손상 원인 분석과 LIBERO-Plus 개선</td></tr>
<tr><td>20</td><td><a href='https://arxiv.org/abs/2612.14276'>TACT: Tactile Adaptive Control by Tuning Generative Noise for Dexterous Hands</a></td><td>70</td><td>9</td><td>Dexterous Manipulation</td><td>noise 축 조절로 grip force를 제어하는 이론 근거 있는 방법, 촉각 폐루프 실로봇 81%로 강함</td></tr>
<tr><td>21</td><td><a href='https://arxiv.org/abs/2612.14342'>RayWrist: Geometry-Guided Wrist-Token Completion for Frozen Vision-Language-Action Models</a></td><td>70</td><td>9</td><td>VLA</td><td>frozen VLA의 손목 카메라 누락을 기하 기반 adapter로 보완함. π0.5·GR00T, RoboTwin, 실로봇까지 검증해 실용성 높으나 module 추가 성격임</td></tr>
<tr><td>22</td><td><a href='https://arxiv.org/abs/2612.14580'>AtlasFunGraph: Semantic Atlas-Guided Functional 3D Scene Graph Construction</a></td><td>70</td><td>8</td><td>Embodied AI</td><td>semantic atlas로 functional 3D scene graph 구성, 3개 데이터셋에서 큰 폭 개선, 조작 계획용 functional 관계와 직결</td></tr>
<tr><td>23</td><td><a href='https://arxiv.org/abs/2612.14764'>Expert-Inversion Priors: Where Frozen Flow-Matching Policies Should Begin</a></td><td>70</td><td>8</td><td>Manipulation</td><td>frozen flow-matching policy의 시작점 prior를 expert inversion으로 학습, 이론+12 sim+4 real 과제에서 20포인트대 개선, 추가 학습 불필요</td></tr>
<tr><td>24</td><td><a href='https://arxiv.org/abs/2612.14646'>RoboEscape: A Physical Escape-Room Benchmark for Diagnosing Dual-System VLAs</a></td><td>68</td><td>9</td><td>VLA</td><td>dual-system VLA의 실패를 planner와 executor로 분리 진단하는 escape-room 벤치마크임. failure diagnosis 주제와 맞고 실로봇 인터페이스 있으나 벤치마크 기여임</td></tr>
<tr><td>25</td><td><a href='https://arxiv.org/abs/2612.14752'>Topology-Aware Hidden-Branch Beliefs and Counterfactual Active Perception for Risk-Constrained UAV Navigation in Dense Forests</a></td><td>68</td><td>8</td><td>Navigation</td><td>숲 속 UAV 항법에서 숨은 가지 belief와 counterfactual active perception과 chance-constrained MPC를 결합함. 주제 정합이 높으나 시뮬레이션과 데이터 기반 평가이고 실비행은 없어 보임</td></tr>
<tr><td>26</td><td><a href='https://arxiv.org/abs/2612.15479'>RobotArena$\infty$ 360: Open-World Robot Evaluation with Simulation-Native Agentic Scoring</a></td><td>68</td><td>8</td><td>Evaluation</td><td>단일 이미지에서 digital twin을 만들고 coding agent로 평가 프로그램을 생성, 정책 평가 병목을 다루는 실용적 아이디어</td></tr>
<tr><td>27</td><td><a href='https://arxiv.org/abs/2612.14417'>Large Language Models Can Edit Robot Policies in Weight Space</a></td><td>68</td><td>7</td><td>Embodied AI</td><td>LLM이 정책 weight를 직접 수정해 고장 복구 30/32, 발상 참신하나 시뮬레이션 locomotion 한정임</td></tr>
<tr><td>28</td><td><a href='https://arxiv.org/abs/2612.13841'>Cloning Atari Worlds: Learning Games in the Weights</a></td><td>68</td><td>6</td><td>World Model</td><td>이산 상태 commit으로 Atari를 정확히 복제하는 world model이고 policy 전이까지 보임, 게임 한정</td></tr>
<tr><td>29</td><td><a href='https://arxiv.org/abs/2612.15008'>AMODE: Action-Grounded Motion Decomposition for Efficient Visual World Models</a></td><td>68</td><td>6</td><td>World Model</td><td>행동 기반 residual motion으로 world model을 효율화하고 action sensitivity를 높임. 평가가 Atari와 DMC 시뮬레이션에 한정됨</td></tr>
<tr><td>30</td><td><a href='https://arxiv.org/abs/2612.14078'>GPS-VLA: Grounded Perceptual and Symbolic Memory for Vision-Language-Action Models</a></td><td>66</td><td>9</td><td>VLA</td><td>지각 기억과 기호 기억 이중 경로로 VLA 장기 과제 개선, memory 주제 직결이나 증거 상세 불명임</td></tr>
<tr><td>31</td><td><a href='https://arxiv.org/abs/2612.14407'>Physical-Action Distillation: Learning VLA Policies from Heterogeneous Black-Box Teachers</a></td><td>66</td><td>9</td><td>VLA</td><td>black-box teacher 행동만으로 VLA 증류해 LIBERO-Long 0.2%에서 91.9%, 실용적이나 새 원리는 제한적임</td></tr>
<tr><td>32</td><td><a href='https://arxiv.org/abs/2612.14370'>LongTermSeg3D: Online Zero-Shot 3D Instance Segmentation with Long-Term Map Updating</a></td><td>66</td><td>8</td><td>3D Vision</td><td>online open-vocab 3D 인스턴스 분할에 장기 map 변화 검증·갱신 추가, 이동·소실 물체 처리로 scene memory와 직결</td></tr>
<tr><td>33</td><td><a href='https://arxiv.org/abs/2612.14392'>SCALE: Correcting Scale Drift with Contamination-Agnostic Loop Closure in Geometric Foundation-Model SLAM</a></td><td>66</td><td>8</td><td>3D Vision</td><td>GFM SLAM의 scale drift를 scale-pose 비대칭으로 false loop에 무관하게 보정, 77개 시퀀스 전부 완주하는 실용적 통찰</td></tr>
<tr><td>34</td><td><a href='https://arxiv.org/abs/2612.14504'>InteractVLA: Self-Improving Autonomous Driving through Imagined Interaction</a></td><td>66</td><td>8</td><td>VLA</td><td>상상된 상호작용을 policy 경험으로 바꿔 GRPO로 자기 개선하는 주행 VLA, NAVSIM·Bench2Drive 강함, 주행 한정</td></tr>
<tr><td>35</td><td><a href='https://arxiv.org/abs/2612.13815'>Ranking Is Not Deciding: Anytime Regret Guarantees for Robot Policy Deployment</a></td><td>66</td><td>8</td><td>Robot Evaluation</td><td>anytime regret 보장으로 policy 배포 판단 formulation 제시, 이론과 실로봇 검증 균형 좋음</td></tr>
<tr><td>36</td><td><a href='https://arxiv.org/abs/2612.13884'>Dynamism of a Trajectory: Encoding Coarse Intent into the Source of Flow-Matching Policies</a></td><td>66</td><td>8</td><td>Manipulation</td><td>flow matching 소스 noise에 coarse intent를 넣는 발상이 새롭고 π0 계열 개선, 드론 시뮬레이션 중심임</td></tr>
<tr><td>37</td><td><a href='https://arxiv.org/abs/2612.14886'>PRESAGE: Predictive RErouting for Safe Action GEneration</a></td><td>66</td><td>8</td><td>Manipulation</td><td>frozen generative policy에 CBF 안전 레이어를 얹어 whole-arm 회피, training-free로 실용적이고 실로봇 포함, 이론 novelty는 보통</td></tr>
<tr><td>38</td><td><a href='https://arxiv.org/abs/2612.15093'>RoboLive: Real-Time Robot Manipulation with Vision Language Models through Latent Grounding</a></td><td>66</td><td>8</td><td>VLA</td><td>VLM latent attention에서 직접 target을 읽는 Latent2Target으로 실시간 제어, 17배 속도와 동적 grasp 성공, 아이디어 참신하나 평가 범위 제한적</td></tr>
<tr><td>39</td><td><a href='https://arxiv.org/abs/2612.14359'>Adaptive Sensing for Cooperative Multi-Agent Reinforcement Learning</a></td><td>66</td><td>7</td><td>RL</td><td>협력 MARL에서 task와 sensing action을 분리하고 counterfactual로 sensing credit을 할당함. active sensing과 counterfactual 주제에 맞고 실로봇 sim-to-real 시연이 있으나 규모는 작음</td></tr>
<tr><td>40</td><td><a href='https://arxiv.org/abs/2612.14932'>CIRCA: Learning Scene-Grounded Motion Agents for Long-Horizon Human-Object-Scene Interaction</a></td><td>66</td><td>6</td><td>Embodied AI</td><td>VLM 에이전트가 subtask를 계획하고 motion LM이 닫힌 루프로 실행하는 장기 인간-장면 상호작용 생성임. 로봇이 아닌 가상 인간이나 계층 구조와 rollout correction이 참고됨</td></tr>
<tr><td>41</td><td><a href='https://arxiv.org/abs/2612.15166'>Chord: Unifying Gaussian Splat and Point Cloud Pretraining via Semantics and Instance Grouping</a></td><td>66</td><td>6</td><td>3D Vision</td><td>Gaussian splat와 point cloud를 의미와 인스턴스 grouping으로 통합 사전학습함. 객체 중심 3DGS 표현과 가깝고 여러 벤치마크에서 우세함</td></tr>
<tr><td>42</td><td><a href='https://arxiv.org/abs/2612.15210'>GeoAuto: Output-Level Geometry Supervision for Driving VLAs</a></td><td>66</td><td>6</td><td>VLA</td><td>주행 VLA에 출력 수준 geometry 감독을 추가해 추론 비용 없이 planning을 개선함. 입력과 feature 주입 대비 ablation이 명확하나 자율주행 도메인임</td></tr>
<tr><td>43</td><td><a href='https://arxiv.org/abs/2612.14321'>Back to Structure: Refining Object State Predictions in World Models with Latent Graph Representations</a></td><td>66</td><td>6</td><td>World Model</td><td>사전학습 world model에 latent graph 기반 객체 관계 plug-in을 붙여 video prediction과 goal-conditioned planning을 개선함. 객체 중심 world model로 연결되고 여섯 host로 검증함</td></tr>
<tr><td>44</td><td><a href='https://arxiv.org/abs/2612.15426'>Conformal Uncertainty Calibration for 3D Gaussian Splatting</a></td><td>66</td><td>5</td><td>3D Vision</td><td>3DGS에 conformal prediction으로 보정된 불확실성을 줌. active view selection과 risk 제어까지 연결되어 NBV에 유용함</td></tr>
<tr><td>45</td><td><a href='https://arxiv.org/abs/2612.14388'>RoboMemo: Semantic-Guided Online Memory for Long-Horizon Vision-Language-Action Policies</a></td><td>64</td><td>9</td><td>VLA</td><td>semantic 온라인 memory 갱신과 subgoal 조건화로 장기 VLA 개선, 개선폭 3~7퍼센트포인트로 중간임</td></tr>
<tr><td>46</td><td><a href='https://arxiv.org/abs/2612.14443'>Dynamics-Supervised Continuous Action Learning</a></td><td>64</td><td>9</td><td>Manipulation</td><td>ODE 해석해를 supervision으로 쓰는 연속 행동 학습, 여러 정책 구조에서 효율 개선 보임</td></tr>
<tr><td>47</td><td><a href='https://arxiv.org/abs/2612.14294'>The Missing Data for Human-Interactive Physical Intelligence: Wearable-Free Human Real2Sim2Real</a></td><td>64</td><td>8</td><td>Embodied AI</td><td>무착용 room camera 기반 Real2Sim2Real로 상호작용 데이터 확보, 범위 넓으나 실로봇 결과 약함(5회 중 2회)</td></tr>
<tr><td>48</td><td><a href='https://arxiv.org/abs/2612.14935'>Learning from Competing Memories for Egocentric 3D Object Tracking</a></td><td>64</td><td>6</td><td>3D Vision</td><td>egocentric 3D 객체 추적에서 경쟁하는 다중 association 가설과 객체 메모리를 유지함. 로봇 memory와 연결되나 추적 벤치마크 중심임</td></tr>
<tr><td>49</td><td><a href='https://arxiv.org/abs/2612.14355'>Bind-and-Reconstruct Post-Training for VLA In-Context Learning</a></td><td>62</td><td>9</td><td>VLA</td><td>demonstration 정보 활용을 높이는 binding·reconstruction post-training으로 VLA ICL 개선, 방법은 비교적 단순함</td></tr>
<tr><td>50</td><td><a href='https://arxiv.org/abs/2612.13857'>EgoExoWM: Agent-Environment Factorization for World Models</a></td><td>62</td><td>8</td><td>World Model</td><td>agent 해석적 ego 모델과 학습 exo 모델 분리 발상이 깔끔하나 OGBench 소규모 검증임</td></tr>
<tr><td>51</td><td><a href='https://arxiv.org/abs/2612.14021'>RobotDLSS: Sim-to-Real Rendering from Reference Images</a></td><td>62</td><td>8</td><td>Sim2Real</td><td>one-step diffusion 렌더러로 sim 데이터 π0.5 학습과 평가에 활용, 유용하나 렌더링 도구 성격임</td></tr>
<tr><td>52</td><td><a href='https://arxiv.org/abs/2612.15177'>Atom-0.5: Continual Pretraining of World Action Models from Human Egocentric and Robot Data</a></td><td>62</td><td>8</td><td>World Model</td><td>WAM continual pretraining에 memory module과 progress head 추가, 규모는 크나 기술 보고서 성격이고 ablation 증거 불명확</td></tr>
<tr><td>53</td><td><a href='https://arxiv.org/abs/2612.15208'>Genius-Holo: Unified Robot Learning with Semantic World Prediction</a></td><td>62</td><td>8</td><td>World Model</td><td>MoT로 이해·world prediction·action을 통합하고 T-RAE latent 사용, LIBERO·RoboTwin SOTA 주장이나 구성 incremental</td></tr>
<tr><td>54</td><td><a href='https://arxiv.org/abs/2612.13865'>HARP: Hindsight Reflection Autonomously Improves Robot Policies</a></td><td>62</td><td>7</td><td>RL</td><td>VLM 사후 반성으로 subtask 교정하는 아이디어 좋으나 평가가 driving 벤치 일부에 한정됨</td></tr>
<tr><td>55</td><td><a href='https://arxiv.org/abs/2612.15420'>Geometry-Aware 3D Scene Graphs for Occlusion Reasoning in Agricultural Robotics</a></td><td>62</td><td>7</td><td>Scene Graph</td><td>기하 대칭을 활용한 equivariant occlusion reasoning과 viewpoint 선택, 합성에서 실제 작물로 zero-shot 전이, 농업 도메인 한정</td></tr>
<tr><td>56</td><td><a href='https://arxiv.org/abs/2612.15470'>Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use</a></td><td>62</td><td>7</td><td>RL</td><td>robot-use agent를 효율적 RL로 학습해 LIBERO 75.0%를 10배 적은 연산으로 달성, 개선 폭 작고 시뮬레이션만</td></tr>
<tr><td>57</td><td><a href='https://arxiv.org/abs/2612.14510'>GazeMem: Gaze-Guided Object Memory for Long Egocentric Video Question Answering</a></td><td>62</td><td>6</td><td>Embodied AI</td><td>gaze로 객체 기억을 선택해 장시간 egocentric QA 정확도 4.8~16.4퍼센트포인트 개선, 기록 42% 감소, object memory 연결</td></tr>
<tr><td>58</td><td><a href='https://arxiv.org/abs/2612.15487'>AHa-3D: 3D-Based Feedback and Refinement Loop for Agentic Real2Sim</a></td><td>62</td><td>6</td><td>3D Vision</td><td>코딩 에이전트의 Real2Sim 피드백 루프에 3D 비전 도구(우선순위 큐, 깊이 overlay, solver)를 넣어 Chamfer를 20% 낮춤. 시뮬 자산 구성에 유용하나 harness 설계 성격임</td></tr>
<tr><td>59</td><td><a href='https://arxiv.org/abs/2612.14069'>Locking and Unlocking Modules: Contextual Inference From Motor Learning for Adaptive Agents</a></td><td>62</td><td>6</td><td>Embodied AI</td><td>motor learning에서 착안한 모듈별 contextual inference로 frozen VLA 주변 online 적응을 다룸. memory와 적응 측면 참신하나 LIBERO 소규모 검증임</td></tr>
<tr><td>60</td><td><a href='https://arxiv.org/abs/2612.14084'>Dr.Agent: Agentic Scene Reconstruction Using Differentiable Rendering</a></td><td>62</td><td>5</td><td>3D Vision</td><td>VLM agent가 scene program 구조를 정하고 differentiable path tracer가 파라미터를 맞추는 분업 구조가 설득력 있음</td></tr>
<tr><td>61</td><td><a href='https://arxiv.org/abs/2612.14391'>ASAP-3R: Towards Training-Free Extreme Sparsity in Geometric Foundation Models</a></td><td>62</td><td>5</td><td>3D Vision</td><td>geometric foundation model(DA3, VGGT)의 query별 top-key 구조를 분석해 training-free 극단 희소화, 512뷰에서 7배 가속</td></tr>
<tr><td>62</td><td><a href='https://arxiv.org/abs/2612.15172'>Adaptive Spatial Reasoning with Evolving Visual Expert Selection</a></td><td>62</td><td>5</td><td>Multimodal</td><td>여러 시각 prior를 language-guided router로 선택하는 MoE 구조의 3D 공간 추론임. 구조 확장 성격이 강함</td></tr>
<tr><td>63</td><td><a href='https://arxiv.org/abs/2612.15482'>Learning to Reason over Long-Horizon Personal Visual Data</a></td><td>62</td><td>4</td><td>Multimodal</td><td>긴 개인 사진 기록에서 증거를 찾는 계층 검색 에이전트를 GRPO로 학습함. 텍스트 메모리에서 시각 확인으로 올리는 정책이 memory와 닮으나 로봇은 아님</td></tr>
<tr><td>64</td><td><a href='https://arxiv.org/abs/2612.14063'>Learn from Color, Deploy without it: Open-Vocabulary LiDAR Segmentation across Sensors</a></td><td>60</td><td>7</td><td>3D Vision</td><td>color LiDAR로 pseudo-label 만들어 LiDAR-only open-vocab segmentation으로 증류, 센서 간 일반화 평가</td></tr>
<tr><td>65</td><td><a href='https://arxiv.org/abs/2612.15247'>LoNG: Learning Unified Humanoid Locomotion, Navigation, and Gaze</a></td><td>60</td><td>7</td><td>Humanoid</td><td>locomotion·navigation·gaze를 단일 정책·단일 단계로 학습, 시간 척도 분리 critic과 hindsight gaze prior가 참신, 실로봇 일부</td></tr>
<tr><td>66</td><td><a href='https://arxiv.org/abs/2612.14400'>Pictorial Bias in Two-View Feed-Forward 3D Reconstruction</a></td><td>60</td><td>5</td><td>3D Vision</td><td>two-view feed-forward 3D 모델이 기하보다 이미지 외관에 의존함을 통제 실험으로 보임, 진단 연구로 유익</td></tr>
<tr><td>67</td><td><a href='https://arxiv.org/abs/2612.14518'>Decoupling Seeking from Reasoning for Streaming Video Understanding</a></td><td>60</td><td>4</td><td>Video</td><td>하나의 frozen embedder로 reactive·proactive 질의의 증거 탐색을 통합한 training-free streaming video 이해, 메모리 2.27MiB, 절대 정확도는 낮음</td></tr>
<tr><td>68</td><td><a href='https://arxiv.org/abs/2612.13812'>C-WARP: Confidence-Aware World-Action-Reward Prediction for Long-Range Visual Servoing on Nonholonomic Robots</a></td><td>58</td><td>8</td><td>Navigation</td><td>정보 이득 보상과 goal 추정 신뢰도 학습으로 active perception 적용, 시뮬레이션 중심 개선폭 중간</td></tr>
<tr><td>69</td><td><a href='https://arxiv.org/abs/2612.14004'>Asking Only When Necessary: Selective Human Intervention for Lab-Protocol-Aware VLA Adaptation</a></td><td>58</td><td>8</td><td>VLA</td><td>VLA 행동에 대해 사람 개입을 요청할 시점 학습, 화학실험 도메인 한정 소규모 검증임</td></tr>
<tr><td>70</td><td><a href='https://arxiv.org/abs/2612.14488'>ViewLA: Recovering Frozen VLA Performance through Active Camera Control</a></td><td>58</td><td>8</td><td>VLA</td><td>능동 카메라 제어로 frozen VLA 시점 변화 복구, active perception 연결되나 LIBERO 중심이고 가정 강함</td></tr>
<tr><td>71</td><td><a href='https://arxiv.org/abs/2612.14717'>FlashVLA: Wiener-Gated Asynchronous Event-VLA for High-Speed, Extreme Low-Light, and 3D Dynamic Manipulation</a></td><td>58</td><td>8</td><td>VLA</td><td>event 카메라 기반 비동기 VLA로 고속·저조도 조작 성능은 큼, 구성요소가 많고 시뮬레이션 위주이며 일반성 근거 약함</td></tr>
<tr><td>72</td><td><a href='https://arxiv.org/abs/2612.15228'>RoboExam: A Shared-Task Benchmark for Robotic Components and Systems</a></td><td>58</td><td>8</td><td>Benchmark</td><td>VLM·ACWM·policy를 공유 과제로 평가하는 벤치마크, failure recovery 진단이 흥미로우나 벤치마크 기여</td></tr>
<tr><td>73</td><td><a href='https://arxiv.org/abs/2612.14365'>Principal Policy Refinement</a></td><td>58</td><td>7</td><td>RL</td><td>정책-가치 민감도 연산자의 주특이함수를 보정장으로 쓰는 refinement, 이론은 좋으나 실험 소규모임</td></tr>
<tr><td>74</td><td><a href='https://arxiv.org/abs/2612.15352'>Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work</a></td><td>58</td><td>7</td><td>Benchmark</td><td>robot-use agent의 다일 self-improvement 벤치마크, cross-day memory 분석이 흥미로우나 벤치마크 기여이고 시뮬레이션</td></tr>
<tr><td>75</td><td><a href='https://arxiv.org/abs/2612.14208'>RGB Anchors, Event Updates: High-Rate Streaming Metric Depth with Geometry Foundation Models</a></td><td>58</td><td>6</td><td>3D Vision</td><td>RGB anchor와 event 갱신으로 고속 metric depth를 내는 구조, 단일 checkpoint로 3개 데이터셋 우위</td></tr>
<tr><td>76</td><td><a href='https://arxiv.org/abs/2612.14494'>Same Pose, Different Pieces: Aligning and Canonicalizing Partial Point Clouds Across Object Categories via Semantically Guided SO(3)-Equivariant Pooling</a></td><td>58</td><td>6</td><td>3D Vision</td><td>SO(3) equivariant pooling으로 부분 point cloud를 category 간 정렬·canonicalization, 회전 오차 크게 감소, 조작 grasp 일반화와 연결</td></tr>
<tr><td>77</td><td><a href='https://arxiv.org/abs/2612.14862'>$π^2$: A Simple Framework for 2D-to-3D Registration</a></td><td>58</td><td>6</td><td>3D Vision</td><td>image-to-point-cloud registration을 좌표 회귀+SVD로 단순화하고 25FPS, KITTI·nuScenes 개선, 로봇 localization과 연결</td></tr>
<tr><td>78</td><td><a href='https://arxiv.org/abs/2612.13964'>Beyond Mask Confidence: Independent Multimodal Verification for Language-Grounded Segmentation</a></td><td>58</td><td>5</td><td>Multimodal</td><td>MLLM auditor로 mask 검증하고 agent 재시도로 성공률 개선, failure 검출과 닿아 있으나 규모 작음</td></tr>
<tr><td>79</td><td><a href='https://arxiv.org/abs/2612.14598'>VistaSpec: Preventing Speculative Decoding Degradation in Long-Horizon Multimodal Agents</a></td><td>58</td><td>5</td><td>Multimodal</td><td>장기 multimodal agent의 speculative decoding 속도 저하 원인을 분석하고 lossless로 복원, 5.79배 가속, efficient inference</td></tr>
<tr><td>80</td><td><a href='https://arxiv.org/abs/2612.14777'>Object Anchor:Scaling Instance-Centric Generative Video Rendering</a></td><td>58</td><td>4</td><td>Video</td><td>객체별 world anchor를 RoPE에 넣어 instance 일관성을 높이는 generative rendering, object-centric 표현 아이디어</td></tr>
<tr><td>81</td><td><a href='https://arxiv.org/abs/2612.15131'>MIRA: Multimodal Interleaved Reasoning with Adaptive Visual Tokens</a></td><td>58</td><td>4</td><td>Multimodal</td><td>시각 latent 토큰을 text와 교차시키는 interleaved reasoning과 RL(IRPO)을 사용함. 공간 추론 향상이나 로봇 적용은 없음</td></tr>
<tr><td>82</td><td><a href='https://arxiv.org/abs/2612.15424'>OmniSyntax: Code as a Unified Multimodal Representation for Agents</a></td><td>58</td><td>4</td><td>Multimodal</td><td>모달리티를 실행 가능한 코드로 표현하는 training-free 틀이며 robot scene 제어까지 다루나 평가 규모는 제한적임</td></tr>
<tr><td>83</td><td><a href='https://arxiv.org/abs/2612.14575'>Code-Native Visual Intelligence</a></td><td>58</td><td>3</td><td>Multimodal</td><td>MLLM이 코드로 픽셀을 직접 계산해 vision task를 푸는 새 패러다임 제시, 12개 LLM 비교와 지식-능력 분리 분석</td></tr>
<tr><td>84</td><td><a href='https://arxiv.org/abs/2612.15088'>Are Cross-View Object Geo-Localization Models Really Grounding the Target?</a></td><td>58</td><td>3</td><td>CV</td><td>cross-view geo-localization의 shortcut을 intervention으로 진단하고 counterfactual 학습으로 완화함. 진단 관점은 좋으나 응용 범위가 좁음</td></tr>
<tr><td>85</td><td><a href='https://arxiv.org/abs/2612.14308'>Consensus Is Not Evidence: Rethinking Self-Reward for Test-Time VLM Improvement</a></td><td>58</td><td>2</td><td>Multimodal</td><td>VLM 자기 합의가 근거가 아님을 보이고 의미·불확실성·시각 개입 기반 verifier로 TTS와 TTRL 개선, test-time 관점에서 유익</td></tr>
<tr><td>86</td><td><a href='https://arxiv.org/abs/2612.14485'>A Spatially Composable Visual Magnitude Direction Enables Causal Control of Quantity Decisions in Vision-Language Models</a></td><td>58</td><td>2</td><td>Multimodal</td><td>VLM 초기층의 수량 방향을 찾아 활성 덧셈으로 인과 제어, 해석성 연구로 깔끔함</td></tr>
<tr><td>87</td><td><a href='https://arxiv.org/abs/2612.15179'>AgentReconArena: Benchmarking VLM Agents on 3D Reconstruction</a></td><td>56</td><td>5</td><td>3D Vision</td><td>VLM 에이전트의 구조적 3D 재구성을 5개 측면으로 평가하는 벤치마크임. 시뮬레이션과 로보틱스용 장면 구성에 쓰이나 벤치마크 기여임</td></tr>
<tr><td>88</td><td><a href='https://arxiv.org/abs/2612.14623'>DexCoRe: Hand-Only Dexterous Retargeting from Offline Hand--Object Interactions</a></td><td>55</td><td>8</td><td>Manipulation</td><td>hand-only dexterous retargeting을 offline contact pair로 학습, 실로봇 3과제 88.3%지만 preliminary 결과이고 retargeting 범위가 좁음</td></tr>
<tr><td>89</td><td><a href='https://arxiv.org/abs/2612.14077'>Tartan*: Scaling Multimodal Perception with 100h of Radar, Thermal, and Event Data</a></td><td>55</td><td>7</td><td>Embodied AI</td><td>radar·thermal·event 109시간 멀티센서 데이터셋이고 로봇 perception 기반 자원, 방법론 기여는 없음</td></tr>
<tr><td>90</td><td><a href='https://arxiv.org/abs/2612.14899'>MT-RWM: A Multi-Terrain Robotic World Model for Sample-Efficient Training of Quadrupedal Locomotion Policies</a></td><td>55</td><td>7</td><td>World Model</td><td>다지형 locomotion용 world model로 sim 상호작용 50배 감축, 모듈 조합 성격이고 locomotion 한정</td></tr>
<tr><td>91</td><td><a href='https://arxiv.org/abs/2612.14247'>Evolving Gaussian Subspace: Physics-Based Deformation Reconstruction with Adaptive Skinning Weights</a></td><td>55</td><td>6</td><td>3D Vision</td><td>Gaussian skinning subspace로 변형체 재료 추정을 30배 빠르게 하고 FEM으로 전이, 물리 기반 변형 조작과 연결</td></tr>
<tr><td>92</td><td><a href='https://arxiv.org/abs/2612.14691'>PROVE: Parsing Cross-View Steps, Relating Correspondence and Correctness, and Order-Aware Verification for Ego-to-Exo Imitation Error Detection</a></td><td>55</td><td>6</td><td>Embodied AI</td><td>ego-exo 모방 오류 검출을 Parse-Relate-Verify로 분해, failure detection 및 demonstration 비교와 연결, 절대 성능 낮음</td></tr>
<tr><td>93</td><td><a href='https://arxiv.org/abs/2612.15307'>WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction</a></td><td>55</td><td>6</td><td>World Model</td><td>단일 사진에서 white-box 3D 장면을 만들고 실시간 neural 렌더링과 memory를 통합한 agentic world model임. 범위가 넓고 정량 근거는 초록상 약함</td></tr>
<tr><td>94</td><td><a href='https://arxiv.org/abs/2612.14180'>Out of Nowhere: Geometry-Grounded, Training-Free Insertion of Vulnerable Road Users for Stress-Testing Driving Models</a></td><td>55</td><td>5</td><td>Embodied AI</td><td>training-free로 보행자 corner case를 영상에 삽입해 주행 모델을 stress test, 계획 불변 발견은 유익</td></tr>
<tr><td>95</td><td><a href='https://arxiv.org/abs/2612.14728'>SeeWorld: From Solving Physics to Seeing Physics</a></td><td>55</td><td>5</td><td>Multimodal</td><td>종이·시뮬레이션·실제 영상 삼중 쌍으로 VLM 물리 추론 전이를 측정, 96.4%에서 25.6%로 급락하는 격차를 보임</td></tr>
<tr><td>96</td><td><a href='https://arxiv.org/abs/2612.13905'>PartKey: Unlocking Part-Level 3D Generation in Structured-Latent Models via Attention Probing</a></td><td>55</td><td>3</td><td>3D Vision</td><td>frozen 3D generator attention probing으로 part 생성하는 아이디어가 좋으나 로봇 직접성 낮음</td></tr>
<tr><td>97</td><td><a href='https://arxiv.org/abs/2612.14231'>QUASAR: Query-Adaptive Sparse Attention with Recovery for Video Generation</a></td><td>55</td><td>3</td><td>Video</td><td>video DiT sparse attention에 recovery 항과 이론 보장 추가, 93% 희소에서 2.4배 가속, efficient inference</td></tr>
<tr><td>98</td><td><a href='https://arxiv.org/abs/2612.15489'>Learning to Write Contextualized Visual Memories for Personal AI Agents</a></td><td>55</td><td>3</td><td>Multimodal</td><td>RL로 맥락화된 시각 memory를 쓰는 memory-writing 에이전트임. 무엇을 기억할지 학습한다는 점이 robot memory와 닮으나 개인 사진 도메인임</td></tr>
<tr><td>99</td><td><a href='https://arxiv.org/abs/2612.15118'>How Native Are Native Vision-Language Models?</a></td><td>55</td><td>1</td><td>Multimodal</td><td>native VLM이 encoder 기반보다 뒤처지는 원인을 depth 경쟁으로 분석함. 통제된 비교로 통찰은 있으나 로봇 연결은 약함</td></tr>
<tr><td>100</td><td><a href='https://arxiv.org/abs/2612.14599'>GeoAct: Explicit Geometric Action Decoding for Vision-Language-Action Models</a></td><td>54</td><td>8</td><td>VLA</td><td>타깃 상대 기하 행동 디코딩으로 레이아웃 변화 대응, 설계는 합리적이나 module 수준 개선임</td></tr>
<tr><td>101</td><td><a href='https://arxiv.org/abs/2612.14423'>NablaEngine: Efficient Differentiable Simulation with Exact Gradients of Convex Soft-Contact Dynamics for Robotics</a></td><td>54</td><td>6</td><td>Simulation</td><td>정확한 접촉 gradient를 주는 GPU 미분 시뮬레이터, 엔지니어링 기여가 크나 학습 novelty는 낮음</td></tr>
<tr><td>102</td><td><a href='https://arxiv.org/abs/2612.14377'>MobileRUA: An Agent Framework for Household Mobile Manipulation</a></td><td>52</td><td>8</td><td>Mobile Manipulation</td><td>M-LLM 에이전트에 reachability mask·TSDF 결합한 프레임워크, 시스템 통합 성격이 강함</td></tr>
<tr><td>103</td><td><a href='https://arxiv.org/abs/2612.14496'>PRUDENT-Nav: A Deliberative Harness for Reliable Lifelong Embodied Navigation</a></td><td>52</td><td>8</td><td>Navigation</td><td>검증 기반 결정 루프와 episodic memory로 lifelong navigation 개선, 벤치마크 개선폭 작음</td></tr>
<tr><td>104</td><td><a href='https://arxiv.org/abs/2612.14158'>RallyTT:A Motion-Capture Dataset with Benchmarks for Multi-Skill Control and Interaction Modeling in Humanoid Table Tennis</a></td><td>52</td><td>7</td><td>Embodied AI</td><td>휴머노이드 탁구 full-body mocap 데이터셋과 multi-skill 제어 benchmark, 데이터 기여 중심</td></tr>
<tr><td>105</td><td><a href='https://arxiv.org/abs/2612.14750'>From Correspondence to Pose: Semantic Canonical Fields for Category-Level Object Pose Estimation</a></td><td>52</td><td>7</td><td>3D Vision</td><td>category-level 6D pose에서 semantic canonical field로 NOCS 근거를 pose 복원까지 전달, 조작용 pose 추정과 연결</td></tr>
<tr><td>106</td><td><a href='https://arxiv.org/abs/2612.13899'>CaP-Safe: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs</a></td><td>52</td><td>6</td><td>Embodied AI</td><td>coding agent 생성 로봇 프로그램의 안전 벤치마크로 문제 설정은 신선하나 벤치마크 성격임</td></tr>
<tr><td>107</td><td><a href='https://arxiv.org/abs/2612.14958'>Sparrow: Resource-Efficient On-Device Learning from Limited Outcome Information</a></td><td>52</td><td>5</td><td>RL</td><td>마이크로컨트롤러에서 제한된 outcome 정보로 제어기를 적응시키는 on-device 학습임. 자원 제약 로봇에 유용하고 HIL 검증이 있으나 benchmark가 단순함</td></tr>
<tr><td>108</td><td><a href='https://arxiv.org/abs/2612.14354'>DuplexWorld-Omni: Live benchmarking of full-duplex audio-visual agents on everyday tasks</a></td><td>52</td><td>4</td><td>Embodied AI</td><td>스트리밍 오디오-비주얼 full-duplex agent를 5개 환경 360개 과제로 평가, 최강 시스템 완주 31.7%</td></tr>
<tr><td>109</td><td><a href='https://arxiv.org/abs/2612.14568'>Mono4D: Lifting Single-Image 3D Gaussian Reconstruction to Coherent 4D Scenes from Monocular Videos</a></td><td>52</td><td>4</td><td>3D Vision</td><td>단일 이미지 3DGS 모델을 추가 학습 없이 모노큘러 동영상 4D로 올리는 시간 통합, dynamic scene 표현 측면 유익</td></tr>
<tr><td>110</td><td><a href='https://arxiv.org/abs/2612.15059'>Reference Forcing: Multi-Round Interactive Streaming Video Generation with Visual References</a></td><td>52</td><td>3</td><td>Video</td><td>training-free 스트리밍 비디오 생성에서 reference memory를 관리함. 생성 모델 방법론이나 로봇과 간접적임</td></tr>
<tr><td>111</td><td><a href='https://arxiv.org/abs/2612.15433'>Can Language Models Learn from Failures Alone at Test Time?</a></td><td>52</td><td>2</td><td>NLP</td><td>실패 신호만으로 test-time training을 하는 문제 설정이 새롭고 inference-time 적응과 맞닿음</td></tr>
<tr><td>112</td><td><a href='https://arxiv.org/abs/2612.13773'>Contact-Centric Intelligence for Physical AI: Action-Dependent Perception, Embodied Learning, and Predictive Robotic Manipulation</a></td><td>50</td><td>8</td><td>Manipulation</td><td>촉각 기반 지각·dexterous manipulation 서베이로 틀 제시는 유용하나 새 방법·실험 없음</td></tr>
<tr><td>113</td><td><a href='https://arxiv.org/abs/2612.14139'>Gaia-VLA: A Geometric Spatial-Adaptive Vision-Language-Action Model</a></td><td>50</td><td>8</td><td>VLA</td><td>end-effector 좌표계 기하 임베딩 융합으로 OOD 시점 개선, 개선폭 7퍼센트포인트로 incremental함</td></tr>
<tr><td>114</td><td><a href='https://arxiv.org/abs/2612.14322'>When and What to Query in Robot Task Planning under Partial Observability</a></td><td>50</td><td>7</td><td>Task Planning</td><td>belief 불확실성 기반 질의 시점·내용 선택, 방법은 단순하고 소규모 도메인 평가임</td></tr>
<tr><td>115</td><td><a href='https://arxiv.org/abs/2612.14572'>Wait and Go: Emergent Social Navigation Learned from Unrendered Crowds</a></td><td>50</td><td>7</td><td>Navigation</td><td>2D 군중 시뮬레이터로 social navigation RL 미세조정, 실로봇 user study 있으나 기여는 incremental함</td></tr>
<tr><td>116</td><td><a href='https://arxiv.org/abs/2612.14847'>FairACT: Evaluating Demographic Fairness in Vision-Language-Action Models</a></td><td>50</td><td>7</td><td>VLA</td><td>VLA 행동 기준의 demographic fairness 벤치마크, 문제 제기는 새로우나 방법 기여 없는 평가 프로토콜</td></tr>
<tr><td>117</td><td><a href='https://arxiv.org/abs/2612.14830'>CoMo-WM: Conservation-Structured Hybrid World Models for Free-Floating Coupled Manipulation</a></td><td>50</td><td>6</td><td>World Model</td><td>free-floating 조작용 보존법칙 구조 world model, 새로우나 우주·수중 등 niche 영역이고 sim 위주</td></tr>
<tr><td>118</td><td><a href='https://arxiv.org/abs/2612.14241'>Towards Safe Robotic Perception: A Black-Box Defense Against Typographic and Visual Jailbreak Attacks in LVLMs</a></td><td>50</td><td>5</td><td>Multimodal</td><td>black-box 추론 시 jailbreak 방어(탐지-국소화-counterfactual inpainting), 로봇 시나리오 평가는 얕음</td></tr>
<tr><td>119</td><td><a href='https://arxiv.org/abs/2612.13933'>Scalable Rollout Generation for Generative Driving Simulators</a></td><td>50</td><td>5</td><td>Driving</td><td>speculative decoding 아이디어를 rollout 렌더링에 적용한 효율화, 주행 한정 engineering 성격임</td></tr>
<tr><td>120</td><td><a href='https://arxiv.org/abs/2612.14445'>Artisan3D: Reconstructing 3D Indoor Scenes with Agents that Disambiguate Geometry, Materials, and Lighting</a></td><td>50</td><td>4</td><td>3D Vision</td><td>기하·재질·조명을 agent가 측정 기반으로 풀어 실내 scene을 재구성, Dr.Agent와 같은 계열이며 simulation asset 용도</td></tr>
<tr><td>121</td><td><a href='https://arxiv.org/abs/2612.15290'>ContextDepth: Boosting Metric Depth Estimation via Richer Context</a></td><td>50</td><td>4</td><td>3D Vision</td><td>outpainting 문맥과 reference로 metric depth를 개선하는 training-free test-time 방법임. 아이디어는 흥미로우나 이득이 crop 조건에 치우침</td></tr>
<tr><td>122</td><td><a href='https://arxiv.org/abs/2612.15485'>DiFF3R: Distractor-Free Feed-Forward 3D Reconstruction via Cross-View Feature Completion</a></td><td>50</td><td>4</td><td>3D Vision</td><td>3D foundation model feature 공간에서 flow matching으로 방해물을 제거하고 가려진 부분을 완성함. 새로운 formulation이나 재구성 응용임</td></tr>
<tr><td>123</td><td><a href='https://arxiv.org/abs/2612.14699'>FARRMAC: Fast Approximate Runtime Robustness Metric with Adversarial Calibration</a></td><td>50</td><td>4</td><td>CV</td><td>입력 공간 결정 경계 거리를 1회 backward로 추정하고 conformal로 보정하는 런타임 감시기임. failure 예측 관점에서 유용하나 분류기 한정이고 보정 계수가 변동함</td></tr>
<tr><td>124</td><td><a href='https://arxiv.org/abs/2612.14188'>When Data Scaling isn&#x27;t Enough: Leveraging Video Scene Graphs to Improve Compositional Reasoning in Video-Language Models</a></td><td>50</td><td>3</td><td>Video</td><td>video scene graph로 소량 데이터에서 compositional reasoning을 높이는 점이 좋고 scaling 반례 제시</td></tr>
<tr><td>125</td><td><a href='https://arxiv.org/abs/2612.14412'>Annotation-Grounded Evaluation of Self-Generated Text Effects in Closed-Loop Streaming Video LLMs</a></td><td>50</td><td>3</td><td>Video</td><td>streaming video LLM의 자기 생성 텍스트 영향을 분리 평가하고 training-free contrastive decoding으로 5~10퍼센트포인트 개선</td></tr>
<tr><td>126</td><td><a href='https://arxiv.org/abs/2612.14631'>Latent Motion Alignment for Video Diffusion</a></td><td>50</td><td>3</td><td>Video</td><td>latent motion space에서 정렬하는 보조 loss로 video diffusion 움직임 개선, 추론 비용 없음</td></tr>
<tr><td>127</td><td><a href='https://arxiv.org/abs/2612.15367'>CATCH: Counterfactual Assessment of Trajectory Context Handling for Long-Horizon Agents</a></td><td>50</td><td>3</td><td>AI</td><td>long-horizon agent의 context 관리를 counterfactual pair로 진단하는 벤치마크임. 가용성·readout·actionability 분해가 memory 연구에 유용함</td></tr>
<tr><td>128</td><td><a href='https://arxiv.org/abs/2612.14657'>VEC-TTA: Visual-Evidence-Calibrated Test-Time Adaptation for Compact Multimodal Language Models</a></td><td>50</td><td>2</td><td>Multimodal</td><td>MLLM test-time adaptation에 counterfactual 증거 보정(이미지 제거 대비) 사용, test-time optimization 관점에서 흥미</td></tr>
<tr><td>129</td><td><a href='https://arxiv.org/abs/2612.14182'>Skill Discovery as a New Mode of Transcendence in AI models</a></td><td>50</td><td>2</td><td>LG</td><td>정렬 trajectory로 모방 학습이 expert 폐포 밖의 새 skill을 발견하는지 형식화함. test-time reward 선택 관점은 흥미로우나 장난감 설정임</td></tr>
<tr><td>130</td><td><a href='https://arxiv.org/abs/2612.15175'>vMF-CLIP: Learning Hyperspherical Concentrations through Feature Norms</a></td><td>50</td><td>1</td><td>Multimodal</td><td>CLIP feature norm을 vMF concentration으로 해석해 신뢰도 신호로 씀. 이론 분석이 있고 representation 측면 참신함</td></tr>
<tr><td>131</td><td><a href='https://arxiv.org/abs/2612.13867'>Proprioceptive Generalist Humanoid Skateboarding Trick Lines Distilled from Reference-Free Specialist RL Trick Policies</a></td><td>48</td><td>7</td><td>RL</td><td>휴머노이드 스케이트보드 trick 증류 파이프라인, 시뮬레이션만이고 방법은 기존 RL+DAgger 조합임</td></tr>
<tr><td>132</td><td><a href='https://arxiv.org/abs/2612.14455'>EXSM: A Compiled Physical Self-Model Framework for Embodied Foundation Models</a></td><td>48</td><td>7</td><td>VLA</td><td>URDF 컴파일 self-model 프레임워크로 주장이 과장되고 실로봇 검증 약함</td></tr>
<tr><td>133</td><td><a href='https://arxiv.org/abs/2612.14929'>SpecRUA: Speculative Robot-Use Agents</a></td><td>48</td><td>6</td><td>Agent</td><td>robot-use agent의 speculation으로 지연 19% 감소, 효율 개선 폭이 작고 incremental</td></tr>
<tr><td>134</td><td><a href='https://arxiv.org/abs/2612.14551'>Rig Attention: Training-Free Multi-Camera Video Generation</a></td><td>48</td><td>3</td><td>Video</td><td>RoPE 위치를 카메라 ray에 재배정하는 training-free multi-camera 영상 생성, 아이디어 깔끔하고 주행 데이터 합성에 쓰임</td></tr>
<tr><td>135</td><td><a href='https://arxiv.org/abs/2612.15486'>CROSSBOW: Efficient Cross-gated 4D Representation Refinement Built On Frozen Weights for High-Resolution Reconstruction</a></td><td>48</td><td>3</td><td>3D Vision</td><td>frozen 4D 재구성 모델에 2D foundation feature를 넣는 adapter임. 효율적이나 module 추가 수준임</td></tr>
<tr><td>136</td><td><a href='https://arxiv.org/abs/2612.14626'>Multi-Granular Tree Memory: Preserving Temporal Locality for Long-Term Conversational Agents</a></td><td>48</td><td>3</td><td>NLP</td><td>시간 국소성을 살린 2단계 트리 memory로 write 비용을 22.3% 이하로 줄임. agent memory 설계 관점은 robot memory와 일부 연결되나 대화 benchmark 중심임</td></tr>
<tr><td>137</td><td><a href='https://arxiv.org/abs/2612.14401'>Safety Gates for Vision Language Agents That Act on Screenshots</a></td><td>48</td><td>2</td><td>Multimodal</td><td>스크린샷 클릭 에이전트에 conformal 방식 risk 보장 gate를 둠. 오류 위험 제어와 verifier 호출 절감이 흥미로우나 GUI 에이전트 영역임</td></tr>
<tr><td>138</td><td><a href='https://arxiv.org/abs/2612.15047'>Pot of Gold: Efficient and Performant Evolutionary Policy Mixtures for Deep Reinforcement Learning</a></td><td>48</td><td>2</td><td>RL</td><td>evolutionary meta-controller로 다중 정책을 선택해 단일 GPU에서 Atari-200M 성능을 올림. 효율적이고 재현 가능하나 Atari 한정임</td></tr>
<tr><td>139</td><td><a href='https://arxiv.org/abs/2612.14672'>Replacing QKV with a Comparison Operator</a></td><td>48</td><td>2</td><td>LG</td><td>QKV를 antisymmetric comparison으로 대체해 보존 법칙을 보장함. 신선하나 소규모 물리 실험이고 단일 seed 결과 있음</td></tr>
<tr><td>140</td><td><a href='https://arxiv.org/abs/2612.14941'>From Local Scores to Local Laws: Limits and Guarantees of Temporal Locality in Video Diffusion</a></td><td>48</td><td>2</td><td>Video</td><td>video diffusion의 temporal locality에서 local score 정확도와 local law 수렴 사이 간극을 이론으로 규명함. 이론 기여이나 가정이 강하고 실증 약함</td></tr>
<tr><td>141</td><td><a href='https://arxiv.org/abs/2612.15249'>HarnessWorld: Learning to Look Ahead for Efficient Recursive Self-Improvement of Agent Harnesses</a></td><td>48</td><td>2</td><td>World Model</td><td>harness edit 효과를 world model로 예측해 multi-step lookahead함. 평가 비용 60% 절감하나 대상이 agent harness임</td></tr>
<tr><td>142</td><td><a href='https://arxiv.org/abs/2612.14328'>Text-to-Image Faithfulness Metrics Track Intent, Not Realization</a></td><td>48</td><td>1</td><td>Generative</td><td>T2I faithfulness 지표가 이미지를 보지 않고 prompt를 따름을 baseline으로 밝히는 감사 연구, 엄밀하나 범위 좁음</td></tr>
<tr><td>143</td><td><a href='https://arxiv.org/abs/2612.15338'>C-Vis: Targeted Self-Evolution of Vision-Language Models via Autonomous Curriculum Synthesis</a></td><td>48</td><td>1</td><td>Multimodal</td><td>VLM self-evolution에 커리큘럼 합성을 도입함. 추론 벤치마크 개선이고 로봇과 무관함</td></tr>
<tr><td>144</td><td><a href='https://arxiv.org/abs/2612.14046'>The Factorization Was the Circuit: Chinese Remainder Theorem in Transformers</a></td><td>48</td><td>0</td><td>LG</td><td>transformer의 modular exponentiation 회로를 CRT로 역공학함. 해석 가능성 연구로 깊이가 있으나 로봇과 거리가 멂</td></tr>
<tr><td>145</td><td><a href='https://arxiv.org/abs/2612.14127'>SoLO: Single-lookahead Latent Humanoid cOntroller for Robust Trajectory Tracking</a></td><td>46</td><td>6</td><td>Humanoid Control</td><td>단일 lookahead 목표 인터페이스로 경로 추종 개선, 아이디어 단순하고 시뮬레이션 한정임</td></tr>
<tr><td>146</td><td><a href='https://arxiv.org/abs/2612.15344'>Semigroup-Consistent Neural Operators for Long-Horizon Prediction</a></td><td>46</td><td>2</td><td>LG</td><td>neural operator long-horizon rollout drift 원인을 semigroup 일관성으로 규명해 world model rollout과 유사 문제의식임</td></tr>
<tr><td>147</td><td><a href='https://arxiv.org/abs/2612.14725'>See Together, Understand Better, Drive Smarter: A Vision-Language Reasoning and Planning Benchmark for Cooperative Autonomous Driving</a></td><td>45</td><td>5</td><td>Embodied AI</td><td>차량-인프라 협력 주행 VL 추론·계획 벤치마크와 baseline임. 데이터셋 중심의 도메인 특화임</td></tr>
<tr><td>148</td><td><a href='https://arxiv.org/abs/2612.14469'>NaviCraft: Scaling Generalizable 3D Scene Editing in Native 3D Latent Space</a></td><td>45</td><td>3</td><td>3D Vision</td><td>native 3D latent에서 text-guided scene 편집, 1M 데이터와 단계별 학습, scale-up 성격</td></tr>
<tr><td>149</td><td><a href='https://arxiv.org/abs/2612.15490'>StreamJIT: Duplex inference for Timely Proactive Video Interaction</a></td><td>45</td><td>3</td><td>Video</td><td>스트리밍 비디오에서 응답 준비와 알림 시점을 분리하는 duplex 구조임. 능동 모니터링 요소는 있으나 벤치마크 기반 개선임</td></tr>
<tr><td>150</td><td><a href='https://arxiv.org/abs/2612.14001'>Rare but Sufficient: Extremely Sparse Native Supports in Frozen Vision Representations</a></td><td>45</td><td>2</td><td>LG</td><td>frozen DINOv3 feature의 극단적 sparse channel 지지 발견은 흥미로우나 분할 한정 분석</td></tr>
<tr><td>151</td><td><a href='https://arxiv.org/abs/2612.14240'>SAMTok-v2: A Flexible-Prompt Object Tokenizer with Dense Grounded Data at Scale</a></td><td>45</td><td>2</td><td>Multimodal</td><td>point·box·mask를 두 토큰으로 매핑하는 object tokenizer와 dense grounded 데이터, 규모 확장 위주</td></tr>
<tr><td>152</td><td><a href='https://arxiv.org/abs/2612.14444'>Double Take: Verifiable Perception Data and Multi-Turn GRPO for Visual Self-Reflection</a></td><td>45</td><td>2</td><td>Multimodal</td><td>VLM 자기 성찰 학습용 검증 가능 데이터와 multi-turn GRPO, multi-turn은 실패했다고 정직하게 보고</td></tr>
<tr><td>153</td><td><a href='https://arxiv.org/abs/2612.14464'>REFILL: Post-Answer Cache Completion with Pixel Pre-Pruning for Efficient Multi-Turn Vision-Language Models</a></td><td>45</td><td>2</td><td>Multimodal</td><td>multi-turn VLM에서 pruned KV cache를 post-answer로 보완하는 효율 추론, training-free</td></tr>
<tr><td>154</td><td><a href='https://arxiv.org/abs/2612.14890'>One More Step Makes a Difference: Trajectory Shaping via In-Context Self-Guidance for LLM Reinforcement Learning</a></td><td>45</td><td>2</td><td>RL</td><td>모든 rollout 실패 시 zero advantage를 policy 자체 draft로 보완하는 GRPO 변형임. LLM RL 일반 기법이나 FrozenLake·BFCL 위주임</td></tr>
<tr><td>155</td><td><a href='https://arxiv.org/abs/2612.14244'>Diffusion Test-Time Scaling via Memory-Induced Sampling and Detail-Sensitive Reward</a></td><td>45</td><td>1</td><td>Generative</td><td>diffusion test-time scaling에 retrieval noise proposal과 detail reward 추가, 이미지 생성 한정</td></tr>
<tr><td>156</td><td><a href='https://arxiv.org/abs/2612.14065'>Which Way Does the Bias Go? The Implied Objectives of Reward-Dependent Sampling in RLVR</a></td><td>45</td><td>1</td><td>RL</td><td>RLVR의 reward-dependent sampling이 만드는 목적함수를 이론으로 분석함. 이론이 명확하나 수학 추론 LLM 설정임</td></tr>
<tr><td>157</td><td><a href='https://arxiv.org/abs/2612.15310'>Activation Steering and the Dynamics of Language Model Sampling</a></td><td>45</td><td>1</td><td>NLP</td><td>activation steering의 ODE 이론 분석이 엄밀하나 one-layer 모델 검증에 그침</td></tr>
<tr><td>158</td><td><a href='https://arxiv.org/abs/2612.15466'>Proof or Hack? Hacks are Contagious, Intelligence is Less So</a></td><td>45</td><td>1</td><td>AI</td><td>hack의 transferability로 verifier 우회를 탐지하는 D2 Test임. 새 관점이나 수학 증명 환경에 한정됨</td></tr>
<tr><td>159</td><td><a href='https://arxiv.org/abs/2612.14348'>Balanced Population Evolution for Coordinated Teamplay in Multi-Agent Robot Soccer</a></td><td>44</td><td>6</td><td>RL</td><td>population pruning과 메시지 집계를 더한 MARL 개선, 축구 도메인 incremental함</td></tr>
<tr><td>160</td><td><a href='https://arxiv.org/abs/2612.14151'>From a Rider&#x27;s Manual to Riding Like a Pro: Skill-Retaining Reinforcement Learning for a Humanoid on a Self-Balancing Wheel</a></td><td>42</td><td>5</td><td>RL</td><td>자기균형 휠 휴머노이드 단일 seed 시뮬레이션, 보존 필터 미실행으로 증거 약함</td></tr>
<tr><td>161</td><td><a href='https://arxiv.org/abs/2612.13862'>CHOP: Convex Hierarchies for Optimal Partitioning</a></td><td>42</td><td>4</td><td>3D Vision</td><td>시뮬레이터용 convex decomposition의 계층+DP 접근이 깔끔하나 조작 연결은 간접적</td></tr>
<tr><td>162</td><td><a href='https://arxiv.org/abs/2612.14280'>LoFA-T2T2M: Language-only Format Alignment for Controllable Text-to-Motion Generation</a></td><td>42</td><td>3</td><td>Generative</td><td>읽을 수 있는 Action Language로 text-to-motion을 추론+실행으로 분리, 정량 근거 약함</td></tr>
<tr><td>163</td><td><a href='https://arxiv.org/abs/2612.14088'>PCMF: Turning Visual Context into Persistent Evidence with Surprise-Adaptive Memory</a></td><td>42</td><td>2</td><td>Multimodal</td><td>surprise 기반 persistent memory로 긴 visual token 활용을 개선하나 caption 지표 중심 개선</td></tr>
<tr><td>164</td><td><a href='https://arxiv.org/abs/2612.14514'>DipMem: Hour-Scale Narrative Video Generation via Text-Guided Retrieval of Diversity-Preserving Memory</a></td><td>42</td><td>2</td><td>Video</td><td>AR video diffusion에 shot memory와 LLM 검색을 붙인 training-free 장편 생성</td></tr>
<tr><td>165</td><td><a href='https://arxiv.org/abs/2612.14741'>DiffNeuron: Decoding Latent Differential Knowledge in Vision Foundation Models</a></td><td>42</td><td>2</td><td>CV</td><td>사전학습 모델 뉴런에서 anomaly·change 공통 차분 지식을 찾는 분석, 흥미로우나 응용 폭 좁음</td></tr>
<tr><td>166</td><td><a href='https://arxiv.org/abs/2612.15097'>WeMM-Embedding-Omni: Pushing the Embedding Frontier Across Modalities, Tasks, and Scales</a></td><td>42</td><td>2</td><td>Multimodal</td><td>omnimodal embedding 모델 패밀리의 기술 리포트임. scale-up과 벤치마크 중심임</td></tr>
<tr><td>167</td><td><a href='https://arxiv.org/abs/2612.14636'>Scaling Trajectory Evolution for Long-Horizon Search Agents</a></td><td>42</td><td>2</td><td>NLP</td><td>cross-trajectory graph로 continuation 지점을 골라 trajectory를 합성하는 G-RFT임. long-horizon agent 학습과 닿지만 평균 2~2.6점 개선으로 폭이 작음</td></tr>
<tr><td>168</td><td><a href='https://arxiv.org/abs/2612.14282'>Anymotion: A Dataset, Benchmark, and Baseline for Controllable Human Motion Editing</a></td><td>42</td><td>2</td><td>Video</td><td>1M 규모 human motion editing 데이터셋과 skeleton CoT 생성임. 데이터 기여가 크나 생성 응용임</td></tr>
<tr><td>169</td><td><a href='https://arxiv.org/abs/2612.14993'>OPSDM: On-policy self-distillation for personalized agent memory via dual-perspective supervision</a></td><td>42</td><td>2</td><td>RL</td><td>agent memory 구축을 chunk 단위 on-policy self-distillation으로 학습함. memory 관리 학습이 흥미로우나 대화 개인화 한정임</td></tr>
<tr><td>170</td><td><a href='https://arxiv.org/abs/2612.13771'>Async Attention</a></td><td>42</td><td>1</td><td>LG</td><td>attention을 비동기화해 장문 디코딩 지연을 줄임. 효율 추론 방법이나 로봇 연결 약함</td></tr>
<tr><td>171</td><td><a href='https://arxiv.org/abs/2612.14007'>A Deconfounded Memory Mechanism for Machine Learning Engineer Agent Systems</a></td><td>42</td><td>1</td><td>LG</td><td>ML 엔지니어 에이전트의 메모리에서 counterfactual probing으로 confounded 결과를 분리함. memory와 counterfactual 아이디어는 있으나 LLM 에이전트 도메인임</td></tr>
<tr><td>172</td><td><a href='https://arxiv.org/abs/2612.14220'>TIPBO: TabPFN-Informed Priors for High-Dimensional Bayesian Optimization</a></td><td>42</td><td>1</td><td>LG</td><td>고차원 BO 벤치마크 confound를 지적하고 TabPFN prior를 도입함. 재평가는 설득력 있으나 로봇과 거리가 멂</td></tr>
<tr><td>173</td><td><a href='https://arxiv.org/abs/2612.14356'>Koopman Flow Maps: Mode Structure for Flow Map Matching</a></td><td>42</td><td>1</td><td>LG</td><td>Koopman 모드 분해로 flow map을 구조화함. 이론은 정돈되나 이미지 생성 한정이고 로봇 무관함</td></tr>
<tr><td>174</td><td><a href='https://arxiv.org/abs/2612.14374'>Bridging the Gap between Theory of Mind and Action in LLMs</a></td><td>42</td><td>1</td><td>NLP</td><td>LLM의 ToM 추론과 행동 사이 격차를 벤치마크로 분석함. 추론과 행동의 불일치를 보이나 로봇은 아님</td></tr>
<tr><td>175</td><td><a href='https://arxiv.org/abs/2612.15174'>Separating Ambiguity from Ignorance: Explaining Data Influence by Uncertainty Reduction</a></td><td>42</td><td>1</td><td>LG</td><td>data attribution을 aleatoric/epistemic으로 분해한 이론적 시도는 참신하나 로봇 연결 약함</td></tr>
<tr><td>176</td><td><a href='https://arxiv.org/abs/2612.14712'>Direct Mixture Optimization: Your Looped Language Model is Secretly a Finite Mixture Model</a></td><td>42</td><td>1</td><td>LG</td><td>looped LM을 finite mixture로 보고 NLL을 직접 최적화하는 DMO임. 관점은 깔끔하나 80M~135M 소규모 검증이고 robotics 무관함</td></tr>
<tr><td>177</td><td><a href='https://arxiv.org/abs/2612.15445'>Training LLMs to Guide Research by Studying AI Research Papers</a></td><td>42</td><td>1</td><td>RL</td><td>논문에서 연구 결정 과제를 뽑아 rubric 보상 RL로 연구 가이드 LLM을 학습함. 아이디어 좋으나 평가가 간접적임</td></tr>
<tr><td>178</td><td><a href='https://arxiv.org/abs/2612.14481'>Text-to-Image Diffusion Distillation with Conditional Attraction and Marginal Repulsion</a></td><td>42</td><td>0</td><td>Generative</td><td>DMD 대비 auxiliary 모델 없이 few-step 증류, 학습 시간 80% 절감, 이미지 생성 한정</td></tr>
<tr><td>179</td><td><a href='https://arxiv.org/abs/2612.14590'>Finding a Reference in the Reference-Free: Revealing Image Quality through Diffusion Inversion Gaussianity</a></td><td>42</td><td>0</td><td>Generative</td><td>diffusion inversion latent의 Gaussianity로 no-reference 화질을 재는 발견, 로봇 무관</td></tr>
<tr><td>180</td><td><a href='https://arxiv.org/abs/2612.15428'>$π^2$-Flow: Analyzing and Improving $π$-Flow</a></td><td>42</td><td>0</td><td>LG</td><td>diffusion few-step distillation의 π-Flow 개선임. 방법론은 탄탄하나 로봇 무관함</td></tr>
<tr><td>181</td><td><a href='https://arxiv.org/abs/2612.14811'>The Shelf Life of LLM Findings</a></td><td>42</td><td>0</td><td>NLP</td><td>LLM 연구 결과 50건의 시간 경과 재검증임. 재현성 관점에서 가치 있으나 로보틱스와 무관함</td></tr>
<tr><td>182</td><td><a href='https://arxiv.org/abs/2612.14329'>Improving Obstacle Avoidance in NoMaD: Training-Free and Expert-Guided Fine-Tuning</a></td><td>40</td><td>6</td><td>Navigation</td><td>NoMaD 장애물 회피 분석과 두 개선법, CARLA 소규모 trial이고 기여가 작음</td></tr>
<tr><td>183</td><td><a href='https://arxiv.org/abs/2612.14616'>Unified Grasp Planning: Feasibility-Aware Refinement for Dexterous Grasping</a></td><td>40</td><td>6</td><td>Grasping</td><td>DexGraspNet 에너지에 도달 가능성 제약을 더한 refinement, 개선폭 작고 저자도 효과 분리 못함</td></tr>
<tr><td>184</td><td><a href='https://arxiv.org/abs/2612.15111'>AGX Cave: A Physics-Based Learning Framework for Autonomous Heavy Machinery and Mobile Robots</a></td><td>40</td><td>6</td><td>Simulation</td><td>AGX 기반 로봇 학습 환경 프레임워크, 도구·인프라 기여로 방법론 novelty 약함</td></tr>
<tr><td>185</td><td><a href='https://arxiv.org/abs/2612.14306'>WOLF: Monocular Visual-Wheel Odometry with SE(3)-Lifted Wheel Motion using Foundation Model-based Ground Surface Estimation</a></td><td>40</td><td>4</td><td>Navigation</td><td>wheel odometry에 지면 법선 추정 결합한 localization 개선, 주제 거리 있고 개선 제한적임</td></tr>
<tr><td>186</td><td><a href='https://arxiv.org/abs/2612.15254'>A Benchmark for Zero-Shot Temporal Action Detection with Multimodal Large Language Models</a></td><td>40</td><td>4</td><td>Video</td><td>MLLM zero-shot temporal action detection 벤치마크와 데이터셋, 분석 위주로 robot 직접 연관 약함</td></tr>
<tr><td>187</td><td><a href='https://arxiv.org/abs/2612.14630'>Conditioning on Control: A Latent World Model for Cross-Plant Anomaly Detection</a></td><td>40</td><td>3</td><td>World Model</td><td>제어 조건부 latent world model을 공장 간 이상 탐지로 전이, 평가 프로토콜만 명시하고 결과 없음</td></tr>
<tr><td>188</td><td><a href='https://arxiv.org/abs/2612.14383'>Forecast-Guided Interaction Forces for Crowd Simulation</a></td><td>40</td><td>3</td><td>LG</td><td>궤적 예측과 TTC로 군중 상호작용 힘을 만드는 군중 시뮬레이션임. 예측 기반 예상 행동이 사회적 내비게이션과 닿으나 시뮬레이션 한정임</td></tr>
<tr><td>189</td><td><a href='https://arxiv.org/abs/2612.15094'>A Structure-Aware Gradient Conflict Mitigation Framework for Parameter Sharing in Multi-Agent Reinforcement Learning</a></td><td>40</td><td>3</td><td>RL</td><td>MARL parameter sharing의 gradient conflict를 레이어와 텐서 수준에서 완화함. 분석은 있으나 benchmark 개선 중심임</td></tr>
<tr><td>190</td><td><a href='https://arxiv.org/abs/2612.15134'>Scorer-Constrained Residual Feature Adaptation for LiDAR Out-of-Distribution Detection</a></td><td>40</td><td>3</td><td>3D Vision</td><td>LiDAR OOD 탐지용 scorer 고정 residual 적응임. 주행 안전과 맞고 semantic 성능을 유지하나 module 추가 수준임</td></tr>
<tr><td>191</td><td><a href='https://arxiv.org/abs/2612.15207'>Rank Directions Matter: Retaining, Reallocating, and Reactivating LoRA Directions for Continual Learning</a></td><td>40</td><td>3</td><td>LG</td><td>continual LoRA 방향 재배치는 continual 학습 관점에서 의미 있으나 benchmark 위주임</td></tr>
<tr><td>192</td><td><a href='https://arxiv.org/abs/2612.13820'>PsyPhys-Bench: Can Vision-Language Models Perceive Psychological and Physiological States from Faces?</a></td><td>40</td><td>2</td><td>Multimodal</td><td>VLM의 생리 신호 인지 benchmark와 진단은 탄탄하나 로봇 주제와 거리 있음</td></tr>
<tr><td>193</td><td><a href='https://arxiv.org/abs/2612.13981'>OmniHMR: Non-parametric Human Mesh Recovery across Ages and Anatomies</a></td><td>40</td><td>2</td><td>3D Vision</td><td>vertex 직접 예측 HMR로 영유아·사지결손 대응, 유용하나 로봇과 거리 있음</td></tr>
<tr><td>194</td><td><a href='https://arxiv.org/abs/2612.14283'>Non-Stationary Multi-Armed Bandit Algorithms with Time Series Foundation Models</a></td><td>40</td><td>2</td><td>RL</td><td>시계열 foundation model로 non-stationary bandit을 튜닝 없이 푼다는 단순 접근임. 워크숍 수준임</td></tr>
<tr><td>195</td><td><a href='https://arxiv.org/abs/2612.14195'>Q-Compass: Quality-Anchored Self-Distilled Policy Optimization for Image Quality Assessment</a></td><td>40</td><td>1</td><td>RL</td><td>label-conditioned teacher로 GRPO 탐색을 안내하는 IQA 학습, 응용 한정</td></tr>
<tr><td>196</td><td><a href='https://arxiv.org/abs/2612.14545'>Score Frames, Select Tokens: Question-Weighted Cross-Frame Token Coverage for Video Large Language Models</a></td><td>40</td><td>1</td><td>Video</td><td>frame 점수와 token 선택을 분리한 training-free 비디오 token 압축, 효율 개선</td></tr>
<tr><td>197</td><td><a href='https://arxiv.org/abs/2612.15029'>One Point of View: Evaluative Homogenization of Pictorial Space in Vision-Language Models</a></td><td>40</td><td>1</td><td>Multimodal</td><td>VLM의 회화 원근 평가에서 문화적 편향을 분석한 연구임. 흥미로우나 로봇과 거리가 멂</td></tr>
<tr><td>198</td><td><a href='https://arxiv.org/abs/2612.13763'>Can AI Agents Repair Patient World Models?</a></td><td>40</td><td>1</td><td>LG</td><td>AI 에이전트가 환자 world model 가중치를 고칠 수 있는지 평가함. 모델 수정 후 미질문 영역 검증이라는 관점은 흥미로우나 의료 시뮬레이션임</td></tr>
<tr><td>199</td><td><a href='https://arxiv.org/abs/2612.14415'>ProofKV: Compiling Complete Evidence Chains into Reusable KV Memory for Structured-Evidence QA</a></td><td>40</td><td>1</td><td>NLP</td><td>multi-hop QA용으로 증거 사슬 단위로 KV memory를 구성해 재사용함. 완전한 chain 보존이라는 관점은 타당하나 QA 한정임</td></tr>
<tr><td>200</td><td><a href='https://arxiv.org/abs/2612.14954'>Steering by Osmosis: Implicit LLM Behavior Steering through Context</a></td><td>40</td><td>1</td><td>NLP</td><td>persona vector를 따라 greedy로 고른 일반 예시 5~10개가 행동을 조종함을 16개 설정 중 15개에서 보임. 흥미로운 현상이나 robotics 연결 약함</td></tr>
<tr><td>201</td><td><a href='https://arxiv.org/abs/2612.15230'>Rethinking Search Agents Beyond Weights: Harness Evolution via Recursive Self-Improvement</a></td><td>40</td><td>1</td><td>AI</td><td>search agent harness를 층별로 자기개선함. 실패 귀인 설계는 흥미로우나 웹 검색 한정임</td></tr>
<tr><td>202</td><td><a href='https://arxiv.org/abs/2612.15488'>On the science of autonomous research and discovery I</a></td><td>40</td><td>1</td><td>AI</td><td>자율 연구 multiagent 시스템의 continual learning·diversity·speedup을 이론과 실험으로 분해함. 틀은 흥미로우나 로보틱스와 거리 있음</td></tr>
<tr><td>203</td><td><a href='https://arxiv.org/abs/2612.14441'>Decoupling Preconditioning from Prioritization: Covariance-Aligned Flow Matching for Representation Autoencoders</a></td><td>40</td><td>0</td><td>LG</td><td>RAE latent의 covariance 정렬 flow matching임. 분석은 깔끔하나 이미지 생성 한정임</td></tr>
<tr><td>204</td><td><a href='https://arxiv.org/abs/2612.14008'>Targeted Identification of Spatially Varying Mechanical Parameters in Deformable Linear Objects</a></td><td>38</td><td>6</td><td>Manipulation</td><td>Cosserat rod 파라미터 식별 방법으로 기술적으로 탄탄하나 학습 중심 주제와 거리 있음</td></tr>
<tr><td>205</td><td><a href='https://arxiv.org/abs/2612.14810'>Tube Certified Motion Planning with Bounded Disturbances via Graphs of Convex Sets</a></td><td>38</td><td>5</td><td>Planning</td><td>GCS 기반 tube certified planning, 이론적 보장은 있으나 시뮬레이션 한정이고 learning 연관 약함</td></tr>
<tr><td>206</td><td><a href='https://arxiv.org/abs/2612.14907'>RectifiedSF: Mamba-Fused Rectified Flow for Point Cloud Scene Flow Estimation</a></td><td>38</td><td>4</td><td>3D Vision</td><td>LiDAR scene flow에 rectified flow와 Mamba 적용, 합성 데이터 학습으로 KITTI SOTA이나 incremental</td></tr>
<tr><td>207</td><td><a href='https://arxiv.org/abs/2612.15125'>UniIO: Unified Cross-Platform Inertial Odometry via Self-Supervised Motion Representation Learning</a></td><td>38</td><td>4</td><td>Odometry</td><td>self-supervised IMU 표현으로 cross-platform inertial odometry, 오차 감소는 크나 odometry 한정 incremental</td></tr>
<tr><td>208</td><td><a href='https://arxiv.org/abs/2612.14477'>HeteroGS : Heterogeneous GPU-DLA Acceleration for Real-Time 3D Gaussian Splatting on Edge Devices</a></td><td>38</td><td>4</td><td>3D Vision</td><td>Jetson에서 GPU-DLA 이종 가속으로 3DGS 렌더링을 2.76배 빠르게 함. 엣지 배포 엔지니어링이나 3DGS 관련성 있음</td></tr>
<tr><td>209</td><td><a href='https://arxiv.org/abs/2612.14939'>GDGC: Improving Multi-Scene Absolute Pose Regression via Gaussian-Guided Dynamic Graph Construction</a></td><td>38</td><td>3</td><td>3D Vision</td><td>absolute pose regression에 graph module을 추가한 incremental 개선임. 재측위에는 쓰이나 기여가 작음</td></tr>
<tr><td>210</td><td><a href='https://arxiv.org/abs/2612.15103'>Learning Potential-Only Hamiltonian Neural Networks from Position-Only Data</a></td><td>38</td><td>3</td><td>LG</td><td>위치만 관측해 potential만 학습하는 Hamiltonian NN임. 동역학 학습 아이디어이나 장난감 시스템임</td></tr>
<tr><td>211</td><td><a href='https://arxiv.org/abs/2612.13988'>CropCode: Inverse Procedural Modeling of Occluded Row Crop Geometry from Sparse Multimodal Field Observations</a></td><td>38</td><td>2</td><td>3D Vision</td><td>절차적 모델 역추정으로 작물 형상 복원, 농업 특화이고 가림 처리는 참신</td></tr>
<tr><td>212</td><td><a href='https://arxiv.org/abs/2612.14184'>PUG: Prior-Guided Anisotropy for Expressive 3D Gaussian Human Avatars</a></td><td>38</td><td>1</td><td>3D Vision</td><td>LBS prior로 3DGS avatar의 anisotropy를 유도하는 개선이고 아바타 한정</td></tr>
<tr><td>213</td><td><a href='https://arxiv.org/abs/2612.14313'>DeSMo: Unlocking the Potential of Image Data for Video DiTs via Decoupling Subject-Motion</a></td><td>38</td><td>1</td><td>Video</td><td>image pair로 reference 조건을 배우고 motion은 분리하는 S2V 학습, 1.3B 모델 지표 개선</td></tr>
<tr><td>214</td><td><a href='https://arxiv.org/abs/2612.14373'>StreamST: Real-Time Streaming Space-Time Video Super-Resolution with Diffusion Models</a></td><td>38</td><td>1</td><td>Video</td><td>스트리밍 diffusion STVSR 1080p 48FPS 실시간, 엔지니어링 성격이나 속도 개선 큼</td></tr>
<tr><td>215</td><td><a href='https://arxiv.org/abs/2612.14465'>VisualDecision: Stability of Visual Decision Models</a></td><td>38</td><td>1</td><td>Multimodal</td><td>시각 변형에 대한 결정 안정성 benchmark이고 정확도에 가려진 correctness 변동을 보임</td></tr>
<tr><td>216</td><td><a href='https://arxiv.org/abs/2612.14253'>Variance-Aware Sequence Policy Optimization</a></td><td>38</td><td>1</td><td>RL</td><td>VLM 추론 RL에서 분산 인지 비대칭 clipping을 제안함. 수학 시각 추론 벤치마크 개선 중심임</td></tr>
<tr><td>217</td><td><a href='https://arxiv.org/abs/2612.14640'>Measured Intervention Value Depends on the Evaluation Setting: Attribution in Discriminative VLM Hallucination Benchmarks</a></td><td>38</td><td>1</td><td>Multimodal</td><td>VLM hallucination 개입의 정보 가치를 평가 설정별로 분석함. 평가 엄밀성 기여이나 로봇 무관함</td></tr>
<tr><td>218</td><td><a href='https://arxiv.org/abs/2612.13756'>SeaMem: Structured Evidence Access for Long-Term Agent Memory</a></td><td>38</td><td>1</td><td>NLP</td><td>agent 장기 memory를 evidence access로 재정의하고 long-context 대비 이득, robot memory와 개념 연결은 약함</td></tr>
<tr><td>219</td><td><a href='https://arxiv.org/abs/2612.14376'>AuthorityKV: Preventing Authority Reversals in KV-Cache Compression</a></td><td>38</td><td>1</td><td>NLP</td><td>KV-cache 압축이 instruction 우선순위를 뒤집는 문제를 정의하고 training-free 규칙으로 91~100% 제거함. 문제 설정은 새롭지만 robotics 연결 약함</td></tr>
<tr><td>220</td><td><a href='https://arxiv.org/abs/2612.14003'>RubricShift: How Observing Outputs Changes Visual Generation Evaluation</a></td><td>38</td><td>1</td><td>Multimodal</td><td>생성 평가에서 output 관측 후 rubric이 바뀌는 정도를 사람 연구로 측정함. 평가 방법론 시사점은 있으나 로보틱스와 거리 있음</td></tr>
<tr><td>221</td><td><a href='https://arxiv.org/abs/2612.14034'>ParetoPush: Expanding the Accuracy-Efficiency Frontier of Search Agents Beyond Their Natural Rollouts</a></td><td>38</td><td>1</td><td>RL</td><td>search agent 경로 내 최적 정지 지점을 token 단위로 distill하는 RL 보상임. 아이디어는 흥미로우나 QA 에이전트 한정임</td></tr>
<tr><td>222</td><td><a href='https://arxiv.org/abs/2612.14864'>Recursive Self-Improvement of Large Language Models: A Meta-Analysis</a></td><td>38</td><td>1</td><td>LG</td><td>LLM 재귀적 self-improvement 55개 연구 메타분석임. 체계적이나 수학·코드 벤치마크 한정임</td></tr>
<tr><td>223</td><td><a href='https://arxiv.org/abs/2612.15347'>EvoHint: Evolving Agent Harnesses through a Learnable Hint Generator</a></td><td>38</td><td>1</td><td>RL</td><td>agent와 hint generator를 함께 학습하고 memory로 hint를 재사용함. Search-QA·WebShop에서 최대 5.6퍼센트포인트 향상이나 LLM RL 범위임</td></tr>
<tr><td>224</td><td><a href='https://arxiv.org/abs/2612.14094'>RadTrace: Probing Medical Visual Reasoning Across Space and Time</a></td><td>38</td><td>0</td><td>Multimodal</td><td>의료 종단 사례 일관성 benchmark로 진단-완전성 격차를 보이나 의료 한정</td></tr>
<tr><td>225</td><td><a href='https://arxiv.org/abs/2612.15258'>Motion Tubes: Spatiotemporal Control for Steering Speech-driven Human Video</a></td><td>38</td><td>0</td><td>Video</td><td>음성 기반 인물 비디오의 motion tube 제어임. 생성 응용이고 로봇 무관함</td></tr>
<tr><td>226</td><td><a href='https://arxiv.org/abs/2612.14224'>Is Bias-Free Architecture Really Free?</a></td><td>38</td><td>0</td><td>LG</td><td>bias-free 구조가 shared 활성 벡터를 쓴다는 분석과 양자화 보정임. LLM 구조 분석이고 로봇 무관함</td></tr>
<tr><td>227</td><td><a href='https://arxiv.org/abs/2612.14305'>Price, Don&#x27;t Erase: An Amplitude Budget That Generalizes Per-Token Normalization</a></td><td>38</td><td>0</td><td>LG</td><td>amplitude budget으로 per-token normalization을 일반화해 outlier를 줄임. LLM 양자화 분석이고 로봇 무관함</td></tr>
<tr><td>228</td><td><a href='https://arxiv.org/abs/2612.14433'>Same Checkpoint, Different Verdict: An Audit of How Forgetting Is Evaluated</a></td><td>38</td><td>0</td><td>NLP</td><td>unlearning 평가의 증명 책임 문제를 감사함. 평가 방법론 비판이나 로봇 무관함</td></tr>
<tr><td>229</td><td><a href='https://arxiv.org/abs/2612.14924'>OpenFrogNano: Training 4B Coding Agents via Loop RL</a></td><td>38</td><td>0</td><td>RL</td><td>4B 코딩 에이전트를 loop RL로 학습함. 오픈소스 재현성은 좋으나 로봇 무관함</td></tr>
<tr><td>230</td><td><a href='https://arxiv.org/abs/2612.15377'>SpectroBench: Can Vision-Language Models Read and Draw Voice?</a></td><td>38</td><td>0</td><td>Multimodal</td><td>VLM의 spectrogram 읽기·그리기 benchmark라 흥미롭지만 평가 위주이고 로봇 연결 없음</td></tr>
<tr><td>231</td><td><a href='https://arxiv.org/abs/2612.14281'>SLA-TriMix: A RoboSynChallenge Technical Report</a></td><td>36</td><td>7</td><td>Manipulation</td><td>챌린지 기술 보고서로 기존 π0.5 파이프라인 조합이며 novelty 낮음</td></tr>
<tr><td>232</td><td><a href='https://arxiv.org/abs/2612.14470'>Hierarchical Central Pattern Generators for Zero-Shot Multi-Task Transfer of Evolved Morphologies and Controllers</a></td><td>36</td><td>5</td><td>Evolutionary Robotics</td><td>CPG 계층 구조 morphology 전이로 고전적 접근이고 학습 관련성 낮음</td></tr>
<tr><td>233</td><td><a href='https://arxiv.org/abs/2612.15158'>RePhase Forcing: Training-Free Long Video Generation via Temporal RoPE Rephasing</a></td><td>36</td><td>1</td><td>Video</td><td>RoPE rephasing으로 장기 비디오 생성 일관성을 올리는 training-free 기법임. 작은 모듈 수준임</td></tr>
<tr><td>234</td><td><a href='https://arxiv.org/abs/2612.15336'>Rethinking Calibration for Vision-Language Model Weight Pruning: Source Selection, Stream Design, and Module-Specific Sensitivity</a></td><td>36</td><td>1</td><td>Multimodal</td><td>VLM pruning의 calibration 데이터 설계 실증 연구임. 효율성 분석이나 로봇 연결 약함</td></tr>
<tr><td>235</td><td><a href='https://arxiv.org/abs/2612.14333'>Emotion Activation Steering Across Languages: Shared Geometry, Coherence, Transfer and Side Effects</a></td><td>36</td><td>1</td><td>NLP</td><td>LLM emotion steering의 다국어 전이를 5개 모델로 체계 분석함. 꼼꼼하나 robotics와 무관하고 분석 위주임</td></tr>
<tr><td>236</td><td><a href='https://arxiv.org/abs/2612.14564'>Residual Thinking Injection: Rethinking Soft Token Signals for LLM Reasoning Enhancement</a></td><td>36</td><td>0</td><td>NLP</td><td>soft token 차분을 residual에 주입해 추론 향상함. training-free이나 작은 기법임</td></tr>
<tr><td>237</td><td><a href='https://arxiv.org/abs/2612.14915'>Scaling Latent Width: Dynamic-Width Looped Transformers for Non-Monotonic Constraint Satisfaction</a></td><td>36</td><td>0</td><td>LG</td><td>looped transformer에 latent width 축을 추가해 test-time 계산을 확장함. 초록 정보 적고 제약 만족 합성 과제 한정으로 보임</td></tr>
<tr><td>238</td><td><a href='https://arxiv.org/abs/2612.15255'>Soft Aerial Grasping with GP-Corrected Constant-Curvature Whole Body Planning</a></td><td>35</td><td>5</td><td>Aerial Manipulation</td><td>soft arm UAV grasp를 IK+RRT*+NMPC+GP 보정으로 구성, 고전적 조합이고 SITL 위주</td></tr>
<tr><td>239</td><td><a href='https://arxiv.org/abs/2612.14393'>Adaptive Policy Orchestration Across Temporal Boundaries in BVR Air-Combat Simulation</a></td><td>35</td><td>3</td><td>RL</td><td>BVR 공중전 시뮬레이션에서 policy orchestration 시점 비교임. 멀티에이전트 제어이나 도메인 특수함</td></tr>
<tr><td>240</td><td><a href='https://arxiv.org/abs/2612.14645'>PIGS: Sparse-View Urban Asset Mining with Pretrained Geometry and Promptable Segmentation</a></td><td>35</td><td>2</td><td>3D Vision</td><td>희소 항공 영상에서 pretrained 모델 조합으로 도시 asset 마이닝, 조합 파이프라인</td></tr>
<tr><td>241</td><td><a href='https://arxiv.org/abs/2612.14570'>High-Probability Global Convergence of Stochastic PPO-Clip with Regularized Policy Objectives</a></td><td>35</td><td>2</td><td>RL</td><td>PPO-Clip의 stochastic high-probability 수렴을 tabular softmax에서 증명함. 이론 기여이나 설정이 단순함</td></tr>
<tr><td>242</td><td><a href='https://arxiv.org/abs/2612.14716'>Topology-Aware Skein Transformers for Branching Connectivity Inference and Occluded Tree Reconstruction from 3D Point Clouds</a></td><td>35</td><td>2</td><td>3D Vision</td><td>가려진 나무 가지 연결을 point cloud에서 추론하는 topology 모델임. 식물 도메인 특화이고 개선폭이 작음</td></tr>
<tr><td>243</td><td><a href='https://arxiv.org/abs/2612.13794'>2D Gaussian Splatting for Semantic Segmentation via Discrete-to-Continuous Representation toward Boundary-Preserving Feature Upsampling</a></td><td>35</td><td>1</td><td>CV</td><td>2DGS 기반 segmentation feature upsampling이나 module 추가 수준이고 로보틱스 연결 약함</td></tr>
<tr><td>244</td><td><a href='https://arxiv.org/abs/2612.14091'>CompActAD: Composition-Activated Nearest-Neighbor Matching for Language-Free Few-Shot Visual Anomaly Detection</a></td><td>35</td><td>1</td><td>CV</td><td>language-free few-shot 이상 탐지에 bag-of-visual-words 게이트 추가, incremental</td></tr>
<tr><td>245</td><td><a href='https://arxiv.org/abs/2612.14144'>What Does a Frozen Encoder Cost? A Paired, In-Domain Test of Language Adaptation on Child Head-Camera Video</a></td><td>35</td><td>1</td><td>Multimodal</td><td>아동 head-camera 영상에서 frozen 대 adapt 통제 비교, 엄밀하나 로봇 무관</td></tr>
<tr><td>246</td><td><a href='https://arxiv.org/abs/2612.14474'>Parameter Efficient Domain Adaptive Object Detection via Noise-Guided Layer Selection</a></td><td>35</td><td>1</td><td>CV</td><td>noise 안정성으로 fine-tuning 층을 고르는 DAOD, 파라미터 98% 절감은 실용적이나 incremental</td></tr>
<tr><td>247</td><td><a href='https://arxiv.org/abs/2612.14655'>SeeChem: A Diagnostic Benchmark for 3D Chemical Reasoning in Vision-Language Models</a></td><td>35</td><td>1</td><td>Multimodal</td><td>VLM의 3D 분자 추론 진단 benchmark, 단계별 실패 분석은 유익하나 화학 한정</td></tr>
<tr><td>248</td><td><a href='https://arxiv.org/abs/2612.14662'>EpisodicBench: Do Multimodal Embedding Models Really Understand Videos?</a></td><td>35</td><td>1</td><td>Video</td><td>에피소드 질의 기반 video retrieval benchmark, 평가 기여 위주</td></tr>
<tr><td>249</td><td><a href='https://arxiv.org/abs/2612.14925'>DIFFSCHED: Closed-Loop Semantic Computation Scheduling for Efficient Compositional Text-to-Image Generation</a></td><td>35</td><td>1</td><td>Generative</td><td>closed-loop로 denoiser 연산을 스케줄링해 T2I 구성 정확도 유지하며 42~56% 절감, inference-time 관점이나 이미지 한정</td></tr>
<tr><td>250</td><td><a href='https://arxiv.org/abs/2612.14931'>Lock the Start, Soften the Rest: Split-Position Knowledge Distillation for Input-Free Continual Learning</a></td><td>35</td><td>1</td><td>LG</td><td>입력 없이 출력 prototype만 저장하는 continual learning임. 설정이 좁음</td></tr>
<tr><td>251</td><td><a href='https://arxiv.org/abs/2612.14930'>ChartEvidence: When a Chart No Longer Determines the Answer</a></td><td>35</td><td>1</td><td>Multimodal</td><td>VLM이 chart 근거가 사라져도 답을 지어냄을 intervention으로 진단함. 분석은 명확하나 표본이 작고 chart 한정임</td></tr>
<tr><td>252</td><td><a href='https://arxiv.org/abs/2612.15110'>JevPTS: Prefill Time Scaling for System-1 Decision Models</a></td><td>35</td><td>1</td><td>LG</td><td>System-1 결정 모델에서 입력 재읽기로 prefill time scaling을 함. test-time scaling 관점은 있으나 특정 벤치마크 한정임</td></tr>
<tr><td>253</td><td><a href='https://arxiv.org/abs/2612.14085'>ReCAST: Long-Horizon Multi-Turn Image Editing via Sequential Resampling</a></td><td>35</td><td>0</td><td>CV</td><td>multi-turn 이미지 편집 drift 완화용 resampling 학습, 데이터와 학습 전략 위주</td></tr>
<tr><td>254</td><td><a href='https://arxiv.org/abs/2612.14621'>Patch-Sheaf Residual Matching for Local-to-Global Coherence in Latent Diffusion Models</a></td><td>35</td><td>0</td><td>Generative</td><td>cellular sheaf residual matching 보조 loss로 latent diffusion 구조 일관성 개선, 이론적 틀은 신선하나 FID 위주</td></tr>
<tr><td>255</td><td><a href='https://arxiv.org/abs/2612.14843'>Multi-Reference Steering of Frozen Image Generators via Learned Feedback and Spatial Composition</a></td><td>35</td><td>0</td><td>Generative</td><td>frozen flow-matching 생성기를 reference별 예측 차이로 steering, 이미지 생성 한정</td></tr>
<tr><td>256</td><td><a href='https://arxiv.org/abs/2612.14953'>LoViS: Low-Resolution Adversarial Views with Full-Resolution Semantics for Robust CLIP</a></td><td>35</td><td>0</td><td>Multimodal</td><td>CLIP adversarial fine-tuning에서 해상도를 분리하는 단순 기법임. 로봇과 무관함</td></tr>
<tr><td>257</td><td><a href='https://arxiv.org/abs/2612.15491'>Let&#x27;s Fail Step by Step: Better Contrastive Distillation with Reliable Worse Teachers</a></td><td>35</td><td>0</td><td>NLP</td><td>수학 추론 contrastive distillation 분석, robotics 무관하고 work in progress임</td></tr>
<tr><td>258</td><td><a href='https://arxiv.org/abs/2612.14222'>From Coupling to Adaptation: Proxy Guided Test-Time Decoding for Masked Diffusion Language Models</a></td><td>35</td><td>0</td><td>NLP</td><td>MDLM unmasking scheduler 분석과 test-time scheduler 선택, 분석은 탄탄하나 robotics 무관</td></tr>
<tr><td>259</td><td><a href='https://arxiv.org/abs/2612.14279'>AtFree: Evidence Selection Before Prefill for Long-Context LLM Inference</a></td><td>35</td><td>0</td><td>NLP</td><td>prefill 전 evidence selection으로 TTFT 단축, 효율 개선이나 robotics 무관</td></tr>
<tr><td>260</td><td><a href='https://arxiv.org/abs/2612.15369'>Learning to Share, Not to Reason: What Recursive Collective Intelligence Teaches LLM Agent Groups</a></td><td>35</td><td>0</td><td>LG</td><td>재귀적 집단 지능이 sharing만 개선하고 reasoning은 그대로임을 분해해 보임. 분석은 깔끔하나 로보틱스와 무관함</td></tr>
<tr><td>261</td><td><a href='https://arxiv.org/abs/2612.14345'>Investigating the Impact of Robot Degree of Redundancy on Learning from Demonstration</a></td><td>34</td><td>6</td><td>LfD</td><td>redundancy가 시연 품질에 미치는 user study로 방법 기여 없고 과제 단순함</td></tr>
<tr><td>262</td><td><a href='https://arxiv.org/abs/2612.15289'>Robust Open Vocabulary Anomaly Segmentation Across Domain and Semantic Shifts</a></td><td>34</td><td>3</td><td>CV</td><td>CLIP 기반 open-vocabulary 이상 분할의 zero-shot 도메인 적응임. 주행 안전과 약하게 연결되고 신규성은 작음</td></tr>
<tr><td>263</td><td><a href='https://arxiv.org/abs/2612.14921'>SG-GRPO: Spatially Guided Group-Relative Policy Optimization for GUI Agents</a></td><td>34</td><td>2</td><td>RL</td><td>GUI agent GRPO에서 bbox 공간 prefix로 보상 분산 확보함. 벤치마크 개선 위주임</td></tr>
<tr><td>264</td><td><a href='https://arxiv.org/abs/2612.15464'>Beyond Motion Copying: Instruction-Guided Character Animation via Instruction Contrast</a></td><td>34</td><td>1</td><td>Video</td><td>텍스트 지시로 캐릭터 애니메이션을 편집함. instruction contrast 아이디어는 있으나 로봇 무관함</td></tr>
<tr><td>265</td><td><a href='https://arxiv.org/abs/2612.14420'>HiDraft: Long Context Speculative Decoding with Hierarchical Drafter KV</a></td><td>34</td><td>1</td><td>LG</td><td>장문 speculative decoding drafter KV 계층화임. 효율 추론이고 로보틱스와 거리 멂</td></tr>
<tr><td>266</td><td><a href='https://arxiv.org/abs/2612.14846'>Monitorability Is Not Portability: Directed Evidence for Runtime Monitor Reuse</a></td><td>34</td><td>1</td><td>AI</td><td>safety monitor 재사용 가능성이 에이전트 변경 시 깨짐을 보임. 실패 검출 관점의 분석이나 LLM agent 한정임</td></tr>
<tr><td>267</td><td><a href='https://arxiv.org/abs/2612.15170'>When Gates Block Context: Faint Visual Inputs in Multimodal Models</a></td><td>34</td><td>1</td><td>Multimodal</td><td>gated LM에서 faint 시각 입력의 gradient 증폭 메커니즘을 분석함. 해석 연구이나 실용 파급 불명확함</td></tr>
<tr><td>268</td><td><a href='https://arxiv.org/abs/2612.15222'>When a Teacher Contradicts Its Own Rules: Rule-Constrained On-Policy Distillation</a></td><td>33</td><td>1</td><td>Multimodal</td><td>규칙 기반 제약으로 on-policy distillation 교정, 아이디어는 있으나 적용 과제가 분류 중심임</td></tr>
<tr><td>269</td><td><a href='https://arxiv.org/abs/2612.14835'>Linguistic Competence as Knowledge of Paradigms: Pattern-Structured Evaluation of LLMs</a></td><td>33</td><td>0</td><td>NLP</td><td>minimal pair 포화를 넘는 paradigm 기반 언어능력 평가를 67개 현상에 적용함. 평가 설계는 의미 있으나 robotics 무관함</td></tr>
<tr><td>270</td><td><a href='https://arxiv.org/abs/2612.14562'>ESIMoF: Embodied Safety-Informed Motion Filtering for Robot Manipulators</a></td><td>32</td><td>5</td><td>Motion Planning</td><td>dual-arm 궤적 필터링 convex 최적화로 고전 방법이고 평가 간단함</td></tr>
<tr><td>271</td><td><a href='https://arxiv.org/abs/2612.14576'>SRCE: Sensor-Relative Context Encoding for Ultra-Sparse LiDAR Object Detection</a></td><td>32</td><td>4</td><td>3D Vision</td><td>초희소 LiDAR 원거리 검출에 sensor-relative context 모듈 추가, 개선폭 작음</td></tr>
<tr><td>272</td><td><a href='https://arxiv.org/abs/2612.14553'>Gaze-Aware VLMs for Object Grounding in Human-Robot Interaction</a></td><td>32</td><td>4</td><td>HRI</td><td>시선 주입 VLM grounding 2쪽 extended abstract로 증거 제한적임</td></tr>
<tr><td>273</td><td><a href='https://arxiv.org/abs/2612.15202'>Contact Mechanics of Highly Deformable and Dynamic Robots via Strain-Based Modeling</a></td><td>32</td><td>4</td><td>Soft Robot Sim</td><td>strain 기반 soft robot 접촉 역학 엔진, 물리 시뮬레이션 기여로 learning 연관 약함</td></tr>
<tr><td>274</td><td><a href='https://arxiv.org/abs/2612.14275'>R2V-LiDARGen: Cross-Embodiment LiDAR Generation from Roadside Infrastructure to Vehicles</a></td><td>32</td><td>3</td><td>Generative</td><td>roadside에서 vehicle LiDAR 생성 프레임워크, 자율주행 데이터 합성이고 개선폭 작음</td></tr>
<tr><td>275</td><td><a href='https://arxiv.org/abs/2612.14218'>A Multifaceted Evaluation Protocol for Training-Free Open-Vocabulary Segmentation</a></td><td>32</td><td>1</td><td>CV</td><td>training-free OVS 평가 프로토콜 정리이고 분석은 유용하나 새 방법 없음</td></tr>
<tr><td>276</td><td><a href='https://arxiv.org/abs/2612.14409'>MapLift: Multi-View Pointmap Prediction from Orthorectified Satellite Imagery</a></td><td>32</td><td>1</td><td>3D Vision</td><td>정사 위성지도에서 건물 pointmap 예측, 위성 도메인 특화</td></tr>
<tr><td>277</td><td><a href='https://arxiv.org/abs/2612.14475'>FociAgent: A Vision-Language Agent that Answers Whole-Slide Requests with Pixel-Grounded Programs</a></td><td>32</td><td>1</td><td>Multimodal</td><td>병리 whole-slide용 program 생성 agent이고 의료 도메인 한정</td></tr>
<tr><td>278</td><td><a href='https://arxiv.org/abs/2612.14535'>Beyond Vertex Interpolation: Mesh-Coupled Residual Appearance for Novel View Synthesis</a></td><td>32</td><td>1</td><td>3D Vision</td><td>MeshSplatting에 residual appearance field를 붙인 NVS 개선, LPIPS 16% 감소하나 incremental</td></tr>
<tr><td>279</td><td><a href='https://arxiv.org/abs/2612.14563'>LoST: Localized Sparse Fine-Tuning for Large-Scale Pre-Trained Models</a></td><td>32</td><td>1</td><td>LG</td><td>구조화된 sparse PEFT 방법임. 일반 fine-tuning 엔지니어링으로 incremental임</td></tr>
<tr><td>280</td><td><a href='https://arxiv.org/abs/2612.15200'>LORE: Learning to Omit Redundant Experts</a></td><td>32</td><td>1</td><td>NLP</td><td>MoE expert pruning 전 적응 학습으로 효율적이나 incremental 성격임</td></tr>
<tr><td>281</td><td><a href='https://arxiv.org/abs/2612.14010'>Improving the Improver: Does Recursive Harness Improvement Emerge in Web Search Agents?</a></td><td>32</td><td>1</td><td>NLP</td><td>web search agent의 recursive harness improvement 검증, 음의 결과 위주이고 robotics 무관</td></tr>
<tr><td>282</td><td><a href='https://arxiv.org/abs/2612.14114'>Preserving Task Principles in Recursive Self-Play</a></td><td>32</td><td>1</td><td>NLP</td><td>self-play에서 principle forgetting 완화(RGSP), LLM 한정 incremental</td></tr>
<tr><td>283</td><td><a href='https://arxiv.org/abs/2612.14237'>Rolling KV Caches for Efficient Streaming Inference of Time-Series Foundation Models</a></td><td>32</td><td>1</td><td>LG</td><td>시계열 foundation model용 rolling KV cache임. 효율 추론 기법이나 도메인 한정임</td></tr>
<tr><td>284</td><td><a href='https://arxiv.org/abs/2612.15271'>Cooperation Bench: Tools Are Easy, People Are Hard</a></td><td>32</td><td>1</td><td>AI</td><td>동료에게 묻고 기다리고 알리는 협업 벤치마크임. 실패 유형 분석은 있으나 LLM 사무 agent 한정임</td></tr>
<tr><td>285</td><td><a href='https://arxiv.org/abs/2612.13760'>SHAPE: Shift-Aware Preference Alignment for Probabilistic Time Series Forecasting</a></td><td>32</td><td>0</td><td>LG</td><td>시계열 예측에 DPO식 preference alignment를 적용함. 로봇 무관함</td></tr>
<tr><td>286</td><td><a href='https://arxiv.org/abs/2612.14239'>Knack: Sample-Efficient On-the-Job Learning for Fixed-Option and Ranking Tasks</a></td><td>32</td><td>0</td><td>LG</td><td>작은 LM이 teacher 라벨로 온라인 학습하는 on-the-job 학습임. 시스템 성격이고 로봇 무관함</td></tr>
<tr><td>287</td><td><a href='https://arxiv.org/abs/2612.14482'>Label-Free Consistency Correction for Weak-to-Strong Generalization</a></td><td>32</td><td>0</td><td>LG</td><td>weak-to-strong에서 label 없이 일관성을 보정하는 이론 파이프라인임. 로봇 무관함</td></tr>
<tr><td>288</td><td><a href='https://arxiv.org/abs/2612.14947'>From Diagnosis to Repair: An Empirical Study of Weight-Space Programming</a></td><td>32</td><td>0</td><td>LG</td><td>LLM이 가중치를 직접 고쳐 신경망을 수리하는 weight-space programming 실증임. MNIST 수준임</td></tr>
<tr><td>289</td><td><a href='https://arxiv.org/abs/2612.14592'>ReDefiNER: Rule-Defined Named Entity Recognition</a></td><td>32</td><td>0</td><td>NLP</td><td>규칙집을 추론 시 편집하는 0.8B NER 모델임. 선택 checkpoint에 test 사용을 밝힌 점은 정직하나 robotics 무관함</td></tr>
<tr><td>290</td><td><a href='https://arxiv.org/abs/2612.15402'>MAPP: Cross-Lingual Transfer through Representation Alignment with Performance-Gap Probing</a></td><td>32</td><td>0</td><td>NLP</td><td>performance-gap probing으로 cross-lingual alignment 신호를 학습함. 다국어 LLM 개선의 작은 방법론임</td></tr>
<tr><td>291</td><td><a href='https://arxiv.org/abs/2612.14471'>Find the Structure, Solve the PDE: Autonomous Reasoning in High Dimensions</a></td><td>32</td><td>0</td><td>AI</td><td>고차원 PDE 구조를 찾는 자율 추론 시스템임. 흥미로우나 로보틱스와 무관함</td></tr>
<tr><td>292</td><td><a href='https://arxiv.org/abs/2612.14102'>Ultralytics Tracker: Online Multi-Object Tracking with Detector-Native Appearance and Motion Uncertainty</a></td><td>30</td><td>3</td><td>CV</td><td>YOLO detector feature 기반 tracker 엔지니어링이고 MOT 지표 개선 위주</td></tr>
<tr><td>293</td><td><a href='https://arxiv.org/abs/2612.15245'>Atosek: Visual-Inertial Tracking of Anonymous LED Constellations with Sub-Centimeter Accuracy</a></td><td>30</td><td>3</td><td>Tracking</td><td>LED constellation visual-inertial tracking, XR 중심의 고전적 기하 방법이고 robot learning 연관 약함</td></tr>
<tr><td>294</td><td><a href='https://arxiv.org/abs/2612.14489'>H2-DETR: Hierarchical Hybrid Vision Transformer for Real-Time Object Detection</a></td><td>30</td><td>2</td><td>CV</td><td>hierarchical hybrid ViT 실시간 detector의 benchmark 개선 위주</td></tr>
<tr><td>295</td><td><a href='https://arxiv.org/abs/2612.14713'>Unleashing SNNs for Object Detection with Time-Modulated Neuron and Dual-Stream Spiking Attention</a></td><td>30</td><td>2</td><td>CV</td><td>spiking neural network 기반 검출기의 뉴런·attention 개선, 에너지 효율 중심</td></tr>
<tr><td>296</td><td><a href='https://arxiv.org/abs/2612.15279'>Coherence Can Mislead: Lifting Evidence for Event-Based Tiny Object Segmentation</a></td><td>30</td><td>2</td><td>CV</td><td>이벤트 카메라 소형 객체 분할 모듈 조합임. 벤치마크 개선 중심임</td></tr>
<tr><td>297</td><td><a href='https://arxiv.org/abs/2612.14653'>CrowdSPH: A Learnable Weakly Compressible SPH Model for Dense Crowd Simulation</a></td><td>30</td><td>2</td><td>LG</td><td>학습형 weakly compressible SPH 군중 시뮬레이션임. 물리 scaffold 학습이 흥미로우나 도메인 한정임</td></tr>
<tr><td>298</td><td><a href='https://arxiv.org/abs/2612.14756'>Data-Driven Diagnosis Model Learning through Discretization and Dependency Extraction</a></td><td>30</td><td>2</td><td>LG</td><td>시계열에서 진단 모델을 자동 학습하는 cyber-physical 고장 진단임. 로봇 failure diagnosis와 약하게 닿으나 기호 추론 중심임</td></tr>
<tr><td>299</td><td><a href='https://arxiv.org/abs/2612.14880'>Alfa 1: Efficient Pretraining of a Small Bilingual Spanish/English Model</a></td><td>30</td><td>2</td><td>NLP</td><td>520M 스페인어 소형 모델의 pretraining 기술 보고임. 협동 로봇 탑재를 언급하나 로봇 실험은 없고 단일 control만 있음</td></tr>
<tr><td>300</td><td><a href='https://arxiv.org/abs/2612.14448'>Task-Interleaved Test-Time Adaptation of Universal Segmentation Models via Image-specific Joint Adaptation</a></td><td>30</td><td>1</td><td>CV</td><td>universal 분할 모델의 task-interleaved TTA 설정 제안이고 의료 분할 한정</td></tr>
<tr><td>301</td><td><a href='https://arxiv.org/abs/2612.14557'>PathClick: Segmenting Every Instance in Pathology Images by Learning Where to Click</a></td><td>30</td><td>1</td><td>Multimodal</td><td>VLM agent가 promptable segmenter를 호출해 병리 인스턴스를 구성, 의료 한정</td></tr>
<tr><td>302</td><td><a href='https://arxiv.org/abs/2612.14837'>Mask-Guided Weighted Pooling: Neutralizing Background Shortcuts via External Vision Priors</a></td><td>30</td><td>1</td><td>CV</td><td>학습 시 mask-weighted pooling으로 배경 편향 완화, 간단하나 분류 한정</td></tr>
<tr><td>303</td><td><a href='https://arxiv.org/abs/2612.14903'>PCD: Reference-Free Detection of Impactful Hallucinations in Super-Resolved MRI</a></td><td>30</td><td>1</td><td>CV</td><td>여러 data-consistent 대안으로 SR MRI 환각을 검출, 아이디어 깔끔하나 의료 한정</td></tr>
<tr><td>304</td><td><a href='https://arxiv.org/abs/2612.15280'>What&#x27;s in a Sign Token? Designing Motion Tokens for Multilingual Sign Language Generation</a></td><td>30</td><td>1</td><td>NLP</td><td>수어 생성용 motion token 설계임. 토큰 예측 가능성이라는 관점은 있으나 로봇과 거리가 멂</td></tr>
<tr><td>305</td><td><a href='https://arxiv.org/abs/2612.15331'>From Sensing to Action: 99 Percent Accurate, and Still the Wrong Decision?</a></td><td>30</td><td>1</td><td>LG</td><td>웨어러블 센싱 정확도와 결정 신뢰 간 괴리를 논한 keynote 성격의 글임</td></tr>
<tr><td>306</td><td><a href='https://arxiv.org/abs/2612.13755'>Dial2Lang: Distilling Linguistic Memory for Emergent Language and Zero-Shot Transfer with LLMs</a></td><td>30</td><td>1</td><td>NLP</td><td>LLM 에이전트 emergent language를 memory distillation으로 형성, multi-agent 소통 아이디어이나 embodied와 거리 있음</td></tr>
<tr><td>307</td><td><a href='https://arxiv.org/abs/2612.14996'>CompassRAG: Navigating Multi-Turn GraphRAG with Dynamic Evidence Memory and Retrieval</a></td><td>30</td><td>1</td><td>NLP</td><td>multi-turn GraphRAG에 동적 evidence memory를 둠. memory 아이디어는 있으나 QA 벤치마크 개선 위주임</td></tr>
<tr><td>308</td><td><a href='https://arxiv.org/abs/2612.14611'>GeoHyper: A Geometry-Constrained Hypernetwork for Context-Conditioned LoRA Generation in Multimodal Jailbreak Defense</a></td><td>30</td><td>1</td><td>Multimodal</td><td>VLM jailbreak 방어용 context 조건 LoRA hypernetwork임. 안전 방어 응용임</td></tr>
<tr><td>309</td><td><a href='https://arxiv.org/abs/2612.13992'>ANIMACT: What Breaks When Characters Meet? A Capability Taxonomy for Multi-Reference Animated Video Generation</a></td><td>30</td><td>0</td><td>Video</td><td>애니메이션 reference-to-video 인간평가 benchmark이고 로봇 무관</td></tr>
<tr><td>310</td><td><a href='https://arxiv.org/abs/2612.14169'>MedSliM: Adaptive Routing of Heterogeneous 2D Foundation Model Features for Volumetric Representation Learning in Medicine</a></td><td>30</td><td>0</td><td>CV</td><td>여러 frozen 2D FM feature를 라우팅하는 의료 볼륨 표현 학습, 응용 한정</td></tr>
<tr><td>311</td><td><a href='https://arxiv.org/abs/2612.14429'>Who Says What? Controlling Speaker Assignment in Joint Audio-Video Generation</a></td><td>30</td><td>0</td><td>Video</td><td>오디오-비디오 생성에서 speaker 배정 제어를 training-free guidance로 개선, 응용 틈새</td></tr>
<tr><td>312</td><td><a href='https://arxiv.org/abs/2612.14437'>Consistent Multi-Image Multi-Turn Editing with Memory-Conditioned Fusion</a></td><td>30</td><td>0</td><td>Generative</td><td>multi-turn 편집용 데이터셋과 cross-turn memory, incremental</td></tr>
<tr><td>313</td><td><a href='https://arxiv.org/abs/2612.14961'>AnomCraft: A Data Pipeline and Benchmark for Mask-Free Reference-Guided Anomaly Generation</a></td><td>30</td><td>0</td><td>CV</td><td>산업 이상 생성용 데이터 파이프라인과 벤치마크임. 로봇 관련성 낮음</td></tr>
<tr><td>314</td><td><a href='https://arxiv.org/abs/2612.15422'>What Are Twenty Balanced Labels per Class Worth in Long-Tailed Recognition?</a></td><td>30</td><td>0</td><td>CV</td><td>long-tailed recognition의 balanced split 사용 방식 감사임. 평가 방법론이나 로봇 무관함</td></tr>
<tr><td>315</td><td><a href='https://arxiv.org/abs/2612.14193'>Optimizing Tutor LLMs for Pedagogy While Maintaining Student Engagement</a></td><td>30</td><td>0</td><td>NLP</td><td>engagement reward로 튜터 LLM을 RL 학습함. 교육 응용이고 로봇 무관함</td></tr>
<tr><td>316</td><td><a href='https://arxiv.org/abs/2612.14972'>CoPE: Correcting Propagated and Coupled Compression Errors for Post-Training LLM Pruning</a></td><td>30</td><td>0</td><td>NLP</td><td>LLM post-training pruning 오류 보정임. 효율성 기법이나 로봇 무관함</td></tr>
<tr><td>317</td><td><a href='https://arxiv.org/abs/2612.15467'>MixLoop: Mixed-Depth Serving of Looped Language Models via Model-System Co-Design</a></td><td>30</td><td>0</td><td>LG</td><td>looped LM 서빙 시스템 최적화로 robotics 연관 없음, 시스템 엔지니어링 성격임</td></tr>
<tr><td>318</td><td><a href='https://arxiv.org/abs/2612.14463'>FINCH 2.0: Knowing When Not to Answer in Conversational Financial Text-to-SQL</a></td><td>30</td><td>0</td><td>NLP</td><td>금융 text-to-SQL 대화 benchmark에서 답/되묻기/거절 판단을 평가함. 데이터셋 기여이고 robotics 무관함</td></tr>
<tr><td>319</td><td><a href='https://arxiv.org/abs/2612.14550'>ALEX: Adaptive Legal RAG via Complexity-Aware Routing and Coherence-Driven Evidence Optimization</a></td><td>30</td><td>0</td><td>NLP</td><td>법률 RAG에 복잡도 라우팅과 증거 일관성 최적화를 더함. 모듈 조합형 engineering이고 robotics 무관함</td></tr>
<tr><td>320</td><td><a href='https://arxiv.org/abs/2612.14875'>What and How: A Content-Style Dual-View Framework for Machine-Revised Text Detection</a></td><td>30</td><td>0</td><td>NLP</td><td>content-style 이중 시점의 machine-revised text 탐지기임. 모듈 조합형 개선이고 robotics 무관함</td></tr>
<tr><td>321</td><td><a href='https://arxiv.org/abs/2612.14821'>LoRA Scope: Semantic Change Probing for LoRA Search and Evaluation</a></td><td>30</td><td>0</td><td>CV</td><td>LoRA 가중치를 CLIP 공간 변화로 표현해 검색함. 틈새 도구임</td></tr>
<tr><td>322</td><td><a href='https://arxiv.org/abs/2612.15061'>The Bonn EEG dataset was never designed for epilepsy diagnosis</a></td><td>30</td><td>0</td><td>LG</td><td>Bonn EEG 데이터셋 정확도가 진단 성능을 예측 못함을 보임. 재현성 관점 가치 있으나 도메인 한정임</td></tr>
<tr><td>323</td><td><a href='https://arxiv.org/abs/2612.15113'>Authorization Is Not Enforcement: Provenance-Guided Value Control for Information Leakage in Multi-User LLM Agents</a></td><td>30</td><td>0</td><td>AI</td><td>multi-user agent 정보 누출을 counterfactual 개입으로 분석하고 value gating함. 보안 한정임</td></tr>
<tr><td>324</td><td><a href='https://arxiv.org/abs/2612.15395'>Coding Agents Can Hide and Restore Facts in Model Weights</a></td><td>30</td><td>0</td><td>AI</td><td>coding agent가 weight에 사실을 숨기고 복원하는지 실험함. 흥미로우나 소규모이고 무관함</td></tr>
<tr><td>325</td><td><a href='https://arxiv.org/abs/2612.14641'>GromBorg: Navigation Performance of Terrestrial Cyborg Cockroach in Real-World Terrains</a></td><td>28</td><td>4</td><td>Bio-robotics</td><td>cyborg 바퀴벌레의 지형별 회전 응답 측정 위주의 평가 연구, 학습·방법론 기여 약함</td></tr>
<tr><td>326</td><td><a href='https://arxiv.org/abs/2612.14860'>MoSMaVL: Moving Object Segmentation via Motion-Aware Vision-Language Localization</a></td><td>28</td><td>2</td><td>Video</td><td>VLM 위치 추정과 SAM2 전파로 moving object segmentation, 파이프라인 조합</td></tr>
<tr><td>327</td><td><a href='https://arxiv.org/abs/2612.15437'>Sketch First, Details Later: Reliability-Guided Self-Supervised Cross-View Geo-Localization</a></td><td>28</td><td>2</td><td>CV</td><td>자기지도 cross-view geo-localization임. 단계적 학습 설계이고 기여가 제한적임</td></tr>
<tr><td>328</td><td><a href='https://arxiv.org/abs/2612.15153'>RFspkSSM: Spiking State Space Models for Efficient Radar Target Recognition</a></td><td>28</td><td>2</td><td>LG</td><td>radar 인식용 spiking SSM이라 효율성은 있으나 로봇 학습과 거리 있고 도메인 특화 성격임</td></tr>
<tr><td>329</td><td><a href='https://arxiv.org/abs/2612.14093'>Living, Governed Agent Memory in PostgreSQL (post-graph-rag) - Continuous-Time Decaying Signals, Concept Overlays, and Self-Auditing Ontologies</a></td><td>28</td><td>2</td><td>AI</td><td>PostgreSQL 기반 agent memory 수명주기 계층임. memory 주제는 있으나 DB 엔지니어링 성격임</td></tr>
<tr><td>330</td><td><a href='https://arxiv.org/abs/2612.14025'>UnaWear: 3D Adversarial Clothes for Evading Aerial Person Detection</a></td><td>28</td><td>1</td><td>CV</td><td>항공 사람 검출 회피 adversarial 의류이고 로봇 학습과 무관</td></tr>
<tr><td>331</td><td><a href='https://arxiv.org/abs/2612.14060'>Local Block Instance Normalization</a></td><td>28</td><td>1</td><td>CV</td><td>local block normalization 제안이고 corruption robustness 개선, 소규모 기법</td></tr>
<tr><td>332</td><td><a href='https://arxiv.org/abs/2612.14912'>Match Ambiguity as a Pre-Render Warning of Panorama Stitching Failure on Retail Shelves</a></td><td>28</td><td>1</td><td>CV</td><td>선반 파노라마 stitching 실패를 match ambiguity로 사전 경고, 소규모 failure detection 사례</td></tr>
<tr><td>333</td><td><a href='https://arxiv.org/abs/2612.15206'>H2RBoxGeo: Weakly Supervised Rotated Box Learning for Cross-View Object Geo-Localization</a></td><td>28</td><td>1</td><td>CV</td><td>cross-view geo-localization의 HBB 감독 회전 박스 학습임. 원격탐사 특화이고 기여가 제한적임</td></tr>
<tr><td>334</td><td><a href='https://arxiv.org/abs/2612.14299'>SpireNet: Search-Free Reinforcement Learning across Six Characters in Slay the Spire 2</a></td><td>28</td><td>1</td><td>RL</td><td>Slay the Spire 2 카드 게임용 RL 정책임. 게임 특화이고 로봇 무관함</td></tr>
<tr><td>335</td><td><a href='https://arxiv.org/abs/2612.14569'>Dynamic Discriminative Residual Experts for Continual Adversarial Defense</a></td><td>28</td><td>1</td><td>LG</td><td>continual adversarial defense용 expert 확장 구조임. 로봇 무관함</td></tr>
<tr><td>336</td><td><a href='https://arxiv.org/abs/2612.14792'>Trust-Region Guided Selective Representation Transfer for Prompt-Based Continual Learning</a></td><td>28</td><td>1</td><td>LG</td><td>prompt 기반 continual learning의 transfer 선택임. 벤치마크 개선이고 incremental임</td></tr>
<tr><td>337</td><td><a href='https://arxiv.org/abs/2612.15448'>Pretraining Generalizable Optimizers for Constrained Multi-Objective Optimization</a></td><td>28</td><td>1</td><td>LG</td><td>제약 다목적 최적화용 사전학습 optimizer로 로봇 학습과 거리 있음</td></tr>
<tr><td>338</td><td><a href='https://arxiv.org/abs/2612.14209'>Budget-Conditioned Operator Scheduling for Language Model Program Search</a></td><td>28</td><td>1</td><td>AI</td><td>test-time program search 예산 scheduling이나 저자 스스로 유의한 이득을 확인 못함</td></tr>
<tr><td>339</td><td><a href='https://arxiv.org/abs/2612.15005'>LoopDAS: Delta-Guided Activation Sparsity for Efficient Inference in Looped Language Models</a></td><td>28</td><td>1</td><td>LG</td><td>looped LM의 training-free activation sparsity임. 효율 추론이나 틈새 모델 대상임</td></tr>
<tr><td>340</td><td><a href='https://arxiv.org/abs/2612.14041'>FPGL: A Meta-Learned Implicit Neural Representation Framework for Medical Image Segmentation</a></td><td>28</td><td>0</td><td>CV</td><td>meta-learned INR 의료 분할이고 CT에서 성능 하락, 한계를 솔직히 보임</td></tr>
<tr><td>341</td><td><a href='https://arxiv.org/abs/2612.14095'>VED-OPD: Visual Evidence Direction-driven On-Policy Distillation for Medical Visual Reasoning</a></td><td>28</td><td>0</td><td>Multimodal</td><td>의료 VQA on-policy distillation 변형이고 benchmark 개선 위주</td></tr>
<tr><td>342</td><td><a href='https://arxiv.org/abs/2612.14314'>Beyond Detection: Unified Memory-Guided Forensics for Localising, Attributing, and Discovering Audio-Visual Forgeries</a></td><td>28</td><td>0</td><td>Multimodal</td><td>오디오-비주얼 위조 국소화·귀속 memory 구조이고 포렌식 한정</td></tr>
<tr><td>343</td><td><a href='https://arxiv.org/abs/2612.14816'>Exposing the Provenance-as-Falsity Shortcut in Fake News Video Detection via Claim-Preserving T2V Regeneration</a></td><td>28</td><td>0</td><td>Multimodal</td><td>가짜뉴스 영상 검출기의 provenance shortcut을 benchmark로 노출, 로봇 무관</td></tr>
<tr><td>344</td><td><a href='https://arxiv.org/abs/2612.14936'>Learning Solver-State Score Corrections for Hyperspectral Image Restoration</a></td><td>28</td><td>0</td><td>CV</td><td>초분광 영상 복원용 ADMM score correction임. 로봇 관련성 없고 도메인 한정적임</td></tr>
<tr><td>345</td><td><a href='https://arxiv.org/abs/2612.14248'>SCALE: Size-Conditioned Approximation of Data Shapley via Local Expansions</a></td><td>28</td><td>0</td><td>LG</td><td>Data Shapley 근사 알고리즘임. 로봇 무관함</td></tr>
<tr><td>346</td><td><a href='https://arxiv.org/abs/2612.14277'>ReaDMi: Task-Aware Optimization of Reasoning Data Mixtures for Large Language Model Post-Training</a></td><td>28</td><td>0</td><td>NLP</td><td>추론 데이터 혼합 최적화임. LLM post-training 엔지니어링이고 로봇 무관함</td></tr>
<tr><td>347</td><td><a href='https://arxiv.org/abs/2612.14408'>Transformal: Towards Semantically Faithful Formal Repository Translation in the Wild</a></td><td>28</td><td>0</td><td>LG</td><td>증명 시스템 간 번역의 faithfulness를 counterexample로 검사함. 로봇 무관함</td></tr>
<tr><td>348</td><td><a href='https://arxiv.org/abs/2612.14838'>Adaptive Hyper-parameter Transfer for Adaptive Step Sizes</a></td><td>28</td><td>0</td><td>LG</td><td>adaptive step size의 hyper-parameter transfer임. 최적화 이론이고 로봇 무관함</td></tr>
<tr><td>349</td><td><a href='https://arxiv.org/abs/2612.15411'>From Predicting to Deciding:A Causal Agentic Framework for Conversational Intervention Analysis in Retail</a></td><td>28</td><td>0</td><td>LG</td><td>소매 도메인 인과 추론 agent 응용으로 평가 방법론 논의는 있으나 로봇 무관함</td></tr>
<tr><td>350</td><td><a href='https://arxiv.org/abs/2612.14399'>Can Language Models Learn When to Draw Scalar Implicatures?</a></td><td>28</td><td>0</td><td>NLP</td><td>scalar implicature 학습의 일반화 실패를 seed 수준으로 보고함. 작은 모델 fine-tuning 분석이고 robotics 무관함</td></tr>
<tr><td>351</td><td><a href='https://arxiv.org/abs/2612.14889'>Sparse Vocabulary-Grounded Representations for Lexical Semantics</a></td><td>28</td><td>0</td><td>NLP</td><td>어휘 공간 sparse 표현으로 단어 의미 구분을 해석 가능하게 함. 초록 수치가 한 줄이고 robotics 무관함</td></tr>
<tr><td>352</td><td><a href='https://arxiv.org/abs/2612.15368'>HyperLean: Learning to Extract and Compose from Multi-Corpus Lean 4 Proof Hypergraphs</a></td><td>28</td><td>0</td><td>NLP</td><td>Lean 4 proof hypergraph 데이터셋과 SFT임. 데이터 구축 위주이고 로보틱스와 무관함</td></tr>
<tr><td>353</td><td><a href='https://arxiv.org/abs/2612.14462'>Physics-Informed Fine-Grained Alignment for Structure Elucidation in Mass Spectrometry</a></td><td>28</td><td>0</td><td>LG</td><td>질량분석 peak-fragment 정렬 contrastive 학습임. 과학 도메인 특화임</td></tr>
<tr><td>354</td><td><a href='https://arxiv.org/abs/2612.15036'>Rethinking Image Immunization for Transferable and Purification-Robust Protection</a></td><td>28</td><td>0</td><td>CV</td><td>VAE 초기 encoder 교란으로 image immunization임. 전이성 분석은 있으나 방어 응용임</td></tr>
<tr><td>355</td><td><a href='https://arxiv.org/abs/2612.15159'>Fairness in Cooperative Coevolution: Ownership, Order, and Share</a></td><td>28</td><td>0</td><td>AI</td><td>cooperative coevolution 공정성 이론임. 최적화 틈새임</td></tr>
<tr><td>356</td><td><a href='https://arxiv.org/abs/2612.15221'>DiZO: Sample-Heterogeneity-Aware Direction Reweighting for Zeroth-Order Fine-Tuning of Large Language Models</a></td><td>28</td><td>0</td><td>LG</td><td>zeroth-order fine-tuning 방향 재가중임. incremental 개선임</td></tr>
<tr><td>357</td><td><a href='https://arxiv.org/abs/2612.14410'>Depiction Is Not Understanding: Diagnostic Evaluation of Idiom Image Generation with the IRIS Framework</a></td><td>27</td><td>0</td><td>Multimodal</td><td>관용구 이미지 생성 평가 지표 IRIS와 MIRAGE 자료 제안함. 평가 도메인이 좁고 robotics 무관함</td></tr>
<tr><td>358</td><td><a href='https://arxiv.org/abs/2612.15038'>ROPE: Relational Orchestration of Parallel Evidence for Multi-Hop RAG</a></td><td>27</td><td>0</td><td>NLP</td><td>관계 중심 multi-hop RAG 설계임. 평균 4.7% 개선의 incremental 기여임</td></tr>
<tr><td>359</td><td><a href='https://arxiv.org/abs/2612.13901'>ELIAS: Efficient LLM Inference via Adaptive Speculative Decoding in the Collaborative Edge-Cloud Continuum</a></td><td>26</td><td>1</td><td>LG</td><td>edge-cloud speculative decoding 적응 설정임. 1.48배 속도 향상의 시스템 연구임</td></tr>
<tr><td>360</td><td><a href='https://arxiv.org/abs/2612.14710'>Vectaix C1: Compact Bilingual Chemistry Reasoning, Calibrated Verification, and Budget-Optimal Multi-Model Fusion</a></td><td>26</td><td>0</td><td>NLP</td><td>화학 특화 소형 모델군과 verifier, MILP 기반 orchestration 기술 보고임. 도메인 특화 engineering이고 robotics 무관함</td></tr>
<tr><td>361</td><td><a href='https://arxiv.org/abs/2612.14983'>Evolution of Residual Populations in nGPT</a></td><td>26</td><td>0</td><td>LG</td><td>nGPT residual을 population으로 확장하는 탐색임. 초록상 결과 근거 약함</td></tr>
<tr><td>362</td><td><a href='https://arxiv.org/abs/2612.14937'>SoRoLily: Coupling Strain-based Models with Unsteady Flow for Soft Robot Simulation</a></td><td>25</td><td>4</td><td>Soft Robot Sim</td><td>soft robot FSI 시뮬레이션 프레임워크, learning/embodied 주제와 거리 있음</td></tr>
<tr><td>363</td><td><a href='https://arxiv.org/abs/2612.14654'>Conceptual Design and Mathematical Modelling of a Novel 2-DOF Electromagnetic Actuator with Linear I/O Relationship</a></td><td>25</td><td>3</td><td>Mechatronics</td><td>2-DOF 전자기 액추에이터 설계·모델링, 학습 기반 robotics와 거리 있음</td></tr>
<tr><td>364</td><td><a href='https://arxiv.org/abs/2612.15213'>Rotation-Robust Aerial Person Detection with Merged Per-Angle Adapters</a></td><td>25</td><td>2</td><td>CV</td><td>항공 사람 검출의 회전 강건성 adapter임. 드론 응용이고 이득이 작음</td></tr>
<tr><td>365</td><td><a href='https://arxiv.org/abs/2612.13816'>From Appearance to Motion: A Confound-Aware, Pose-Based Framework for Front-Foot No-Ball Detection in Grassroots Cricket</a></td><td>25</td><td>1</td><td>CV</td><td>크리켓 no-ball 검출 응용이고 confound 분석은 흥미로우나 범위 좁음</td></tr>
<tr><td>366</td><td><a href='https://arxiv.org/abs/2612.14148'>Recovering Degradations with Generative Models: A Consistency-Aware Distillation Network for Infrared and Visible Image Fusion</a></td><td>25</td><td>1</td><td>CV</td><td>열화 적외선·가시광 융합에 생성모델 증류, 소규모 module 중심</td></tr>
<tr><td>367</td><td><a href='https://arxiv.org/abs/2612.14183'>EvoMAN: An Evolution-Driven Memory-Augmented Network for Infrared and Visible Video Fusion</a></td><td>25</td><td>1</td><td>Video</td><td>적외선·가시광 영상 융합에 memory bank 추가, incremental</td></tr>
<tr><td>368</td><td><a href='https://arxiv.org/abs/2612.14206'>Toward Trustworthy Risk Detection: Evaluating Prompting Strategies for Compact Vision-Language Models</a></td><td>25</td><td>1</td><td>Multimodal</td><td>소형 VLM의 감시 영상 위험 탐지 prompting 비교 평가, 새 방법 없음</td></tr>
<tr><td>369</td><td><a href='https://arxiv.org/abs/2612.14638'>SAFE: A Shared-Anchored Framework with Reliable Residual Correction for Incomplete Multimodal Learning</a></td><td>25</td><td>1</td><td>Multimodal</td><td>결측 modality 학습용 shared anchor와 residual 보정, 일반적 incremental 설계</td></tr>
<tr><td>370</td><td><a href='https://arxiv.org/abs/2612.14942'>ChangeVF: Modeling Divergent Source Changes for Infrared-Visible Video Fusion</a></td><td>25</td><td>1</td><td>CV</td><td>적외선-가시광 비디오 융합 모델임. 도메인 특화이고 신규성 제한적임</td></tr>
<tr><td>371</td><td><a href='https://arxiv.org/abs/2612.14711'>Olympus: A Modular Framework for Training Deployment-Ready Reinforcement Learning-Based Congestion Control</a></td><td>25</td><td>1</td><td>RL</td><td>RL 혼잡 제어 학습 프레임워크임. 네트워크 도메인 엔지니어링이고 DreamerV3 적용도 응용 수준임</td></tr>
<tr><td>372</td><td><a href='https://arxiv.org/abs/2612.15171'>FAIRER: False-Negative Mining with Representation-based Classifiers and Raw-signal Priors for Multi-sensor Time Series Contrastive Learning</a></td><td>25</td><td>1</td><td>LG</td><td>멀티센서 시계열 contrastive learning의 false negative 처리라 점진적 개선 수준임</td></tr>
<tr><td>373</td><td><a href='https://arxiv.org/abs/2612.13980'>Who Said That? Identity and Intent in Coding-Agent Handoffs</a></td><td>25</td><td>1</td><td>NLP</td><td>coding-agent handoff 사례 12건 분석, 정성적이고 robotics 무관</td></tr>
<tr><td>374</td><td><a href='https://arxiv.org/abs/2612.13878'>Myla: Maximizing Yield on Lean Hardware for Resource-Constrained MoE Inference</a></td><td>25</td><td>1</td><td>LG</td><td>구형 GPU에서 MoE inference runtime임. 시스템 엔지니어링이고 로봇 on-device 효율과 약하게만 연결됨</td></tr>
<tr><td>375</td><td><a href='https://arxiv.org/abs/2612.13984'>SignFlow-SLT: Towards Practical Continuous Russian Sign Language Translation Through Data, Architecture, and Training</a></td><td>25</td><td>0</td><td>Video</td><td>러시아 수어 번역 시스템 기술 보고서이고 데이터·학습 레시피 위주</td></tr>
<tr><td>376</td><td><a href='https://arxiv.org/abs/2612.14050'>GroupMedSAM: Lightweight Text-Guided Medical Image Segmentation via Group Fusion</a></td><td>25</td><td>0</td><td>CV</td><td>MedSAM에 4.8M group fusion layer 추가한 경량 text-guided 분할, incremental</td></tr>
<tr><td>377</td><td><a href='https://arxiv.org/abs/2612.14150'>RadXAI: Evidence-Grounded and Verifiable Reasoning for Medical VLMs Using Radiology Data</a></td><td>25</td><td>0</td><td>Multimodal</td><td>방사선 VLM에 retrieval 붙인 환각 저감 응용이고 새 원리 약함</td></tr>
<tr><td>378</td><td><a href='https://arxiv.org/abs/2612.14262'>Data-Efficient Attribute Classification for Wildlife Re-Identification with Vision Foundation Models</a></td><td>25</td><td>0</td><td>CV</td><td>야생동물 re-ID 속성 분류에 frozen DINOv3와 경량 분류기 사용, 응용 중심</td></tr>
<tr><td>379</td><td><a href='https://arxiv.org/abs/2612.14732'>Rethinking Capacity in Lightweight 3D Medical Image Segmentation</a></td><td>25</td><td>0</td><td>CV</td><td>경량 3D 의료 분할에 persistent memory state 추가, 도메인 한정</td></tr>
<tr><td>380</td><td><a href='https://arxiv.org/abs/2612.14849'>DACE: Dynamic and Adaptive Concept Erasure for Text-to-Image Diffusion Models</a></td><td>25</td><td>0</td><td>Generative</td><td>T2I concept erasure의 모듈 국소화와 subspace 편집, incremental</td></tr>
<tr><td>381</td><td><a href='https://arxiv.org/abs/2612.13879'>DeFormer: Deformation Transformers with Contact-Aware Local Corrections for Full-Vehicle Crash Simulation</a></td><td>25</td><td>0</td><td>LG</td><td>차량 충돌 시뮬레이션 surrogate임. 공학 응용 특화임</td></tr>
<tr><td>382</td><td><a href='https://arxiv.org/abs/2612.14177'>Flash-GDN2 (Part 1): Fast and Spectrally Bounded Gated DeltaNet-2 on Blackwell</a></td><td>25</td><td>0</td><td>LG</td><td>Gated DeltaNet-2 Blackwell 커널 최적화임. 시스템 엔지니어링이고 로봇 무관함</td></tr>
<tr><td>383</td><td><a href='https://arxiv.org/abs/2612.14213'>TESS: Template-Enhanced Speculative Sampling for High-Performance LLM Inference</a></td><td>25</td><td>0</td><td>NLP</td><td>템플릿 기반 speculative sampling임. 도메인 한정 가속 기법임</td></tr>
<tr><td>384</td><td><a href='https://arxiv.org/abs/2612.14254'>Average Forgetting Hides Individual Leaks: Risk-Sensitive Constrained Unlearning for Language Models</a></td><td>25</td><td>0</td><td>NLP</td><td>LLM unlearning의 개별 누출 위험 제어임. 로봇 무관함</td></tr>
<tr><td>385</td><td><a href='https://arxiv.org/abs/2612.14257'>X-PEC: eXplainable &amp; eXecutable Pairwise Embedding Comparison</a></td><td>25</td><td>0</td><td>LG</td><td>임베딩 공간 비교용 graph-spectral 프레임워크임. 로봇 무관함</td></tr>
<tr><td>386</td><td><a href='https://arxiv.org/abs/2612.14387'>The Implicit Bias of Normalized Momentum Mirror Descent for Separable Linear Classification</a></td><td>25</td><td>0</td><td>LG</td><td>normalized momentum mirror descent의 implicit bias 이론임. 로봇 무관함</td></tr>
<tr><td>387</td><td><a href='https://arxiv.org/abs/2612.14959'>Nested Learning as a Clocked Neural ODE: Convergence and Sparse Updates</a></td><td>25</td><td>0</td><td>LG</td><td>Nested Learning의 neural ODE 수렴 이론임. 이론 한정이고 로봇 무관함</td></tr>
<tr><td>388</td><td><a href='https://arxiv.org/abs/2612.15391'>Metric-Based Few-Shot Learning with Stochastic-Lyapunov Regularization</a></td><td>25</td><td>0</td><td>LG</td><td>prototypical network 안정화 regularizer로 few-shot 소규모 개선임</td></tr>
<tr><td>389</td><td><a href='https://arxiv.org/abs/2612.15417'>A Spatially Structured Field-to-LLM Interface for Scientific Numerical Reasoning</a></td><td>25</td><td>0</td><td>Multimodal</td><td>수치 field를 frozen LLM에 연결하는 인터페이스로 과학 시뮬레이션 특화임</td></tr>
<tr><td>390</td><td><a href='https://arxiv.org/abs/2612.13913'>High-Fertility Languages Reason in Compressed, Load-Bearing Chains</a></td><td>25</td><td>0</td><td>NLP</td><td>고 fertility 언어의 reasoning trace 압축 분석, robotics 무관</td></tr>
<tr><td>391</td><td><a href='https://arxiv.org/abs/2612.14246'>BadCarrier: Exploiting GraphRAG Retrieval Interfaces for Prompt Injection</a></td><td>25</td><td>0</td><td>NLP</td><td>GraphRAG prompt injection 공격, robotics 무관</td></tr>
<tr><td>392</td><td><a href='https://arxiv.org/abs/2612.14317'>Easy to Reconstruct, Hard to Generate: Measuring the Writability of Speech Generation Targets</a></td><td>25</td><td>0</td><td>Speech</td><td>speech generation target의 writability 측정 개념, robotics 무관</td></tr>
<tr><td>393</td><td><a href='https://arxiv.org/abs/2612.14442'>CTC-Based Token-to-Frame Knowledge Distillation for End-to-End Speech Translation</a></td><td>25</td><td>0</td><td>NLP</td><td>CTC 정렬 기반 token-to-frame distillation을 음성 번역에 적용함. 5쪽짜리 incremental 개선임</td></tr>
<tr><td>394</td><td><a href='https://arxiv.org/abs/2612.14891'>Leaving a Trait With TraitMark: Semantic Post-Hoc Text Watermarking</a></td><td>25</td><td>0</td><td>NLP</td><td>인간 텍스트에 post-hoc 의미 watermark를 넣는 TraitMark임. 초록에 정량 결과가 없고 robotics 무관함</td></tr>
<tr><td>395</td><td><a href='https://arxiv.org/abs/2612.14774'>Locating and Editing Factual Associations in Graph Transformers</a></td><td>25</td><td>0</td><td>LG</td><td>Graph Transformer 지식 편집임. 인과 매개 분석은 있으나 틈새 주제임</td></tr>
<tr><td>396</td><td><a href='https://arxiv.org/abs/2612.14487'>Beyond Physiological Feedback: A Closed-Loop Heart-Rate-Adaptive Humanoid Robot Pacer for Exercise Regulation</a></td><td>24</td><td>3</td><td>HRI</td><td>심박 적응 휴머노이드 페이서 사용자 연구로 embodied AI 핵심과 거리 멀음</td></tr>
<tr><td>397</td><td><a href='https://arxiv.org/abs/2612.14971'>PTFuse: Prompt-Guided Third-Party Modality Exploration for Infrared-Visible Image Fusion</a></td><td>24</td><td>1</td><td>CV</td><td>적외선-가시광 이미지 융합의 third-party modality 아이디어임. 응용 특화이고 로봇 관련성 낮음</td></tr>
<tr><td>398</td><td><a href='https://arxiv.org/abs/2612.14593'>Applying Reinforcement Learning to Fast Matrix Multiplication via Flip Graphs</a></td><td>24</td><td>0</td><td>RL</td><td>flip graph 행렬곱 rank 감소에 decision transformer를 사용함. 로봇 무관함</td></tr>
<tr><td>399</td><td><a href='https://arxiv.org/abs/2612.15311'>Cotangent Caching: Fast and Certified Many-Cotangent Differentiation for Recurrent Language Models</a></td><td>24</td><td>0</td><td>LG</td><td>recurrent LM VJP 계산 가속 엔지니어링이라 범용성 제한적임</td></tr>
<tr><td>400</td><td><a href='https://arxiv.org/abs/2612.14597'>Exact Request Reuse for Regression Testing in Retrieval-Augmented Generation</a></td><td>24</td><td>0</td><td>NLP</td><td>RAG 회귀 테스트에서 동일 요청 출력 재사용으로 비용 절감함. 규모가 작고 절감폭이 workload 의존적임</td></tr>
<tr><td>401</td><td><a href='https://arxiv.org/abs/2612.14457'>Beyond Closed Vocabularies:A Benchmark for Continual Knowledge Tracing</a></td><td>24</td><td>0</td><td>LG</td><td>continual knowledge tracing 벤치마크임. 교육 도메인임</td></tr>
<tr><td>402</td><td><a href='https://arxiv.org/abs/2612.14082'>Fused LiDAR-Altimeter Hazard Segmentation for Europa Landing Under Radiation-Degraded Sensing Conditions</a></td><td>22</td><td>4</td><td>CV</td><td>Europa 착륙 hazard 분할 초기 파이프라인이고 결과 미완성에 fusion 이득 없음</td></tr>
<tr><td>403</td><td><a href='https://arxiv.org/abs/2612.14336'>Beyond Achromatic Pixels: Camera-Agnostic Color Constancy via Cross-Camera Color Mapping</a></td><td>22</td><td>1</td><td>CV</td><td>카메라 불변 color constancy를 위한 cross-camera 색 매핑 augmentation, 소규모 기법</td></tr>
<tr><td>404</td><td><a href='https://arxiv.org/abs/2612.14367'>GeoSurprise: Geometry-Aware Spatial Surprise Diffusion for Low-Altitude Remote Sensing Shadow Removal</a></td><td>22</td><td>1</td><td>CV</td><td>저고도 원격탐사 그림자 제거 diffusion과 데이터셋, 도메인 특화</td></tr>
<tr><td>405</td><td><a href='https://arxiv.org/abs/2612.14134'>Separating Route Choice from Feasibility in Graph-Constrained Path Prediction</a></td><td>22</td><td>1</td><td>LG</td><td>그래프 제약 경로 예측에서 마스크 학습 효과를 분석함. 확장 초록 수준임</td></tr>
<tr><td>406</td><td><a href='https://arxiv.org/abs/2612.15355'>GASS: Graph-Aware Sensor Scheduling for Heterogeneous Sensor Networks</a></td><td>22</td><td>1</td><td>LG</td><td>센서 네트워크 스케줄링 그래프 기법으로 응용 특화임</td></tr>
<tr><td>407</td><td><a href='https://arxiv.org/abs/2612.14773'>A2SI: Designing Agent-to-Software Interfaces</a></td><td>22</td><td>1</td><td>AI</td><td>agent-software 인터페이스 계약 런타임임. 시스템 설계이고 무관함</td></tr>
<tr><td>408</td><td><a href='https://arxiv.org/abs/2612.14820'>Policy Learning under Distribution Shift with Infinite-Dimensional Policy Classes: An Application to Consumer Credit Allocation</a></td><td>22</td><td>1</td><td>LG</td><td>분포 이동 하 distributionally robust offline policy learning임. 신용 한도 응용이고 이론 중심임</td></tr>
<tr><td>409</td><td><a href='https://arxiv.org/abs/2612.15388'>cognition: Neurosymbolic Foundation for Trustworthy Autonomous Agents</a></td><td>22</td><td>1</td><td>AI</td><td>neurosymbolic agent Python 프레임워크임. 엔지니어링 위주이고 신규성 낮음</td></tr>
<tr><td>410</td><td><a href='https://arxiv.org/abs/2612.14178'>CompVecFont: Component-aware Autoregressive Generation for Vector Fonts</a></td><td>22</td><td>0</td><td>Generative</td><td>한자 vector font 생성용 component SVG 표현이고 로봇 무관</td></tr>
<tr><td>411</td><td><a href='https://arxiv.org/abs/2612.14609'>Not All Source Data Transfer Equally: In-Run Target-Conditioned Source Data Valuation and Reweighting for UDA Person Re-Identification</a></td><td>22</td><td>0</td><td>CV</td><td>UDA person ReID의 source 데이터 가치화, 소규모 지표 개선</td></tr>
<tr><td>412</td><td><a href='https://arxiv.org/abs/2612.15104'>CHORD: Class-Aware Cohort Alignment for Out-of-Distribution Detection in Digital Pathology</a></td><td>22</td><td>0</td><td>CV</td><td>병리 OOD 탐지용 alignment 방법임. 의료 도메인 한정임</td></tr>
<tr><td>413</td><td><a href='https://arxiv.org/abs/2612.15184'>Uncertainty and Explainability in Cross-Domain Few-Shot Breast Ultrasound Image Segmentation</a></td><td>22</td><td>0</td><td>CV</td><td>유방 초음파 분할의 불확실성 분석임. 의료 응용이고 로봇 무관함</td></tr>
<tr><td>414</td><td><a href='https://arxiv.org/abs/2612.13758'>PIKA: A Physics-Informed Koopman Autoencoder for Glacier Mass Balance Forecasting</a></td><td>22</td><td>0</td><td>LG</td><td>빙하 질량 균형용 Koopman autoencoder임. 응용 특화이고 로봇 무관함</td></tr>
<tr><td>415</td><td><a href='https://arxiv.org/abs/2612.13761'>Darwinian Training: History-Dependent Soft Reweighting for Learning with Noisy Labels</a></td><td>22</td><td>0</td><td>LG</td><td>noisy label 학습용 history 기반 reweighting임. 소규모 벤치마크에서 incremental임</td></tr>
<tr><td>416</td><td><a href='https://arxiv.org/abs/2612.14014'>BitExact LLM: Cross-Hardware Bit-Identical BF16 Inference with Cryptographic Execution Receipts</a></td><td>22</td><td>0</td><td>LG</td><td>LLM 추론의 cross-hardware bit-exact 재현 엔진임. 재현성 도구이나 로봇 무관함</td></tr>
<tr><td>417</td><td><a href='https://arxiv.org/abs/2612.14017'>Conditional Walk-Jump Sampling: Predictor-Free Guidance for Antibody Design</a></td><td>22</td><td>0</td><td>LG</td><td>항체 설계용 이산 조건부 Walk-Jump 샘플링임. 로봇 무관함</td></tr>
<tr><td>418</td><td><a href='https://arxiv.org/abs/2612.14233'>How Many Failures Make a Problem Hard? Sampling-Aware Filter-by-Failure Benchmark Construction</a></td><td>22</td><td>0</td><td>LG</td><td>실패 기반 벤치마크 구성의 잔여 정확도 분석임. 수학 LLM 평가 한정임</td></tr>
<tr><td>419</td><td><a href='https://arxiv.org/abs/2612.14300'>STRATA: Certified Per-Subpopulation Privacy Bounds for Long-Tail Vision under Differential Privacy</a></td><td>22</td><td>0</td><td>CV</td><td>DP long-tail 비전의 subpopulation 프라이버시 감사임. 로봇 무관함</td></tr>
<tr><td>420</td><td><a href='https://arxiv.org/abs/2612.14547'>h2-tsne: Linear-Time t-SNE via H$^2$ Matrix-Vector Multiplication</a></td><td>22</td><td>0</td><td>LG</td><td>H2 행렬 기반 선형 시간 t-SNE임. 시각화 도구이고 로봇 무관함</td></tr>
<tr><td>421</td><td><a href='https://arxiv.org/abs/2612.14735'>Governing AI Agent Swarms via Cost-Aware Multi-Task Peer Prediction</a></td><td>22</td><td>0</td><td>LG</td><td>LLM 스웜 지급 설계의 peer prediction 연구임. 로봇 무관함</td></tr>
<tr><td>422</td><td><a href='https://arxiv.org/abs/2612.15018'>Aligning Denoising Generative Models with Reinforcement Learning for Structure-based Drug Design</a></td><td>22</td><td>0</td><td>LG</td><td>구조 기반 신약 설계의 RL 정렬임. 로봇 무관함</td></tr>
<tr><td>423</td><td><a href='https://arxiv.org/abs/2612.15032'>Heterogeneous Dose-Response Surface Estimation via Blockwise Decomposition under Limited Overlap</a></td><td>22</td><td>0</td><td>LG</td><td>연속 다중 처치 인과 추정임. 인과 이론이나 로봇 무관함</td></tr>
<tr><td>424</td><td><a href='https://arxiv.org/abs/2612.15180'>Decomposition-Adaptive 2-FWL: Efficient Graph Representation Learning via Cut Vertices and Separation Pairs</a></td><td>22</td><td>0</td><td>LG</td><td>그래프 신경망 2-FWL 희소화 이론이라 로보틱스와 무관함</td></tr>
<tr><td>425</td><td><a href='https://arxiv.org/abs/2612.15379'>FR-FP4: Designing a Fault-Resilient FP4 Quantization for LLMs</a></td><td>22</td><td>0</td><td>LG</td><td>FP4 양자화 fault 내성 포맷 설계로 하드웨어 신뢰성 중심임</td></tr>
<tr><td>426</td><td><a href='https://arxiv.org/abs/2612.13889'>Reflections of Human Mathematical Cognition in NLP Corpora and Large Language Models</a></td><td>22</td><td>0</td><td>NLP</td><td>코퍼스 통계와 수학 인지 비교 분석, robotics 무관</td></tr>
<tr><td>427</td><td><a href='https://arxiv.org/abs/2612.13892'>Who Killed the Refinement Model? Revisiting the Transformer-based Architecture for Sequence Labeling</a></td><td>22</td><td>0</td><td>NLP</td><td>sequence labeling refinement 모델의 exposure bias 해결, robotics 무관</td></tr>
<tr><td>428</td><td><a href='https://arxiv.org/abs/2612.14819'>Towards Training Compact Encoders on Large Language Model Annotated Labels to Check Disclosures in Financial Reports</a></td><td>22</td><td>0</td><td>NLP</td><td>독일 재무보고 공시 점검용 compact encoder 학습 pipeline임. 응용 사례이고 robotics 무관함</td></tr>
<tr><td>429</td><td><a href='https://arxiv.org/abs/2612.14867'>Beyond the Cookie Theft: Topic Modelling for Stimulus-Agnostic CIU Derivation in Picture Description Tasks</a></td><td>22</td><td>0</td><td>NLP</td><td>그림 묘사 과제에서 topic modelling으로 CIU를 도출함. 치매 음성 분석 응용이고 robotics 무관함</td></tr>
<tr><td>430</td><td><a href='https://arxiv.org/abs/2612.14029'>DecodingTrust-Lab: A Unified Red-Teaming Platform for Scientific LLM Agents</a></td><td>22</td><td>0</td><td>AI</td><td>과학 에이전트 CBRN red-teaming 플랫폼임. 안전 평가이고 무관함</td></tr>
<tr><td>431</td><td><a href='https://arxiv.org/abs/2612.14219'>TMerge: Serializable Execution for Concurrent AI Agents at Parallel Speed</a></td><td>22</td><td>0</td><td>AI</td><td>동시 agent 작업 merge 시스템임. 시스템 엔지니어링이고 무관함</td></tr>
<tr><td>432</td><td><a href='https://arxiv.org/abs/2612.14334'>Perturbation-Prior Routing Regularization for Sparse Visual Expert Adapters</a></td><td>22</td><td>0</td><td>CV</td><td>sparse visual expert adapter 라우팅 regularizer임. CIFAR 0.5~1점 개선 수준임</td></tr>
<tr><td>433</td><td><a href='https://arxiv.org/abs/2612.14382'>GMM-RAG:A Cross-Modal Retrieval-Augmented Generation Framework via Graph Enhancement and Unified Multimodal Embedding</a></td><td>22</td><td>0</td><td>Multimodal</td><td>그래프 강화 multimodal RAG 프레임워크임. 기존 구성요소 조합이고 신규성 낮음</td></tr>
<tr><td>434</td><td><a href='https://arxiv.org/abs/2612.15396'>SwitchXL-Think - Pick Any Language of Thought: A Cold-Start Recipe for Switchable Reasoning Languages in LLMs</a></td><td>22</td><td>0</td><td>NLP</td><td>추론 언어를 요청별로 바꾸는 SFT recipe임. 작은 모델과 소규모 데이터임</td></tr>
<tr><td>435</td><td><a href='https://arxiv.org/abs/2612.14304'>Collision Avoidance Driving Behavior Reference Models (CA-DBRMs): An emerging safety tool for ADS researchers, developers and regulators</a></td><td>20</td><td>3</td><td>AI</td><td>자율주행 충돌회피 driver behavior reference model 워크숍 요약임. 연구 기여 아닌 정리글임</td></tr>
<tr><td>436</td><td><a href='https://arxiv.org/abs/2612.14267'>Social touch from a humanoid robot can modulate medial frontal negativity</a></td><td>20</td><td>2</td><td>HRI</td><td>로봇 접촉의 EEG 효과 심리 실험으로 학습·embodied AI와 거의 무관함</td></tr>
<tr><td>437</td><td><a href='https://arxiv.org/abs/2612.14147'>Layer-Wise Analysis of SAM 2.1 Hiera-B+ Visual Encoder Representations for Flow-Based Anomaly Localization</a></td><td>20</td><td>1</td><td>CV</td><td>SAM2 encoder layer 선택 ablation 위주의 산업 이상 국소화 분석</td></tr>
<tr><td>438</td><td><a href='https://arxiv.org/abs/2612.13959'>DTLPAC: Arithmetic Circuit for Scalable Decision-Theoretic Logic Programming</a></td><td>20</td><td>1</td><td>AI</td><td>decision-theoretic logic program 근사 solver임. 의사결정 기호 추론이나 로봇 적용 없음</td></tr>
<tr><td>439</td><td><a href='https://arxiv.org/abs/2612.13873'>FourRestore: Exploring Lightweight Architectures for Composite Image Restoration</a></td><td>20</td><td>0</td><td>CV</td><td>경량 이미지 복원 아키텍처 탐색이고 workshop 수준 incremental</td></tr>
<tr><td>440</td><td><a href='https://arxiv.org/abs/2612.14232'>DiGAConv: Diffusion-driven Guidance-modulated Adaptive Convolution for Pansharpening</a></td><td>20</td><td>0</td><td>CV</td><td>pansharpening용 diffusion 안내 adaptive conv이고 도메인 incremental</td></tr>
<tr><td>441</td><td><a href='https://arxiv.org/abs/2612.14380'>Uni-Nutri: A Unified Framework for Food Nutrition Estimation with Arbitrary RGB-Anchored Modality Combinations</a></td><td>20</td><td>0</td><td>Multimodal</td><td>음식 영양 추정의 결측 modality 대응 모듈 조합, incremental</td></tr>
<tr><td>442</td><td><a href='https://arxiv.org/abs/2612.14528'>Mask-Free Defect Image Generation with Defect Prior Distillation</a></td><td>20</td><td>0</td><td>Generative</td><td>산업 결함 이미지 생성용 LoRA-MoE와 증류, 응용 중심</td></tr>
<tr><td>443</td><td><a href='https://arxiv.org/abs/2612.14933'>EchoPed-Agent: A Traceable Multi-Agent Framework for Pediatric Echocardiography Diagnosis</a></td><td>20</td><td>0</td><td>CV</td><td>소아 심초음파 진단용 멀티 에이전트 파이프라인임. 의료 응용으로 로봇 관련성 없음</td></tr>
<tr><td>444</td><td><a href='https://arxiv.org/abs/2612.14176'>NOVA: Neural Observation for Informative-Redundant View Auditing in Learning with Noisy Labels</a></td><td>20</td><td>0</td><td>LG</td><td>noisy label 학습용 neuron 단위 early-learning 감사임. 로봇 무관함</td></tr>
<tr><td>445</td><td><a href='https://arxiv.org/abs/2612.14331'>Towards Autonomous Scientific Intelligence</a></td><td>20</td><td>0</td><td>LG</td><td>자율 과학 지능 방향을 논하는 포지션 페이퍼임. 실험 근거 없음</td></tr>
<tr><td>446</td><td><a href='https://arxiv.org/abs/2612.14753'>Bridging Representation and Optimization in Physics-Informed Neural Networks via Spectrum-Aware Feasible Manifold Learning</a></td><td>20</td><td>0</td><td>LG</td><td>PINN용 spectrum-aware 플러그인임. 로봇 무관함</td></tr>
<tr><td>447</td><td><a href='https://arxiv.org/abs/2612.15332'>Minute-Scale Forecasting of AI Data-Center Power and Cooling Load Using GPU-Level Telemetry</a></td><td>20</td><td>0</td><td>LG</td><td>데이터센터 전력 예측 응용 연구라 로보틱스와 무관함</td></tr>
<tr><td>448</td><td><a href='https://arxiv.org/abs/2612.15360'>PRESAGE: Early Pathogen Detection via Interpretable Neural Sequence Modeling on Multi-Modal Agricultural IoT Data</a></td><td>20</td><td>0</td><td>LG</td><td>농업 IoT 병해 조기 예측이며 시뮬레이션 평가라 로보틱스와 무관함</td></tr>
<tr><td>449</td><td><a href='https://arxiv.org/abs/2612.15384'>How Trustworthy Are Partial Spoof Detectors? A Cross-Domain Operational Audit for Speaker Recognition</a></td><td>20</td><td>0</td><td>LG</td><td>partial spoof 탐지기 audit 연구로 로보틱스와 무관함</td></tr>
<tr><td>450</td><td><a href='https://arxiv.org/abs/2612.13750'>FineSum: Compact LLM Adaptation for Enterprise Issue Summarization and KB Retrieval</a></td><td>20</td><td>0</td><td>NLP</td><td>enterprise 이슈 요약용 distillation, 응용 incremental이고 robotics 무관</td></tr>
<tr><td>451</td><td><a href='https://arxiv.org/abs/2612.14539'>AfricanHealth Lingual: A 546-Hour Parallel Scripted Maternal and Child Health Speech Corpus for Four Nigerian Languages</a></td><td>20</td><td>0</td><td>NLP</td><td>나이지리아 4개 언어 건강 음성 corpus 구축과 ASR baseline임. 자원 논문이고 robotics 무관함</td></tr>
<tr><td>452</td><td><a href='https://arxiv.org/abs/2612.14602'>Content-Stratified Evaluation of Adapted Neural-Codec TTS for Health Communication in Low Resource Languages</a></td><td>20</td><td>0</td><td>NLP</td><td>저자원 언어 건강 TTS의 청취 평가 연구임. 방법 novelty 없고 robotics 무관함</td></tr>
<tr><td>453</td><td><a href='https://arxiv.org/abs/2612.14920'>Automated Arabic Employment Contract Compliance Review under the Saudi Labor Law: The AraEmpCont Dataset and a Comparison of Fine-Tuning, RAG, and Hybrid LLM Approaches</a></td><td>20</td><td>0</td><td>NLP</td><td>아랍어 고용계약 컴플라이언스 dataset과 fine-tuning/RAG 비교임. 응용 사례이고 robotics 무관함</td></tr>
<tr><td>454</td><td><a href='https://arxiv.org/abs/2612.15303'>Can a Language Model Lose Its Global Workspace Without Changing Its Behavior?</a></td><td>20</td><td>0</td><td>LG</td><td>LLM global workspace 판정의 검증 가능성 논의임. 철학적 성격이 강하고 응용 약함</td></tr>
<tr><td>455</td><td><a href='https://arxiv.org/abs/2612.13965'>Aldebaran: Algorithm-system Co-design via Micro-cluster Balancing and Adaptive Query Searching for Retrieval-Augmented Generation</a></td><td>20</td><td>0</td><td>LG</td><td>RAG 분산 vector 검색 시스템 최적화임. 로보틱스와 무관함</td></tr>
<tr><td>456</td><td><a href='https://arxiv.org/abs/2612.13974'>Choosing the Second Check: Provenance-Guided Verification for AI Agents</a></td><td>20</td><td>0</td><td>AI</td><td>provenance 기반 검증 경로 선택이나 시뮬레이션 프로토콜뿐임. 실증 없음</td></tr>
<tr><td>457</td><td><a href='https://arxiv.org/abs/2612.14731'>Verification of Thoughts: Leveraging Intermediate Thoughts for Unsupervised LLM Output Verification</a></td><td>20</td><td>0</td><td>NLP</td><td>CoT 중간 단계로 LLM 답 검증함. 표 데이터 QA 한정임</td></tr>
<tr><td>458</td><td><a href='https://arxiv.org/abs/2612.15066'>SafeGuide: From Refusal to Positive Guidance, A Large-Scale Bilingual Dataset for LLM Safety Alignment</a></td><td>20</td><td>0</td><td>NLP</td><td>이중언어 LLM safety SFT 데이터셋임. 무관함</td></tr>
<tr><td>459</td><td><a href='https://arxiv.org/abs/2612.15218'>ManiDF: A Manifold Distortion Field for Irregular Multivariate Time Series Forecasting</a></td><td>20</td><td>0</td><td>LG</td><td>불규칙 다변량 시계열 예측 모듈임. 무관함</td></tr>
<tr><td>460</td><td><a href='https://arxiv.org/abs/2612.15333'>Multiplicity Amnesia and Paralysis in LLM Data Agents</a></td><td>20</td><td>0</td><td>AI</td><td>SQL agent의 다중 가설 검정 실패 연구임. 사전등록 설계는 좋으나 무관함</td></tr>
<tr><td>461</td><td><a href='https://arxiv.org/abs/2612.14633'>RADNet: Retinex-based adaptive spatial diffusion network for thermal-guided low-light UAV image enhancement</a></td><td>18</td><td>1</td><td>CV</td><td>열화상 안내 저조도 UAV 영상 개선 모듈 조합</td></tr>
<tr><td>462</td><td><a href='https://arxiv.org/abs/2612.14707'>Rethinking Mapping Conflicts in Joint Low-Light Image Enhancement and Deblurring</a></td><td>18</td><td>1</td><td>CV</td><td>저조도 향상과 deblurring 결합 prior 모듈, incremental</td></tr>
<tr><td>463</td><td><a href='https://arxiv.org/abs/2612.15217'>OTKnow: Measuring Closed-Book Factual Knowledge of Operational Technology Devices in LLMs</a></td><td>18</td><td>1</td><td>NLP</td><td>OT 장비 지식 benchmark로 기여가 평가 데이터셋에 한정됨</td></tr>
<tr><td>464</td><td><a href='https://arxiv.org/abs/2612.13994'>MM-PET-AI: Unified Whole-Body Lesion Segmentation across FDG, DOTATATE, and PSMA PET/CT</a></td><td>18</td><td>0</td><td>CV</td><td>PET/CT 병변 분할 의료 응용이고 모델 조합 위주</td></tr>
<tr><td>465</td><td><a href='https://arxiv.org/abs/2612.14375'>$A^2$-R1: Aesthetics Censorship Circumvention via Reinforcement Learning</a></td><td>18</td><td>0</td><td>Generative</td><td>anti-aesthetic prompt rewriter를 RL로 학습, 응용 틈새 주제</td></tr>
<tr><td>466</td><td><a href='https://arxiv.org/abs/2612.14605'>PathoAlign: Pathology-Adapted Dense Correspondence for Gigapixel Whole-Slide Image Registration</a></td><td>18</td><td>0</td><td>CV</td><td>병리 whole-slide registration 응용이고 로보틱스 무관</td></tr>
<tr><td>467</td><td><a href='https://arxiv.org/abs/2612.14688'>Multi-Aspect Affective Representation Enhancement for Low-Shot Single-Source Domain Generalization in Visual Emotion Recognition</a></td><td>18</td><td>0</td><td>CV</td><td>감정 인식 domain generalization의 CLIP 기반 multi-aspect 모듈 조합</td></tr>
<tr><td>468</td><td><a href='https://arxiv.org/abs/2612.15021'>LesionTrace: A Weakly-Supervised Lesion-Grounded Change Detection for Disease Activity Monitoring in Longitudinal Retinal Imaging</a></td><td>18</td><td>0</td><td>CV</td><td>망막 OCT 병변 변화 검출 의료 응용임. 로봇 무관함</td></tr>
<tr><td>469</td><td><a href='https://arxiv.org/abs/2612.15315'>MoLaW: Motion-Aligned Laplace-Pole Memory with Wavelet Refinement for All-in-One Video Restoration</a></td><td>18</td><td>0</td><td>Video</td><td>올인원 비디오 복원 모델임. 로봇 무관함</td></tr>
<tr><td>470</td><td><a href='https://arxiv.org/abs/2612.15465'>CellUDA: Unsupervised Domain Adaptation for Cell Classification in Histopathology</a></td><td>18</td><td>0</td><td>CV</td><td>병리 세포 분류 UDA임. 도메인 한정임</td></tr>
<tr><td>471</td><td><a href='https://arxiv.org/abs/2612.14203'>HeteroMix: Dominance-Aware Time-Frequency Fusion for Heterogeneous Multivariate Time Series Forecasting</a></td><td>18</td><td>0</td><td>LG</td><td>다변량 시계열 예측의 시간-주파수 융합임. incremental임</td></tr>
<tr><td>472</td><td><a href='https://arxiv.org/abs/2612.14272'>Beyond Shared Metrics: Learning Target-Aware Metrics for Protein-Ligand Affinity Ranking</a></td><td>18</td><td>0</td><td>LG</td><td>단백질-리간드 친화도 순위용 target-aware metric임. 로봇 무관함</td></tr>
<tr><td>473</td><td><a href='https://arxiv.org/abs/2612.15016'>Multi-LoRA Training: Synchronization Is All Devices Don&#x27;t Need</a></td><td>18</td><td>0</td><td>LG</td><td>multi-LoRA 학습 시스템 최적화임. 로봇 무관함</td></tr>
<tr><td>474</td><td><a href='https://arxiv.org/abs/2612.13754'>Large language models&#x27; biased associations towards people with HIV</a></td><td>18</td><td>0</td><td>NLP</td><td>LLM의 HIV 편향 연상 평가, robotics 무관</td></tr>
<tr><td>475</td><td><a href='https://arxiv.org/abs/2612.14092'>Instruction Distillation for Startup Pitch Ranking: LLMs as a Scalable First-Pass Filter</a></td><td>18</td><td>0</td><td>NLP</td><td>스타트업 피치 랭킹용 instruction distillation, 응용 사례로 robotics 무관</td></tr>
<tr><td>476</td><td><a href='https://arxiv.org/abs/2612.15124'>A Survey on Representing Linguistic Style: Challenges and Opportunities</a></td><td>18</td><td>0</td><td>NLP</td><td>언어 스타일 표현 survey임. 로보틱스와 무관함</td></tr>
<tr><td>477</td><td><a href='https://arxiv.org/abs/2612.15189'>CoSTA: Conversation State-Aware Routing for Multi-Turn Assistants</a></td><td>18</td><td>0</td><td>NLP</td><td>multi-turn LLM 라우팅 분류기임. 엔터프라이즈 응용 중심임</td></tr>
<tr><td>478</td><td><a href='https://arxiv.org/abs/2612.13924'>PatchlessBench: Can Coding Agents Spot High-Severity Fixes Inside the Patchless Window?</a></td><td>18</td><td>0</td><td>AI</td><td>보안 패치 탐지 코딩 에이전트 벤치마크임. 무관함</td></tr>
<tr><td>479</td><td><a href='https://arxiv.org/abs/2612.14480'>Graph-grounded LLM Agent for Self-evolving Analog Testbench Generation</a></td><td>18</td><td>0</td><td>AI</td><td>아날로그 회로 testbench 생성 LLM agent임. 응용 특화임</td></tr>
<tr><td>480</td><td><a href='https://arxiv.org/abs/2612.14632'>Class-Aware Fuzzy Prototype-Based EEG Workload Classification with Cross-Subject and Cross-Session Generalization</a></td><td>18</td><td>0</td><td>LG</td><td>EEG workload 분류용 fuzzy prototype 방법임. 소규모 도메인 특화임</td></tr>
<tr><td>481</td><td><a href='https://arxiv.org/abs/2612.13795'>Designing a Rigid-Panel Robot Mouth for Animation and Practical Effects</a></td><td>15</td><td>3</td><td>Robotics</td><td>애니매트로닉 입 기계 설계로 학습·embodied AI와 거리 멀고 정성 평가만 있음</td></tr>
<tr><td>482</td><td><a href='https://arxiv.org/abs/2612.14325'>Topology-Aware Ensemble Learning with Native-Resolution Refinement for UAV Pavement Crack Segmentation</a></td><td>15</td><td>1</td><td>CV</td><td>UAV 균열 분할 대회식 7개 모델 앙상블이고 transductive 사용 포함</td></tr>
<tr><td>483</td><td><a href='https://arxiv.org/abs/2612.15425'>An Adaptive Multi-Agent Framework for Decentralized Bounding-Box Fusion in Object Detection</a></td><td>15</td><td>1</td><td>CV</td><td>bounding box 융합을 멀티 에이전트로 재구성함. WBF를 재현하는 수준임</td></tr>
<tr><td>484</td><td><a href='https://arxiv.org/abs/2612.13957'>3D INRs that Fit: Implicit Neural Representations for MRI Reconstruction on Various Datasets and Hardware</a></td><td>15</td><td>0</td><td>CV</td><td>MRI INR 재구성 4쪽 short paper이고 로보틱스 무관</td></tr>
<tr><td>485</td><td><a href='https://arxiv.org/abs/2612.13987'>Learning to Route with Fuzzy Radial Sets for Text-Guided Segmentation</a></td><td>15</td><td>0</td><td>CV</td><td>흉부 X-ray text-guided segmentation의 module 조합 incremental</td></tr>
<tr><td>486</td><td><a href='https://arxiv.org/abs/2612.14327'>A Transfer Learning Framework for Cross-Lingual Visual Speech Recognition with Script-Aware Transliteration</a></td><td>15</td><td>0</td><td>CV</td><td>비라틴 문자 립리딩 전이 학습 실험 보고, 새 원리 없음</td></tr>
<tr><td>487</td><td><a href='https://arxiv.org/abs/2612.14561'>Morph-VTON: Morphology-aware Virtual Try-on for Individualized Garment Adaptation</a></td><td>15</td><td>0</td><td>Generative</td><td>가상 피팅 diffusion에 3D 몸 형상 adapter 추가, 응용 incremental</td></tr>
<tr><td>488</td><td><a href='https://arxiv.org/abs/2612.14987'>Unsupervised Tissue Segmentation of Histopathological Whole Slide Images</a></td><td>15</td><td>0</td><td>CV</td><td>병리 슬라이드 비지도 조직 분할로 고전 기법 조합임. 로봇 무관함</td></tr>
<tr><td>489</td><td><a href='https://arxiv.org/abs/2612.13759'>Next-Generation ETA Prediction: Uncertainty-Aware Probabilistic Multi-Task Modeling for On-Demand Delivery</a></td><td>15</td><td>0</td><td>LG</td><td>배달 ETA 예측 산업 시스템 보고임. 로봇 무관함</td></tr>
<tr><td>490</td><td><a href='https://arxiv.org/abs/2612.14168'>LePallas: Lean-Assisted Formal Verification of TPU Pallas Kernels</a></td><td>15</td><td>0</td><td>LG</td><td>TPU Pallas 커널 형식 검증임. 로봇 무관함</td></tr>
<tr><td>491</td><td><a href='https://arxiv.org/abs/2612.14519'>LoopChem: Addressing Representation Alignment and Derivation-State Decay across Loops in Molecular String Generation</a></td><td>15</td><td>0</td><td>LG</td><td>분자 SMILES 생성용 looped transformer임. 로봇 무관함</td></tr>
<tr><td>492</td><td><a href='https://arxiv.org/abs/2612.14689'>Attention and Saliency in AI Weather Forecasts for Multi-Regional Energy System Modeling</a></td><td>15</td><td>0</td><td>LG</td><td>AI 기상 예보 attention을 에너지 시스템에 쓴 분석임. 로봇 무관함</td></tr>
<tr><td>493</td><td><a href='https://arxiv.org/abs/2612.14985'>TreeSweeper: Expected Permutation Feature Importance for Decision Tree Ensembles</a></td><td>15</td><td>0</td><td>LG</td><td>결정 트리 앙상블 permutation importance의 정확 계산임. 로봇 무관함</td></tr>
<tr><td>494</td><td><a href='https://arxiv.org/abs/2612.15163'>fpsketch: GPU-friendly min-max Tanimoto similarity for count fingerprints</a></td><td>15</td><td>0</td><td>LG</td><td>분자 fingerprint 유사도 계산 가속 도구라 로보틱스와 무관함</td></tr>
<tr><td>495</td><td><a href='https://arxiv.org/abs/2612.15449'>Time-Domain Similarity Search on a Reconfigurable CAM with Latch-Based Top-1 and Fixed-Radius Selection</a></td><td>15</td><td>0</td><td>LG</td><td>CAM 기반 유사도 검색 회로 설계로 robotics와 무관하며 하드웨어 최적화 중심임</td></tr>
<tr><td>496</td><td><a href='https://arxiv.org/abs/2612.14018'>Mapping Retailer Assortments onto Aid Categories: Multilingual Product Categorisation on the CPU for Cash and Voucher Assistance</a></td><td>15</td><td>0</td><td>NLP</td><td>상품 분류용 CPU bi-encoder, 응용 위주로 robotics 무관</td></tr>
<tr><td>497</td><td><a href='https://arxiv.org/abs/2612.15075'>Graph-Based Evidence Retrieval and System 1 Decisions for Insurance Question Answering in Persian and English</a></td><td>15</td><td>0</td><td>NLP</td><td>페르시아어·영어 보험 QA용 evidence graph 파이프라인 비교임. 도메인 특화임</td></tr>
<tr><td>498</td><td><a href='https://arxiv.org/abs/2612.14236'>CEPlace: Nonsmooth Global Placement via Collapse-Expand Alternation</a></td><td>15</td><td>0</td><td>AI</td><td>칩 global placement 최적화임. HPWL 1~3% 개선이고 무관함</td></tr>
<tr><td>499</td><td><a href='https://arxiv.org/abs/2612.14245'>ATLAS: Agentic Template-Centric Log Search for Interactive Root Cause Analysis</a></td><td>15</td><td>0</td><td>AI</td><td>로그 검색 agent와 벤치마크임. 응용 위주이고 무관함</td></tr>
<tr><td>500</td><td><a href='https://arxiv.org/abs/2612.14827'>AgentApp: Bridging Personalized and Collective Patterns for Mobile App Usage Prediction via Collaborative LLM Agents</a></td><td>15</td><td>0</td><td>AI</td><td>모바일 앱 사용 예측 multi-agent임. 응용 위주임</td></tr>
<tr><td>501</td><td><a href='https://arxiv.org/abs/2612.14881'>Federated Learning with Locally Learned Spiking Neural Networks</a></td><td>15</td><td>0</td><td>LG</td><td>로컬 학습 SNN을 federated learning에 결합함. 신규성 낮고 무관함</td></tr>
<tr><td>502</td><td><a href='https://arxiv.org/abs/2612.15162'>Spatially and Temporally Varying Biomechanical Priors for Longitudinal Registration of the Developing Brain</a></td><td>15</td><td>0</td><td>CV</td><td>뇌 발달 longitudinal registration임. 의료영상 특화임</td></tr>
<tr><td>503</td><td><a href='https://arxiv.org/abs/2612.15236'>CCVABench: Evaluating Virtual Agents in Telecom Contact Centers under Standard Operating Procedures</a></td><td>15</td><td>0</td><td>AI</td><td>통신 콘택트센터 SOP 준수 벤치마크임. 무관함</td></tr>
<tr><td>504</td><td><a href='https://arxiv.org/abs/2612.13786'>SkewGuard: Lineage-Guided Localization of Silent Feature Inconsistencies in Forecasting Pipelines</a></td><td>14</td><td>0</td><td>LG</td><td>예측 파이프라인의 feature 불일치 위치 진단임. 단일 시계열 실험이고 로봇 무관함</td></tr>
<tr><td>505</td><td><a href='https://arxiv.org/abs/2612.14033'>Knowledge distillation on regression tasks for healthcare time series using neural ordinary differential equations</a></td><td>14</td><td>0</td><td>LG</td><td>헬스케어 시계열 distillation임. 소규모이고 무관함</td></tr>
<tr><td>506</td><td><a href='https://arxiv.org/abs/2612.14618'>DNOF: Diverse Neural Oblique Forest for High Dimensional, Low Sample Size Tabular Learning</a></td><td>14</td><td>0</td><td>LG</td><td>HDLSS 표 데이터용 neural oblique forest임. 로봇 무관함</td></tr>
<tr><td>507</td><td><a href='https://arxiv.org/abs/2612.13798'>Human Understanding at Machine Speed: A Decision Model of Research Comprehension, with Conditional Bounds and Simulations</a></td><td>14</td><td>0</td><td>AI</td><td>연구 이해도 의사결정 모델 이론과 시뮬레이션임. 실험 없고 로보틱스와 무관함</td></tr>
<tr><td>508</td><td><a href='https://arxiv.org/abs/2612.14284'>Layout Complexity Does Not Predict Extraction Loss: A Pre-Registered Test of a Routing Signal for Small and Large Language Models</a></td><td>14</td><td>0</td><td>AI</td><td>PDF layout 복잡도의 라우팅 신호 부정 결과임. 무관함</td></tr>
<tr><td>509</td><td><a href='https://arxiv.org/abs/2612.14968'>A Scheme-based Formalism for Explainable Argumentation in Decision Support Systems</a></td><td>14</td><td>0</td><td>AI</td><td>argumentation 기반 설명 가능 DSS 형식론임. 무관함</td></tr>
<tr><td>510</td><td><a href='https://arxiv.org/abs/2612.14831'>Agentic Design of Architectural Brick Models</a></td><td>12</td><td>1</td><td>AI</td><td>건축 brick 모델 agentic 설계임. 응용 특화이고 신규성 낮음</td></tr>
<tr><td>511</td><td><a href='https://arxiv.org/abs/2612.14386'>UniTabBank: A Large Scale Multi-Lingual, Multi-Layout, Multi-Type, Multi-Format Dataset for Table Detection</a></td><td>12</td><td>0</td><td>CV</td><td>표 검출 데이터셋과 YOLO 기반 모델, 데이터 기여 위주</td></tr>
<tr><td>512</td><td><a href='https://arxiv.org/abs/2612.14396'>A unified model for multitracer PET-only brain parcellation and quantification</a></td><td>12</td><td>0</td><td>CV</td><td>PET-only 뇌 분할 의료 모델이고 로보틱스 무관</td></tr>
<tr><td>513</td><td><a href='https://arxiv.org/abs/2612.14497'>Depth-Guided Colonoscopy Region Segmentation via Diffusion-Based Temporal Modeling</a></td><td>12</td><td>0</td><td>CV</td><td>대장내시경 영역 분할 5쪽 의료 응용</td></tr>
<tr><td>514</td><td><a href='https://arxiv.org/abs/2612.14524'>GeoRefiner: Ephemeris- and Attitude-Free Georeferencing of Satellite Imagery via Deep Feature Matching and Rational Function Models</a></td><td>12</td><td>0</td><td>CV</td><td>위성 영상 georeferencing 파이프라인이고 로보틱스 무관</td></tr>
<tr><td>515</td><td><a href='https://arxiv.org/abs/2612.14768'>Collaborative Degradation Removal and Anatomical Preservation for Fundus Image Restoration</a></td><td>12</td><td>0</td><td>CV</td><td>안저 영상 복원 네트워크 모듈 조합</td></tr>
<tr><td>516</td><td><a href='https://arxiv.org/abs/2612.15203'>SAGE-Net: Surrounding context Aware Gender and Age Estimation Network for Mobile Devices</a></td><td>12</td><td>0</td><td>CV</td><td>모바일용 나이와 성별 추정 경량망임. incremental이고 무관함</td></tr>
<tr><td>517</td><td><a href='https://arxiv.org/abs/2612.13762'>Continuous Quantification of Intervertebral Disc Degeneration on T2-Weighted MRI Using Interpretable Additive Models</a></td><td>12</td><td>0</td><td>LG</td><td>추간판 퇴행 MRI 정량화임. 의료 응용이고 무관함</td></tr>
<tr><td>518</td><td><a href='https://arxiv.org/abs/2612.13788'>PKET: A Transformer with Photonic Kernel Self-Attention for Rotating Machinery Fault Diagnosis</a></td><td>12</td><td>0</td><td>LG</td><td>회전 기계 고장 진단용 photonic kernel transformer임. 로봇 무관함</td></tr>
<tr><td>519</td><td><a href='https://arxiv.org/abs/2612.14019'>KVBytePack: Diagnosing Byte-Level Prompt-Cache Breaks and Modeling Byte-Exact KV-Cache Compression</a></td><td>12</td><td>0</td><td>LG</td><td>prompt cache 깨짐 진단 SDK임. 엔지니어링 도구임</td></tr>
<tr><td>520</td><td><a href='https://arxiv.org/abs/2612.14070'>CoINA: Bridging Privacy and Performance in Multi-Domain Service Function Chain Partitioning with Communication-Native Attention</a></td><td>12</td><td>0</td><td>LG</td><td>6G 네트워크 SFC 분할용 프라이버시 attention임. 로봇 무관함</td></tr>
<tr><td>521</td><td><a href='https://arxiv.org/abs/2612.14406'>Near-Balanced Signed Graph Learning &amp; Filtering for Depression Score Prediction</a></td><td>12</td><td>0</td><td>LG</td><td>fMRI 우울 점수 예측용 signed graph임. 로봇 무관함</td></tr>
<tr><td>522</td><td><a href='https://arxiv.org/abs/2612.14667'>Enhancing Multimodal Emotion Recognition with Swin Transformers and Dynamic Weighted Gating for Federated Learning on Edge Devices</a></td><td>12</td><td>0</td><td>Multimodal</td><td>연합학습 기반 감정 인식 파이프라인임. 로봇 무관함</td></tr>
<tr><td>523</td><td><a href='https://arxiv.org/abs/2612.15055'>When Do Activation Lookups Accelerate Verifiable Inference?</a></td><td>12</td><td>0</td><td>LG</td><td>검증 가능 추론의 activation lookup 비용 분석임. 로봇 무관함</td></tr>
<tr><td>524</td><td><a href='https://arxiv.org/abs/2612.14291'>Larynx segmentation in mid-sagittal speech production real-time MRI</a></td><td>12</td><td>0</td><td>CV</td><td>발화 real-time MRI larynx segmentation, robotics 무관</td></tr>
<tr><td>525</td><td><a href='https://arxiv.org/abs/2612.14974'>When Does Joint Training Help Arabic Sarcasm, Sentiment, and Stance Detection?</a></td><td>12</td><td>0</td><td>NLP</td><td>아랍어 풍자·감성 joint training 비교 분석임. 로보틱스와 무관하고 범위 좁음</td></tr>
<tr><td>526</td><td><a href='https://arxiv.org/abs/2612.15190'>Pac{ì}MT: Advancing Machine Translation for Underserved Eastern Lombard</a></td><td>12</td><td>0</td><td>NLP</td><td>롬바르드어 기계번역 저자원 사례임. 로보틱스와 무관함</td></tr>
<tr><td>527</td><td><a href='https://arxiv.org/abs/2612.13814'>SDGYM Benchmarking generative relational models for synthetic data generation</a></td><td>12</td><td>0</td><td>LG</td><td>관계형 합성 데이터 생성 벤치마크임. 신규성 낮고 무관함</td></tr>
<tr><td>528</td><td><a href='https://arxiv.org/abs/2612.14857'>Information-Extraction Enhanced Retrieval-Augmented Generation for Input-Query Determination of Surgical Risk Calculation Tools</a></td><td>12</td><td>0</td><td>NLP</td><td>수술 위험 계산기 입력 추출 RAG임. 의료 응용임</td></tr>
<tr><td>529</td><td><a href='https://arxiv.org/abs/2612.15129'>Multi-level Equivalent Parallel Exam Papers Generation via Heterogeneous Graph-based Reinforcement Learning</a></td><td>12</td><td>0</td><td>RL</td><td>시험지 생성용 graph RL임. 교육 응용임</td></tr>
<tr><td>530</td><td><a href='https://arxiv.org/abs/2612.15137'>Atlas-Patent: Developing a High-Fidelity Search Agent for Patent Practice</a></td><td>12</td><td>0</td><td>AI</td><td>특허 검색 agent 개발 보고임. 무관함</td></tr>
<tr><td>531</td><td><a href='https://arxiv.org/abs/2612.15285'>Each Base Learner Should Have Unique Features: Interpretable Stacked Generalization in Audio-based Developmental Health Screening</a></td><td>12</td><td>0</td><td>LG</td><td>아동 음성 발달 선별용 stacking임. 81명 소규모 응용임</td></tr>
<tr><td>532</td><td><a href='https://arxiv.org/abs/2612.14434'>SATO: A Scheduling Harness for Turning SOPs into Single-Worker Work Orders</a></td><td>10</td><td>1</td><td>AI</td><td>SOP를 작업 지시로 바꾸는 LLM 스케줄링 harness임. 발효 실험실 응용이고 기여 작음</td></tr>
<tr><td>533</td><td><a href='https://arxiv.org/abs/2612.14191'>How Missing Labels Change Focal-Loss Comparisons in Pedestrian Attribute Recognition</a></td><td>10</td><td>0</td><td>CV</td><td>보행자 속성 인식 평가 프로토콜 소규모 분석이고 기여 미미</td></tr>
<tr><td>534</td><td><a href='https://arxiv.org/abs/2612.14292'>Geometric quality assessment of 3D-printed concrete using structure from motion point clouds</a></td><td>10</td><td>0</td><td>3D Vision</td><td>3D 프린팅 콘크리트 point cloud 품질 평가 워크플로 사례 연구</td></tr>
<tr><td>535</td><td><a href='https://arxiv.org/abs/2612.14293'>Learning to find printed layers in concrete point clouds</a></td><td>10</td><td>0</td><td>3D Vision</td><td>콘크리트 층 경계를 Extra-Trees로 회귀하는 소규모 응용</td></tr>
<tr><td>536</td><td><a href='https://arxiv.org/abs/2612.14919'>ClinStab: Stability-Oriented Learning for Medical Time Series via Dual-Stream Alignment</a></td><td>10</td><td>0</td><td>LG</td><td>의료 시계열 EEG·ECG 안정성 모듈이고 로보틱스 무관</td></tr>
<tr><td>537</td><td><a href='https://arxiv.org/abs/2612.14922'>CzurDoc: A Two-Stage Multitask Pipeline for Document Rectification and Mode-Conditioned Enhancement</a></td><td>10</td><td>0</td><td>CV</td><td>문서 보정·향상 기술 보고서, 엔지니어링 시스템</td></tr>
<tr><td>538</td><td><a href='https://arxiv.org/abs/2612.15165'>Evaluation of nnU-Net for FCD II Lesion Segmentation in FLAIR MRI</a></td><td>10</td><td>0</td><td>CV</td><td>nnU-Net의 FCD 병변 분할 평가임. 새로움이 없고 로봇 무관함</td></tr>
<tr><td>539</td><td><a href='https://arxiv.org/abs/2612.14343'>FreshDebt: Freshness-Aware Scheduling for Shared Feature Pipelines</a></td><td>10</td><td>0</td><td>LG</td><td>feature 파이프라인 freshness 스케줄링임. 로봇 무관함</td></tr>
<tr><td>540</td><td><a href='https://arxiv.org/abs/2612.14511'>Fine-Tuning a Pretrained Actigraphy Transformer for Interpretable Mild Cognitive Impairment Classification</a></td><td>10</td><td>0</td><td>LG</td><td>actigraphy 모델의 MCI 분류 fine-tuning임. 의료 응용임</td></tr>
<tr><td>541</td><td><a href='https://arxiv.org/abs/2612.14516'>CIDER: Progressive Cell-Conditioning for Drug Synergy Prediction</a></td><td>10</td><td>0</td><td>LG</td><td>약물 시너지 예측임. 로봇 무관함</td></tr>
<tr><td>542</td><td><a href='https://arxiv.org/abs/2612.14558'>Probabilistic Time-aligned Tensor Decomposition for Spike Count Data</a></td><td>10</td><td>0</td><td>LG</td><td>스파이크 카운트용 tensor decomposition임. 신경과학 특화임</td></tr>
<tr><td>543</td><td><a href='https://arxiv.org/abs/2612.14895'>BeamMamba: Multi-Scale State Space Modeling for Efficient Wi-Fi Beamforming Feedback Classification</a></td><td>10</td><td>0</td><td>LG</td><td>Wi-Fi BFI 활동 인식용 Mamba임. 로봇 무관함</td></tr>
<tr><td>544</td><td><a href='https://arxiv.org/abs/2612.15419'>When English Says Only &quot;You&quot;: Script and Social Register in LLM Generation</a></td><td>10</td><td>0</td><td>NLP</td><td>로마자 표기가 호칭 register에 미치는 영향 연구임. 로보틱스와 무관함</td></tr>
<tr><td>545</td><td><a href='https://arxiv.org/abs/2612.13894'>git-signoff: Bringing Human Accountability Back to Agent-Powered Research</a></td><td>10</td><td>0</td><td>AI</td><td>에이전트 코드 리뷰 책임 프로토콜임. 연구 기여 약하고 무관함</td></tr>
<tr><td>546</td><td><a href='https://arxiv.org/abs/2612.14896'>DiscoAgent: LLM-Based Agents That Discover Context to Operationalize Theory in Trace-Based Learning Analytics</a></td><td>10</td><td>0</td><td>AI</td><td>학습 분석 지표 생성 LLM agent임. 교육 도메인임</td></tr>
<tr><td>547</td><td><a href='https://arxiv.org/abs/2612.15301'>Shared roots, national divides: Mapping the commercial data supply network for large language models</a></td><td>10</td><td>0</td><td>AI</td><td>LLM 데이터 공급망 네트워크 매핑임. 정책 연구이고 무관함</td></tr>
<tr><td>548</td><td><a href='https://arxiv.org/abs/2612.15324'>LeanASP: An Executable and Cross-Checked Formalisation of the Stable-Model Semantics in Lean 4</a></td><td>10</td><td>0</td><td>AI</td><td>ASP stable-model Lean 4 형식화임. 무관함</td></tr>
<tr><td>549</td><td><a href='https://arxiv.org/abs/2612.15475'>CLEER-Text: An Empirical Framework for Estimating Closed-Model Inference Energy from Pruned Proxies</a></td><td>10</td><td>0</td><td>AI</td><td>closed 모델 추론 에너지 추정 방법론임. 무관함</td></tr>
<tr><td>550</td><td><a href='https://arxiv.org/abs/2612.14216'>3D Convolutional Neural Network Fusion Model for Lung Nodule Detection</a></td><td>8</td><td>0</td><td>CV</td><td>2019년 데모 논문 수준의 폐 결절 검출 앙상블이고 낡은 방법</td></tr>
<tr><td>551</td><td><a href='https://arxiv.org/abs/2612.13757'>Supervised Machine Learning for Predicting Intimate Partner Violence from Population-Based Survey Data</a></td><td>8</td><td>0</td><td>LG</td><td>설문 데이터 기반 IPV 예측임. 표준 ML 파이프라인이고 로봇 무관함</td></tr>
<tr><td>552</td><td><a href='https://arxiv.org/abs/2612.14697'>Performance Analysis and Optimization for a Multi-tasking Federated Learning Framework</a></td><td>8</td><td>0</td><td>LG</td><td>다중 작업 연합학습 프레임워크 성능 분석임. 신규성 낮음</td></tr>
<tr><td>553</td><td><a href='https://arxiv.org/abs/2612.14718'>Graph Neural Networks versus Gated Recurrent Units Only for approximate bayesian MU-MIMO detectors</a></td><td>8</td><td>0</td><td>LG</td><td>MU-MIMO 검출용 GNN과 GRU 비교임. 로봇 무관함</td></tr>
<tr><td>554</td><td><a href='https://arxiv.org/abs/2612.14083'>Creation Method of Komorebi Design Using Deep Learning and Evolutionary Algorithm</a></td><td>8</td><td>0</td><td>CV</td><td>木漏れ日 디자인 생성용 진화 알고리즘임. 일본어 논문 번역이고 기여 작음</td></tr>
<tr><td>555</td><td><a href='https://arxiv.org/abs/2612.14695'>Measuring Visitor Attention through Kiosk Interaction Logs</a></td><td>8</td><td>0</td><td>AI</td><td>박물관 키오스크 로그로 관람 주의 측정함. 무관함</td></tr>
<tr><td>556</td><td><a href='https://arxiv.org/abs/2612.14855'>Lattice operations and negations on dual hesitant fuzzy sets and intuitionistic hesitant fuzzy sets</a></td><td>8</td><td>0</td><td>AI</td><td>hesitant fuzzy set 격자 연산 이론임. 무관함</td></tr>
<tr><td>557</td><td><a href='https://arxiv.org/abs/2612.15019'>Assessment of VIGIL Care, a Rule-Based Computerized System to Support the Nursing Process: A Randomized Controlled Trial</a></td><td>8</td><td>0</td><td>AI</td><td>간호 진단 CDSS RCT임. 무관함</td></tr>
<tr><td>558</td><td><a href='https://arxiv.org/abs/2612.15102'>W3-PPG: A synchronized multimodal dataset of PPG and inertial signals from multiple wearable devices</a></td><td>8</td><td>0</td><td>LG</td><td>웨어러블 PPG 데이터셋임. 무관함</td></tr>
<tr><td>559</td><td><a href='https://arxiv.org/abs/2612.13797'>A Controlled Benchmark of NeuralSound and Moises for Two-Stem Music Source Separation</a></td><td>6</td><td>0</td><td>Audio</td><td>상용 음원 분리 서비스 비교 벤치마크임. 이해충돌 있고 학술 기여 낮음</td></tr>
<tr><td>560</td><td><a href='https://arxiv.org/abs/2612.14658'>AI That Belongs to Us: Finding Common Ground in a Swiss Public Dialogue</a></td><td>6</td><td>0</td><td>AI</td><td>스위스 AI 공공 대화 분석임. 사회과학 성격이고 무관함</td></tr>
<tr><td>561</td><td><a href='https://arxiv.org/abs/2612.14701'>From AI-ready to Agent-ready: Towards New Paradigm of Scientific Data Sharing in Agentic AI Era</a></td><td>6</td><td>0</td><td>AI</td><td>agent-ready 과학 데이터 공유 정책 논의임. 기술 기여 없음</td></tr>
<tr><td>562</td><td><a href='https://arxiv.org/abs/2612.14714'>Visitor Acceptance of a Hybrid Human-AI Walking Tour</a></td><td>6</td><td>0</td><td>AI</td><td>인간-AI 도보 투어 수용도 설문임. n=34 파일럿이고 무관함</td></tr>
<tr><td>563</td><td><a href='https://arxiv.org/abs/2612.15460'>Performance Analysis of Deep Transfer Learning Model in Brain Tumor Classifications</a></td><td>5</td><td>0</td><td>CV</td><td>뇌종양 분류에 pretrained 모델을 비교한 것임. 신규성 없음</td></tr>
</tbody></table>

</details>
