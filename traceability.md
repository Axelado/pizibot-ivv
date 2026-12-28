# Pizibot – Requirements traceability

Started in week 1 of the IVV study plan. It links each requirement to the tests
that verify it. The matrix fills up week after week until week 16, when every
requirement must have a test and a result.

## 1. Requirements

All eleven are system-level requirements (the robot seen from outside), so Parent is empty.

| Req ID | Parent | Requirement | Verification method |
|--------|--------|-------------|---------------------|
| REQ-001 |  | Si le robot ne reçoit aucune commande du joystick pendant 0,5 s, il doit s'arrêter (vitesse des roues nulle). | Test |
| REQ-002 |  | En téléopération au joystick, le robot doit produire une carte 2D d'un espace intérieur d'au moins 70 m², avec un écart maximal de 5 cm entre les murs sur la carte et les cotes réelles. | Test |
| REQ-003 |  | Avec la carte 2D de l'espace déjà chargée, et si un chemin d'au moins deux fois le diamètre du robot existe, le robot doit atteindre de façon autonome le point cible à 10 cm près. | Test |
| REQ-004 |  | Les roues doivent commencer à tourner au plus tard 0,5 s après l'actionnement d'une commande sur le joystick. | Test |
| REQ-005 |  | En navigation autonome, le robot doit rester à au moins 10 cm de tout obstacle d'au moins 25 cm de haut et 2 cm de large, immobile ou se déplaçant à moins de 0,1 m/s. | Test |
| REQ-006 |  | Partant batterie pleine, le robot doit naviguer au moins 25 min à 0,2 m/s. | Test |
| REQ-007 |  | En intérieur, jusqu'à 20 m du joystick et avec au plus un mur entre eux, le robot doit exécuter les commandes avec une latence maximale de 200 ms et moins de 1 % de commandes perdues. | Test |
| REQ-008 |  | Si le robot ne trouve pas de chemin vers le point cible après quatre tentatives de planification, il doit naviguer vers son point de départ. S'il échoue aussi après quatre tentatives, il doit s'arrêter et passer à l'état IDLE. | Test |
| REQ-009 |  | Au plus tard 0,5 s après l'appui sur l'arrêt d'urgence, le robot doit s'immobiliser et ignorer toute commande jusqu'au réarmement. | Test |
| REQ-010 |  | Dans chacun de ses modes, le robot doit pouvoir rouler à 0,35 m/s, et à vitesse réduite jusqu'à 0,08 m/s. | Demonstration |
| REQ-011 |  | Dans tous ses modes, la vitesse du robot ne doit jamais dépasser 0,4 m/s. | Test |

Thresholds still to confirm on the real robot: 5 cm (REQ-002), 200 ms and 1 % (REQ-007).

Parent: leave empty for a system-level requirement. For a derived requirement
(ESP32 firmware, a ROS 2 node), put the ID of the system requirement it comes from.

Verification method: `Test` (run something and measure), `Analysis` (calculation or
review of data), `Inspection` (look at the hardware, code or docs), `Demonstration`
(show it works, no measurement).

## 2. Traceability matrix

One row per (requirement, test) pair. Add a row for each extra test level.

| Req ID | Method | Test level | Test ID | Status |
|--------|------------|------------|---------|--------|
| REQ-001 | Test | System | TC-S-001-01 | Not implemented |
| REQ-001 | Test | Integration | TC-I-001-01 | Not implemented |
| REQ-001 | Test | Unit | TC-U-001-01 | Not implemented |
| REQ-002 | Test | System | TC-S-002-01 | Not implemented |
| REQ-003 | Test | System | TC-S-003-01 | Not implemented |
| REQ-004 | Test | System |  TC-S-004-01 | Not implemented |
| REQ-005 | Test | System |  TC-S-005-01 | Not implemented |
| REQ-006 | Test | System |  TC-S-006-01 | Not implemented |
| REQ-007 | Test | System |  TC-S-007-01 | Not implemented |
| REQ-008 | Test | System |  TC-S-008-01 | Not implemented |
| REQ-008 | Test | Integration |  TC-I-008-01 | Not implemented |
| REQ-009 | Test | System |  TC-S-009-01 | Not implemented |
| REQ-009 | Test | Integration|  TC-I-009-01 | Not implemented |
| REQ-009 | Test | Unit | TC-U-009-01 | Not implemented |
| REQ-010 | Demonstration | System |  TC-S-010-01 | Not implemented |
| REQ-011 | Test | System|  TC-S-011-01 | Not implemented |
| REQ-011 | Test | Integration |  TC-I-011-01 | Not implemented |
| REQ-011 | Test | Unit |  TC-U-011-01 | Not implemented |

### Conventions

- **Test level:** `Unit` (one function or class, no hardware), `Integration`
  (several components or ROS 2 nodes together, e.g. launch_testing),
  `System` (whole robot, in Gazebo or on the bench or floor), `Acceptance`
  (the user's point of view, end-to-end scenario).
- **Test ID:** `TC-<level letter>-<req number>-<nn>`, e.g. `TC-S-003-01` is the
  first system test for REQ-003. Use the same ID in the test function name or
  docstring so you can grep from the matrix to the code.
- **Status:** `Not implemented` → `Implemented` → `Pass` / `Fail` / `Blocked`.
  On `Fail`, add the issue number next to the status, e.g. `Fail (#4)`.

## 3. Coverage summary

| Week | Requirements with ≥ 1 test implemented | Requirements with all tests passing |
|------|----------------------------------------|-------------------------------------|
| 1    | 0 / 11                                 | 0 / 11                              |
