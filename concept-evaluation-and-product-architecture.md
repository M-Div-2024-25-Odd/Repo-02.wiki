Concept Evaluation and Product Architecture
PUGH CHART


| Design Objectives       | Weights | Design 1 (971) | Design 2 (943) | Design 3 (908) | Design 4 (934) | Design 5 (959) |
|--------------------------|---------|----------------|----------------|----------------|----------------|----------------|
| Safety                  | 9       | ++             | +              | +              | ++             | DATUM          |
| Ease of use             | 9       | +              | +              | -              | -              | DATUM          |
| Portability             | 7       | -              | +              | +              | -              | DATUM          |
| Use of standard parts   | 8       | ++             | -              | +              | +              | DATUM          |
| Cost                    | 5       | -              | -              | +              | +              | DATUM          |
| **Score (+)**           |         | **43**         | **25**         | **29**         | **31**         | **0**          |
| **Score (-)**           |         | **-12**        | **-13**        | **-9**         | **-16**        | **0**          |
| **Total**               |         | **31**         | **12**         | **20**         | **15**         | **0**          |



JUSTIFICATIONS FOR SCORE GIVEN

| Design No. | Objective           | Score Allocated | Justification for the Score                                       |
|------------|---------------------|-----------------|--------------------------------------------------------------------|
| 1          | Safety              | ++              | As the cutting apparatus is controlled at a specific distance, it prevents direct contact |
|            | Ease of Use         | +               | Easiest to use as it contains automatic wire feeder and collector |
|            | Portability         | -               | Can be portable but not easily                                    |
|            | Use of Standard Parts | ++             | Parts are easily available                                        |
|            | Cost                | -               | It is not cost-effective                                          |
| 2          | Safety              | +               | The stripper is placed in the corner or at the side              |
|            | Ease of Use         | +               | It is easy to use, as it only needs input which should be done manually |
|            | Portability         | +               | It is portable, as it has weight that can be manually handled     |
|            | Use of Standard Parts | -             | It consists of fewer standard parts compared to all other designs |
|            | Cost                | -               | It is cost-excessive                                              |
| 3          | Safety              | +               | It is safer to handle the parts                                   |
|            | Ease of Use         | -               | Easy handling of parts                                            |
|            | Portability         | +               | Less weight and occupies less space                               |
|            | Use of Standard Parts | +             | DC motor costs more                                               |
|            | Cost                | +               | DC motor costs less                                               |
| 4          | Safety              | ++              | It is user-friendly                                               |
|            | Ease of Use         | -               | It is not easy to use                                             |
|            | Portability         | -               | It is heavier and occupies more space                             |
|            | Use of Standard Parts | +             | Using servo and stepper motors                                    |
|            | Cost                | +               | Less cost-effective for servo motor                               |
| 5          | Safety              | DATUM           |                                                                  |
|            | Ease of Use         | DATUM           |                                                                  |
|            | Portability         | DATUM           |                                                                  |
|            | Use of Standard Parts | DATUM         |                                                                  |
|            | Cost                | DATUM           |                                                                  |


selected design:


![image](https://github.com/user-attachments/assets/686469ca-56c6-402d-a43b-d516641b03e3)



SUBSYSTEM LIST
| SL. No. | Subsystem        |
|---------|------------------|
| 1       | Positioning unit |
| 2       | Interface unit   |
| 3       | Rotating unit    |

INTERACTION BETWEEN SUBSYSTEMMS

| Subsystem 1 | Subsystem 2 | Subsystem 3 |
|-------------|-------------|-------------|
| Spatial     |             |             |
| Data        | TRUE        |             |
| Material    |             | TRUE        |

| Subsystem 2 | Subsystem 1 | Subsystem 3 |
|-------------|-------------|-------------|
| Spatial     | TRUE        | TRUE        |
| Data        |             |             |
| Material    |             |             |


| Subsystem 3 | Subsystem 1 | Subsystem 2 |
|-------------|-------------|-------------|
| Spatial     |             |             |
| Data        |             | TRUE        |
| Material    | TRUE        |             |
