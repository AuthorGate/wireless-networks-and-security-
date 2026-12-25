# Can Jev Stop in Time?

**Simulating Voice Interruptions and Network Delay in a Palestinian Arabic Assistant over Wi-Fi**

**Student:** Shahd Radwan  
**Instructor:** Dr. Jehad Hamamreh  
**Course:** Wireless Networks  
**Department:** Networks and Information Security  
**University:** An-Najah National University

## Project Files

- [Research paper (PDF)](./Shahd%20Radwan.pdf)
- [PowerPoint presentation](./Jev_Presentation.pptx)

## Research Question

When a caller pauses briefly during a correction, can Jev still deliver a stop command to the phone within one second of the start of the clip?

## Method and Findings

Two iPhone calls each logged 100 microphone frames in 20 seconds. A separate simulation compared two interruption rules across all 32 patterns of tone and silence in five 200 ms frames. Both rules required 600 ms of activity.

| Simulated one-way delay | Consecutive counter | Four-frame window |
| --- | ---: | ---: |
| 0 ms | 8 | 13 |
| 50 ms | 6 | 10 |
| 150 ms | 4 | 4 |

The table counts stop commands that arrived within one second, out of 32 patterns. The four-frame window preserved activity across a pause, but its timing advantage disappeared at 150 ms each way. The simulation measures command delivery. Testing with Palestinian Arabic speakers is still needed to measure audible stopping and recognition accuracy.

## Software Acknowledgment

The project builds on [Native Bond Lab’s Jev-Interaction](https://github.com/native-bond-lab/Jev-Interaction).
