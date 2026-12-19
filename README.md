# Sequential Repeated Leader Joy-of-Destruction Game

![oTree](https://img.shields.io/badge/oTree-5.10.4-blue)
![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![License: GPL v3](https://img.shields.io/badge/License-GPLv3-green.svg)
![Language](https://img.shields.io/badge/interface-Spanish-orange)

This repository contains an [oTree](https://www.otree.org/) implementation of a lab experiment on **leadership, social norms and intergroup antisocial behavior**. It is based on the *Joy of Destruction* (JoD) game: each participant can destroy part of the money of a member of the opposing team, at no gain to themselves. Each team has a **leader** who decides first and can send a **message** to their followers before the followers decide.

The Joy of Destruction game was introduced by Abbink & Sadrieh (2009), *The pleasure of being nasty* (see [References](#references)).

> The participant interface is in **Spanish**, and payments are in **Chilean pesos (CLP)**.

---

## Contents

- [Experimental design](#experimental-design)
- [Using the tasks separately](#using-the-tasks-separately)
- [Repository structure](#repository-structure)
- [Requirements](#requirements)
- [Installation and local use](#installation-and-local-use)
- [Running a lab session](#running-a-lab-session)
- [Deployment](#deployment)
- [Data](#data)
- [License](#license)
- [Suggested citation](#suggested-citation)
- [References](#references)

---

## Experimental design

Each session has **6 participants**, split into two teams of 3.

1. **Minimal group formation (`six_survey_random`).** Participants rate paintings by **Paul Klee** and **Wassily Kandinsky** and are assigned to *Team Klee* or *Team Kandinsky* based on their preferences. In each team one member is randomly chosen as **leader**; the other two are **followers**.
2. **Joy of Destruction, block 1: 9 rounds.** In each round every participant receives an endowment of **CLP 6,000** and decides how much of their counterpart's money to destroy. The counterpart is a member of the opposing team in the same role (leader vs. leader, follower vs. follower). The leader decides first and chooses a message for their followers, such as *"Don't destroy any money"* or *"I suggest destroying half of the money"*. Then the followers decide. Each participant keeps the same counterpart for all 9 rounds.
3. **Norm and belief elicitation.** In incentivized tasks, participants rate how socially appropriate it is to destroy different amounts (following Krupka & Weber, 2013) and predict how much their own leader, their teammates, and the opposing team's leader and followers will destroy.
4. **Role reshuffling (`reshuffle_roles`).** Leaders and followers are reassigned within each team.
5. **Joy of Destruction, block 2: 9 rounds**, with the new roles and a new counterpart.
6. **Post-experiment survey (`six_demograph_random`).** Demographics, social dominance orientation (SDO₇), personality (BFI-2-XS), risk aversion, political preferences, leader re-election and open comments.

**Payment.** Participants start with CLP 5,000 and can earn up to CLP 12,000. One randomly selected JoD round and one randomly selected question from the norm task are paid.

### The two versions

| Folder | Session config | App sequence |
|---|---|---|
| `JOD_game_messages/` | `6_JOD_RANDOM_MESSAGE` | `six_survey_random` → `six_JOD_MESSAGE` → `reshuffle_roles` → `six_JOD_MESSAGE_2` → `six_demograph_random` |
| `Inverted_JOD_game_messages/` | `INVERTED_JOD_RANDOM_MESSAGE` | `six_survey_random` → `six_JOD_MESSAGE_1` → `reshuffle_roles` → `six_JOD_MESSAGE_2` → `six_demograph_random` |

In the **inverted** version the game blocks run in the **reverse order** of the standard version, so order effects can be controlled for across conditions.

> ✏️ *Add the exact description of what differs between the two orderings.*

---

## Using the tasks separately

The experiment combines **three tasks**, and each can be reused on its own:

| Task | Where it lives | Depends on |
|---|---|---|
| **Minimal group paradigm** (Klee vs. Kandinsky) | App `six_survey_random` | Nothing |
| **Joy of Destruction game** (with leader messages) | App `six_JOD_MESSAGE` (block 1) or `six_JOD_MESSAGE_2` (block 2) | Team and role assignment |
| **Krupka & Weber norm elicitation** | Pages inside `six_JOD_MESSAGE` | Team assignment (to compute the modal answer within each team) |

The JoD game and the norm elicitation share an app. To use just one of them, you **edit that app's `page_sequence`** and keep only the pages listed below. In every case, create a new entry in `SESSION_CONFIGS` (in `settings.py`) with the `app_sequence` you need.

### 1. Minimal group paradigm only

- **App:** `six_survey_random`
- **Pages:** `wellcome`, `minimal_instructions`, `paint1`–`paint5` (painting ratings), `ShuffleWaitPage` (team assignment) and `Group1_*` / `Group2_*` (show each participant their team).
- **Static files:** the 10 paintings in `_static/` (`klee*.jpg` and `kandinsky*.jpg`).
- **Participant fields:** `group_artist`, `group_role`, `follower_type`.

```python
dict(
    name='minimal_group',
    display_name='Minimal group paradigm',
    app_sequence=['six_survey_random'],
    num_demo_participants=6,
),
```

> The same step also picks a leader in each team at random. If you only need the teams, remove the `Group1_leader` and `Group2_leader` pages and the leader assignment in `ShuffleWaitPage`. Team assignment puts the 3 participants with the strongest Kandinsky preference on Team Kandinsky (`if i < 3`). For a session of a different size, change that number to half the number of participants.

### 2. Joy of Destruction game only

- **App:** `six_JOD_MESSAGE`. It needs `participant.group_artist` and `participant.group_role`, so keep `six_survey_random` before it, or replace it with your own assignment that sets those two fields.
- **Pages to keep in `page_sequence`:**
  ```python
  page_sequence = [ShuffleWaitPage2, protocolo, ejemplo_grupos, descripcion_pago,
                   ejemplo_lider, ejemplo_miembrogrupo, espera, JOD_leader, espera,
                   endownment_final_lideres, leader_results, followers_JOD,
                   CalcularPromedios, endownment_final_seguidores, followers_JOD_results]
  ```
- **Pages to remove:** `instruccion_elicitation`, `sistema_pagos`, `comprension1`–`4` / `feedback1`–`4` (these questions describe the payment for both tasks, so adapt them if you keep them), `norms_elicitation1`–`3`, `calculo_moda` and every `beliefs_*` page.
- **Without leader messages:** in `JOD_leader`, remove `leader_message` from `form_fields` and from the `error_message` check.

```python
dict(
    name='jod_only',
    display_name='Joy of Destruction only',
    app_sequence=['six_survey_random', 'six_JOD_MESSAGE'],
    num_demo_participants=6,
),
```

### 3. Krupka & Weber norm elicitation only

- **Pages:** `instruccion_elicitation`, `norms_elicitation1`, `norms_elicitation2`, `norms_elicitation3` and `calculo_moda` (which computes the modal answer and each participant's matches).
- **Code to copy:** the `make_field()` function, the `norms_elicitation*` fields in `Player`, the `calculate_group_mode_and_accuracy_all()` function, and the `acierto_norma*` fields in `PARTICIPANT_FIELDS`.
- **Coordination with teams:** the modal answer is computed **within each team** (Klee / Kandinsky). Without teams, edit `calculate_group_mode_and_accuracy_all()` so it computes the mode over the whole session.
- **Payment:** the reward for matching the mode is computed in `CalcularPagos` (app `six_demograph_random`), which picks one norm question at random.

> **Payment and instructions:** `CalcularPagos` (in `six_demograph_random`) pays one JoD round and one norm question. When you use a single task, adapt that calculation, and update the instructions and payment description pages so they only mention the task that is actually played.

---

## Repository structure

```
.
├── JOD_game_messages/            # Standard version
│   ├── settings.py               # Session configs, rooms, language (es) and currency (CLP)
│   ├── requirements.txt
│   ├── Procfile                  # For Heroku or similar platforms
│   ├── _rooms/                   # Participant labels for the lab rooms
│   ├── _static/                  # Images (paintings, screen examples), CSS and JS
│   ├── _templates/               # Global templates
│   ├── six_survey_random/        # Consent, painting task and group/role assignment
│   ├── six_JOD_MESSAGE/          # Block 1: game, leader messages, norms and beliefs
│   ├── reshuffle_roles/          # Reassignment of leaders and followers
│   ├── six_JOD_MESSAGE_2/        # Block 2
│   ├── six_demograph_random/     # Final survey and payment calculation
│   └── payment_info/             # Payment screen
├── Inverted_JOD_game_messages/   # Version with the block order inverted
├── LICENSE
└── README.md
```

---

## Requirements

- Python 3.9 or later
- oTree 5.10.4 (installed from `requirements.txt`)
- For production: PostgreSQL and Redis (used by oTree's `prodserver`)

---

## Installation and local use

```bash
# 1. Clone the repository
git clone https://github.com/francisco-vr/Secuential_Repeated_Leader_JoD_Game.git
cd Secuential_Repeated_Leader_JoD_Game

# 2. Go into the version you want to run
cd JOD_game_messages          # or: cd Inverted_JOD_game_messages

# 3. Create a virtual environment and install dependencies
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# 4. Start the development server
otree devserver
```

Then open <http://localhost:8000> in your browser. Under **Demo** you can run through a full session with 6 simulated participants, each in its own browser tab.

> **Note:** team assignment assumes **exactly 6 participants** per session: 3 on Team Klee and 3 on Team Kandinsky.

---

## Running a lab session

1. Set the admin password as an environment variable:
   ```bash
   export OTREE_ADMIN_PASSWORD='your_password'
   export OTREE_AUTH_LEVEL=STUDY
   ```
2. Start the server (`otree prodserver` in production, or `otree devserver` for testing).
3. In the admin panel, go to **Rooms** and pick a room (`LEM_S1`, `LEM_S2` or `LEM_s3`). Participant labels are in `_rooms/demografico.txt`.
4. Create a session with the right config (`6_JOD_RANDOM_MESSAGE` or `INVERTED_JOD_RANDOM_MESSAGE`) and **6 participants**.
5. Each lab computer joins through the room link.
6. At the end, each participant's payoff appears in the **Payments** tab of the session's admin page.

---

## Deployment

The included `Procfile` lets you deploy to [Heroku](https://www.heroku.com/) or compatible platforms:

```
web: otree prodserver1of2
worker: otree prodserver2of2
```

You can also upload the project to [oTree Hub](https://www.otreehub.com/). To build the `.otreezip` package, run `otree zip` inside the version's folder.

---

## Data

Databases (`db.sqlite3`) are **not included in this repository** because they may contain participant information. To export a session's data, use the **Data** tab in the oTree admin panel.

---

## License

This project is licensed under the **GNU General Public License v3.0**. You may use, study, modify and redistribute the code, provided that derivative works are distributed under the same license. The full text is in [`LICENSE`](LICENSE).

---

## Suggested citation

If you use this code or build on it in your research, please cite it as follows:

**APA**

> Villarroel-Riquelme, F. (2025). *Sequential Repeated Leader Joy-of-Destruction Game* [Computer software]. GitHub. https://github.com/francisco-vr/Secuential_Repeated_Leader_JoD_Game

**BibTeX**

```bibtex
@software{sequential_repeated_leader_jod_game,
  author    = {Villarroel-Riquelme, Francisco},
  title     = {Sequential Repeated Leader Joy-of-Destruction Game},
  year      = {2025},
  publisher = {GitHub},
  url       = {https://github.com/francisco-vr/Secuential_Repeated_Leader_JoD_Game},
  license   = {GPL-3.0}
}
```

Please also cite oTree and the original Joy of Destruction paper (see [References](#references)).

---

## References

- Abbink, K., & Sadrieh, A. (2009). The pleasure of being nasty. *Economics Letters, 105*(3), 306–308. https://doi.org/10.1016/j.econlet.2009.08.024
- Chen, D. L., Schonger, M., & Wickens, C. (2016). oTree—An open-source platform for laboratory, online, and field experiments. *Journal of Behavioral and Experimental Finance, 9*, 88–97. https://doi.org/10.1016/j.jbef.2015.12.001
- Krupka, E. L., & Weber, R. A. (2013). Identifying social norms using coordination games: Why does dictator game sharing vary? *Journal of the European Economic Association, 11*(3), 495–524. https://doi.org/10.1111/jeea.12006

---

## Contact

For questions about the code or the experiment, please open an [issue](https://github.com/francisco-vr/Secuential_Repeated_Leader_JoD_Game/issues) in this repository.
