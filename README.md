<img src="./aditya-header.svg" width="100%" alt="Aditya — Software engineer working on applied AI, computer vision and backend systems">

<p align="center">
  <a href="https://github.com/microsoft/apm/pulls?q=is%3Apr+is%3Amerged+author%3AAdityaada0"><img src="https://img.shields.io/badge/Microsoft_APM-Contributor-0067B8?style=flat&amp;labelColor=182C46" alt="Microsoft APM contributor — view merged pull requests"></a>
  &nbsp;
  <a href="https://github.com/GoogleCloudPlatform/gce-rescue/pull/339"><img src="https://img.shields.io/badge/Google_Cloud_GCE_Rescue-Contributor-1769C2?style=flat&amp;labelColor=182C46" alt="Google Cloud GCE Rescue contributor — view merged pull request"></a>
  &nbsp;
  <a href="https://github.com/ultralytics/ultralytics/pull/27936"><img src="https://img.shields.io/badge/Ultralytics_YOLO-Contributor-5B46BA?style=flat&amp;labelColor=182C46" alt="Ultralytics YOLO contributor — view merged pull request"></a>
  &nbsp;
  <a href="https://github.com/mertkayacs/xdfdet/pull/72"><img src="https://img.shields.io/badge/xdfdet-Contributor-087F73?style=flat&amp;labelColor=182C46" alt="xdfdet contributor — view merged pull request"></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/connect-with-aditya/"><strong>LinkedIn</strong></a> &nbsp; · &nbsp;
  <a href="mailto:adityaawathare29@gmail.com"><strong>Email</strong></a> &nbsp; · &nbsp;
  <a href="#selected-projects">Projects</a> &nbsp; · &nbsp;
  <a href="#open-source">Open source</a>
</p>

I build Python and TypeScript applications that connect AI models to everyday tasks, from booking an appointment to publishing a video. I’m an open source contributor to **Microsoft APM**, **Google Cloud GCE Rescue**, **Ultralytics YOLO** and **xdfdet**.

I like finding the input that breaks an assumption. In YOLO, that meant asking what happens when [a grayscale conversion gets more than four channels](https://github.com/ultralytics/ultralytics/pull/27936).

## Selected projects

### [VoiceOps · AI receptionist](https://github.com/Adityaada0/voiceops-ai-receptionist)

A caller asks for a haircut tomorrow afternoon. VoiceOps can check a sample calendar, record a booking and read the confirmation aloud. It can also look up answers in a business FAQ and log leads for follow-up.

`Python` `FastAPI` `Groq` `Web Speech API` &nbsp; [Architecture](https://github.com/Adityaada0/voiceops-ai-receptionist#architecture) · [Evaluation code](https://github.com/Adityaada0/voiceops-ai-receptionist/blob/main/eval/test_calls.py)

### [Deployment service · GitHub to S3](https://github.com/Adityaada0/Deployment-Service-using-S3)

Submit a repository URL and follow the build over WebSockets. An API queues the job in Redis, a worker uploads the build output to S3, and a separate service routes requests by hostname.

`AWS S3` `Redis` `WebSockets` `React` &nbsp; [Deployment flow](https://github.com/Adityaada0/Deployment-Service-using-S3#how-it-works)

| More projects | What I built |
| --- | --- |
| [YouTube Editor–Creator Bridge](https://github.com/Adityaada0/Youtube-editor-creator-bridge) | Editors upload to S3. Creators approve the video before a BullMQ worker publishes it to YouTube. |
| [Text-to-Image Generator](https://github.com/Adityaada0/Text-to-Image-generator) | A Django and React app for experimenting with Stable Diffusion prompts, guidance and image resolution. |

## Open source

| Project | Contribution | Status |
| --- | --- | --- |
| [Google Cloud GCE Rescue #339](https://github.com/GoogleCloudPlatform/gce-rescue/pull/339) | Fixed a bug that made healthy Windows VMs appear broken when an old boot error remained on serial port 2. Added regression tests for diagnosis and post-repair checks. | Merged |
| [Microsoft APM #7947](https://github.com/microsoft/apm/pull/7947) | Fixed a bug that duplicated packages when a wildcard skill reset used different capitalization. Added regression tests for both dependency sections. | Merged |
| [Ultralytics YOLO #27936](https://github.com/ultralytics/ultralytics/pull/27936) | Fixed grayscale conversion for multispectral NumPy images with more than four channels. | Merged |
| [xdfdet #72](https://github.com/mertkayacs/xdfdet/pull/72) | Fixed video pairing so training and evaluation include cropped MOV, AVI and MKV clips alongside MP4. Added a regression test for all four formats. | Merged |
| [Microsoft APM #7895](https://github.com/microsoft/apm/pull/7895) | Made the OpenCode installation test catch both missing and duplicate targets. | Merged |
| [Microsoft APM #7841](https://github.com/microsoft/apm/pull/7841) | Fixed a test that could pass even when the declared MCP server was missing. | Merged |

---

B.Tech in Computer Engineering, 2025. Open to collaborating on **computer vision**, **ML tooling** and **backend systems**. [Get in touch →](mailto:adityaawathare29@gmail.com)
