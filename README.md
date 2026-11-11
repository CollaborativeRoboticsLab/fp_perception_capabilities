# fp_perception_capabilities

Provides runners for Perception stack and example plans shows how these can be used to interpret the surroundings of the robot and use that information for decision making. These runners are used by the LLM to gather information about the surroundings of the robot and to interpret that information. 

The devcontainer includes the necessary dependencies to run the perception stack and the runners. For vision capabilities, the devcontainer supports the RealSense D435 camera. If you want to use any other cameras, modify the devcontainer repectively.

## Supported runners

| Runner | Description  |
| ---    | ---          |
| Image Analysis runner | provides functionality to analyze images based on a prompt |
| Sentiment runner | Provides sentiment analysis functionality  |
| Speech runner | Provides text to speech functionality  |
| Transcribe runner | Provides speech to text functionality  |

For information about these runners' interfaces, please refer to [Interface Information](./docs/interface.md) section.


## Examples

Examples depend on [CollaborativeRoboticsLab/capabilities2](https://github.com/CollaborativeRoboticsLab/capabilities2), [CollaborativeRoboticsLab/fp_perception](https://github.com/CollaborativeRoboticsLab/fp_perception) and [CollaborativeRoboticsLab/prompt_tools](https://github.com/CollaborativeRoboticsLab/prompt_tools).

| Example | Description |
| ---     | ---         |
| [perception_1.xml](./plans/perception_1.xml) | In this example a photo is captured and analyzed using the LLM. |
| [perception_2.xml](./plans/perception_2.xml) | In this example, a text is played as speech using the Speech runner. |
| [perception_3.xml](./plans/perception_3.xml) | In this example, a text is played first and then a audio clip is captured and transcribed.|
| [perception_4.xml](./plans/perception_4.xml) | In this example, a text is played first and then a audio clip is captured and analyzed for the user's mood |
| [perception_5.xml](./plans/perception_5.xml) | In this example, a LLM is requested to capture an image and explain what it sees. |
| [perception_6.xml](./plans/perception_6.xml) | In this example, a LLM is requested to check how the day is for the user. |
| [perception_7.xml](./plans/perception_7.xml) | In this example, a LLM is requested to check how the day is for the user and provide a summary of their mood. |

For camera run,

```bash
ros2 launch realsense2_camera rs_launch.py
```

To run the examples, make sure the robot and any required camera or microphone drivers are running. The perception service is started on demand by `FpPerceptionLaunchRunner` when a perception capability needs it; do not launch a second perception server.

```bash
export OPENAI_API_KEY=
export HUGGINGFACE_API_KEY=
source install/setup.bash
ros2 launch fp_perception_capabilities system.launch.py filename:=perception_1.xml
```

The `system.launch.py` wrapper now starts Fabric, Capabilities2, and prompt tools automatically.

If the selected plan needs prompt-based generation or prompt-backed perception reasoning, the default launch already includes prompt tools:

```bash
export OPENAI_API_KEY=
source install/setup.bash
ros2 launch fp_perception_capabilities system.launch.py filename:=perception_1.xml
```

Add `start_prompt_tools:=false` when you want to exclude `prompt_bridge` from this launch.

Experience is integrated into Fabric. Supervisor functionality is provided by the relevant packages; there is no separate Experience/Supervisor launch flag.