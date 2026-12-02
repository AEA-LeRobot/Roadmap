## Roadmap

### Task 0 - Install Lerobot
- *Due date*: 09/11/2026-13/11/2026
- Resources: [Lerobot installation tutorial](https://huggingface.co/docs/lerobot/main/en/installation)

Install Lerobot by following the tutorial above.
*Notes:* at [Step 3](https://huggingface.co/docs/lerobot/main/en/installation#step-3-install-lerobot-) choose [Installation from PyPi](https://huggingface.co/docs/lerobot/main/en/installation#installation-from-pypi).

Of all the listed optional commands just run `pip install 'lerobot[all]'`.

### Task 1 - Run teleop
- *Due date*: 11/11/2026
- Resources: [Lerobot teleop tutorial](https://huggingface.co/docs/lerobot/main/en/il_robots)
- Goal: run the following chapters [Set up and Calibrate](https://huggingface.co/docs/lerobot/main/en/il_robots), [Teleoperate](https://huggingface.co/docs/lerobot/main/en/il_robots), [Cameras](https://huggingface.co/docs/lerobot/main/en/il_robots), [Teleoperate with cameras](https://huggingface.co/docs/lerobot/main/en/il_robots)

### Task 2 - LeLab, cameras and first policy on the real robot
- *Due date*: 18/11/2026
- Resources: [LeLab docs](https://huggingface.co/docs/lerobot/main/en/lelab#features), [Lerobot teleop tutorial](https://huggingface.co/docs/lerobot/il_robots), [Cameras tutorial](https://huggingface.co/docs/lerobot/cameras), [cubo_arancione_100 policy](https://huggingface.co/AEA-HF/cubo_arancione_100)
- Goal:
  1. **Install LeLab** by following the [LeLab docs](https://huggingface.co/docs/lerobot/main/en/lelab#features), then run teleoperation from it.
  2. **Set up the cameras** by following the camera sections of last week's [teleop tutorial](https://huggingface.co/docs/lerobot/il_robots) (more detail in the [Cameras tutorial](https://huggingface.co/docs/lerobot/cameras)). Then run teleop with cameras, either from the CLI or from LeLab, to check that they work.
  3. **Run a policy on the real robot**: use LeLab to deploy [AEA-HF/cubo_arancione_100](https://huggingface.co/AEA-HF/cubo_arancione_100).

### Task 3 - Policy inference and how to collect a good dataset
- *Due date*: 25/11/2026
- Resources: [cubo_arancione_100 policy](https://huggingface.co/AEA-HF/cubo_arancione_100), [Tips for gathering data](https://huggingface.co/docs/lerobot/main/en/il_robots#tips-for-gathering-data), [What makes a good dataset?](https://huggingface.co/blog/lerobot-datasets#what-makes-a-good-dataset), [Seeed Studio SO-ARM course - Ch. 11](https://wiki.seeedstudio.com/robotics/soarm_physical_ai_course_chapter_11/), [Seeed Studio SO-ARM course - Ch. 12](https://wiki.seeedstudio.com/robotics/soarm_physical_ai_course_chapter_12/)
- Goal:
  1. **Run the policy on the real robot**: if you didn't manage it last week, deploy [AEA-HF/cubo_arancione_100](https://huggingface.co/AEA-HF/cubo_arancione_100) with LeLab as described in Task 2, step 3.
     - In LeLab, click **Import model**, enter `AEA-HF/cubo_arancione_100` and press **Import**. Then press the play button on the model's card.
     - In **Configure Inference**, bind a camera to each of the two names the policy was trained with, `front` and `front1`, then press **Start Inference**. Be ready to press **Stop**.
     - The policy only works if your scene looks like its training data. Before starting, open [the training dataset](https://huggingface.co/spaces/lerobot/visualize_dataset?path=/AEA-HF/SOARM101_merged/episode_0), check what the `front` and `front1` views look like, and place your cameras and the orange cube to match them as closely as you can.
  2. **Study how to collect a good dataset**. Read, in this order:
     1. [Tips for gathering data](https://huggingface.co/docs/lerobot/main/en/il_robots#tips-for-gathering-data): the short official tips.
     2. [What makes a good dataset?](https://huggingface.co/blog/lerobot-datasets#what-makes-a-good-dataset): a checklist for cameras, lighting, naming and task descriptions.
     3. [Ch. 11 - Robot Datasets and Task Design](https://wiki.seeedstudio.com/robotics/soarm_physical_ai_course_chapter_11/) of Seeed Studio's SO-ARM beginner course: the detailed guide. It explains what an episode is, how to define where it starts and ends, consistency vs. variety and how many episodes to record, and walks through a pick-and-place example.
     4. [Ch. 12, sections 12.5-12.7](https://wiki.seeedstudio.com/robotics/soarm_physical_ai_course_chapter_12/): recording a dataset in practice with `lerobot-record`. Sections 12.1-12.4 cover the camera setup you already did in Task 2.

*Notes:*
- Two things in Ch. 12 don't match the LeRobot version you installed in Task 0. Log in and set `HF_USER` with the `hf auth` commands from the [LeRobot tutorial](https://huggingface.co/docs/lerobot/main/en/il_robots), because the `huggingface-cli` commands no longer work. Also, `lerobot-record` now adds the date and time to every new dataset name (`record-test` becomes `record-test_YYYYMMDD_HHMMSS`), so to resume a recording you have to pass that full name (details in the tutorial).

### Task 4 - Record the dataset and test training
- *Due date*: 02/12/2026
- Resources: [LeLab docs](https://huggingface.co/docs/lerobot/main/en/lelab#features), [Lerobot tutorial - Record a dataset](https://huggingface.co/docs/lerobot/il_robots#record-a-dataset), [Lerobot tutorial - Train a policy](https://huggingface.co/docs/lerobot/il_robots#train-a-policy), [fiera_merged_no_front dataset](https://huggingface.co/datasets/AEA-HF/fiera_merged_no_front)
- Goal: split into two groups and use LeLab wherever you can.
  1. **Group 1 - Record the dataset**: first a smoke test with 5 episodes, then the full dataset with 50.
     - **Smoke test**: on LeLab's home page, open **Select or create a dataset…**, type a name for the new dataset and click **Create**. In **Configure Recording**, write the **Task Description**, set **Number of Episodes** to 5 and press **Start Recording**. Press **Space** to end an episode early and **Del** to re-record it. When it's done, press **Upload to HuggingFace Hub**.
     - **Check it**: open the dataset from the same menu and watch the episodes. Both cameras must be recorded and the task must be clearly visible. Fix any problem before going on.
     - **Full dataset**: create a new dataset with the same settings and **Number of Episodes** set to 50, then upload it. If the recording stops halfway, don't start over: open the dataset and press **Record more** to add the missing episodes.
     - Send the full dataset name to Group 2. LeLab adds the date and time to it (`my_dataset` becomes `my_dataset_YYYYMMDD_HHMMSS`), like `lerobot-record` does.
  2. **Group 2 - Test training** on [AEA-HF/fiera_merged_no_front](https://huggingface.co/datasets/AEA-HF/fiera_merged_no_front). Training doesn't need to finish. This is only a test, so that we're ready to train on our own dataset as soon as Group 1 has it.
     - In LeLab, click **Training**. In **Dataset Repository ID** choose **Use custom repo ID…**, enter `AEA-HF/fiera_merged_no_front` and press **Use**.
     - Keep the default settings (ACT policy, training on your machine) and press **Start Training**.
     - Check that the loss goes down and wait for the first checkpoint (LeLab saves one every 1000 steps). Write down how long it took, then press **Stop**.

*Notes:*
- **Important: dataset collection needs 2 cameras.** The group connecting Claude to the arm can use 1 wrist camera and the laptop camera as side camera. The laptop camera connects in the same way as the USB cameras, so add it in LeLab like the others.
- Keep the cameras (and the laptop) in the same place and with the same names for the whole dataset, because the policy will expect the same views and names at inference. In **Configure Recording**, **Set reference** saves each camera's view so you can line it up again later.
- If LeLab gives you trouble, use the CLI commands from the tutorial: `lerobot-record` to record, and `lerobot-train` with `--dataset.repo_id=AEA-HF/fiera_merged_no_front` to train.
