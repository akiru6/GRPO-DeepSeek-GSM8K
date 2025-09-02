# GRPO-DeepSeek-GSM8K

## ✨ Key Features / 核心特性

*   **Reinforcement Learning**: Utilizes `dr_grpo` loss from the TRL library for advanced policy optimization.
    > **强化学习**: 使用 TRL 库中的 `dr_grpo` 损失函数进行先进的策略优化。
*   **Parameter-Efficient Fine-Tuning (PEFT)**: Implements QLoRA for efficient training on a single T4 GPU.
    > **参数高效微调 (PEFT)**: 采用 QLoRA 技术，实现在单张 T4 GPU 上的高效训练。
*   **End-to-End Workflow**: Covers data prep, baseline evaluation, training, final evaluation, and pushing the adapter to the Hub.
    > **端到端流程**: 包含了数据准备、基线评估、模型训练、最终评估以及将LoRA适配器推送到Hugging Face Hub的完整步骤。
*   **Incremental Training**: Supports batched training runs using a `DATA_OFFSET` to process large datasets over multiple sessions.
    > **增量式训练**: 通过 `DATA_OFFSET` 参数支持分批次训练，可用于在多次会话中处理大型数据集。

---

## 🚀 How to Use / 如何使用

1.  **Setup / 环境设置**
    *   In the first code cell, add your `HF_TOKEN` and `WANDB_API_KEY` to Colab Secrets.
    *   > 在第一个代码块中，将你的 `HF_TOKEN` 和 `WANDB_API_KEY` 添加到 Colab Secrets 中。

2.  **Configuration / 参数配置**
    *   In the second code cell, update `HF_HUB_REPO_ID` to your own Hugging Face Hub repository.
    *   > 在第二个代码块中，将 `HF_HUB_REPO_ID` 修改为你自己的 Hugging Face Hub 仓库地址。

3.  **Run All / 运行代码**
    *   Execute all cells to run the complete workflow.
    *   > 按顺序执行所有代码单元，跑通完整流程。

4.  **For Continued Training / 继续训练**
    *   Adjust `NUM_GRPO_TRAIN_SAMPLES` and `DATA_OFFSET` to train on new batches of data. `DATA_OFFSET` should be the starting index for the new batch.
    *   > 调整 `NUM_GRPO_TRAIN_SAMPLES` 和 `DATA_OFFSET` 参数来训练新的数据批次。`DATA_OFFSET` 应设为新数据批次的起始索引。
