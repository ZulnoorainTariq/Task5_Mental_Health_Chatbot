# Task 5: Mental Health Support Chatbot

## Objective
Build an empathetic chatbot that provides supportive responses for stress, anxiety, and emotional wellness using a fine-tuned language model.

## Dataset
- **EmpatheticDialogues** (Facebook AI) via Hugging Face
- 19,533 training examples (used 500 subset for CPU training)
- Features: emotion, situation, conversations

## Model
- **Base Model**: DistilGPT2 (81.9M parameters)
- **Fine-tuning**: Hugging Face Trainer API
- **Epochs**: 3
- **Environment**: Local Jupyter Notebook (CPU)

## Results
| Epoch | Training Loss | Validation Loss |
|-------|--------------|-----------------|
| 1     | 3.104        | 3.027           |
| 2     | 2.810        | 3.022           |
| 3     | 2.714        | 3.025           |

## Interface
- Streamlit web app for real-time empathetic responses
- Run with: `streamlit run app.py`

## Key Findings
- Model successfully fine-tuned on emotional dialogues
- Training loss decreased from 3.10 to 2.71
- Responds in empathetic and supportive tone
- CPU training feasible with small dataset subset
