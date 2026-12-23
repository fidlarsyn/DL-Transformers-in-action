# DL-Transformers-in-Action

### Bab 1: The Need for Transformers
Bab ini membahas mengapa arsitektur Transformer merevolusi *Natural Language Processing* (NLP) dibandingkan model sekuensial terdahulu seperti RNN dan LSTM. Fokus utamanya meliputi keunggulan mekanisme *attention* dan *multihead attention*, pemanfaatan model *pretrained* melalui Hugging Face, penerapan *zero-shot* dan *few-shot learning*, serta bagaimana Transformer menjadi *blueprint* LLM modern.

### Bab 2: A Deeper Look into Transformers
Bab ini membedah komponen internal Transformer secara mendalam, mulai dari solusi terhadap *vanishing* dan *exploding gradients*, tumpukan *encoder* dan *decoder* lengkap dengan *residual connections* dan *layer normalization*, *sinusoidal positional encoding*, *scaled dot-product attention*, *self-attention*, *multihead attention*, hingga *position-wise feed-forward networks* (FFN).

### Bab 3: Model Families and Architecture Variants
Bab ini mengulas berbagai varian arsitektur yang berevolusi dari Transformer asli: model *decoder-only* (autoregresif, *causal masking*, BPE, KV *caching*), model *encoder-only* (BERT/RoBERTa/ModernBERT dengan *Masked Language Modeling*), *embedding models* untuk pencarian semantik dan RAG, serta *Mixture of Experts* (MoE) untuk penskalaan hemat komputasi melalui *sparse gating* dan *GShard*.

### Bab 4: Text Generation Strategies and Prompting Techniques
Bab ini membahas cara mengontrol kualitas dan kreativitas keluaran LLM melalui strategi *decoding* (*greedy search*, *beam search*) dan *sampling* (*top-k*, *nucleus/top-p*, *temperature*), serta teknik *prompt engineering* mulai dari *zero-shot*, *few-shot*, *Chain-of-Thought* (CoT), *Structured CoT* dengan Instructor, *Contrastive CoT*, *Chain of Verification* (CoVe), *Tree-of-Thought* (ToT), hingga *Thread-of-Thought* (ThoT).

### Bab 5: Preference Alignment and Retrieval-Augmented Generation
Bab ini membahas penyelarasan LLM dengan preferensi manusia menggunakan RLHF (MDP & PPO dengan `trlX`), *Supervised Fine-Tuning* (SFT) dan *Direct Preference Optimization* (DPO, IPO, KTO), serta *Group Relative Policy Optimization* (GRPO). Bab ini juga memperkenalkan benchmark evaluasi *MixEval* serta pembangunan sistem RAG dengan *context engineering* dan *reranking* (*Flashrank*, *JinaRerank*).

### Bab 6: Multimodal Models
Bab ini memperluas arsitektur Transformer ke data multimodal (teks, gambar, video, dan audio). Fokus utamanya meliputi penyelarasan lintas modalitas (*converter-based* dan *perceiver-based*), tokenisasi gambar (*Vision Transformer*), video (*frame-first*), dan audio (*Mel Spectrogram* & *TMRoPE*), inferensi dengan Llama 4 Scout dan Qwen2.5-Omni, serta pembangunan *pipeline Multimodal RAG* dengan PyMuPDF, LlamaIndex, Qdrant, GPT-4o, dan Microsoft Table Transformer.

### Bab 7: Efficient and Specialized Small Language Models
Bab ini menjelaskan peran strategis *Small Language Models* (SLM) dalam sistem modular, *agentic workflows*, dan *edge deployment*. Dilengkapi studi kasus *fine-tuning* ujung-ke-ujung: klasifikasi sentimen finansial dengan ModernBERT pada *Financial PhraseBank*, adaptasi empati/nada prososial dengan Gemma 3 270M pada *ProsocialDialog* (beserta evaluasi *perplexity*), penerjemahan Inggris–Spanyol pada *OPUS-100*, dan peran SLM sebagai *guard models*.

### Bab 8: Training and Evaluating Large Language Models
Bab ini membahas peran *hyperparameters* dalam *gradient descent*, optimasi *hyperparameter* terdistribusi menggunakan Ray (*Ray Data*, *TorchTrainer*, *Ray Tune* + ASHA) pada SuperGLUE CommitmentBank, pelacakan eksperimen & *sweeps* dengan Weights & Biases (W&B), serta teknik *Parameter-Efficient Fine-Tuning* (PEFT) dan *Quantization* meliputi LoRA, DoRA, FP4/INT4, QLoRA (NF4 + *double quantization*), QA-LoRA, dan LQ-LoRA.

### Bab 9: Optimizing and Scaling Large Language Models
Bab ini mengulas teknik mengubah LLM menjadi sistem produksi yang cepat dan skalabel: *structured/unstructured pruning*, *knowledge distillation*, *sharding* lintas GPU (*tensor*, *pipeline*, *ZeRO/FSDP*), optimasi inferensi (*KV caching*, *PagedAttention*, *vLLM*), optimasi GPU (*coalesced access*, *tiling*, *FlashAttention-3*), serta ekstensi *context window* hingga jutaan token melalui RoPE, *Positional Interpolation*, YaRN, dan iRoPE.

### Bab 10: Ethical and Responsible Large Language Models
Bab ini membahas mitigasi bias dan toksisitas (*RoBERTa-Toxicity*, *W&B Tables*), transparansi dan *explainability* model dengan Captum (*FeatureAblation*, *LLMAttribution*) dan LIME, praktik penggunaan bertanggung jawab (*automated disclaimers*, *token penalization*, *Foundation Model Transparency Index*), serta pengamanan LLM produksi terhadap *prompt injection*, kebocoran PII, dan *jailbreak* menggunakan *LLM Guard*, *Llama Prompt Guard 2*, dan *Llama Guard 4*.


**Nama: Fidela Risyunira
| NIM: 101032300001
| Class: TK-46-GAB**
