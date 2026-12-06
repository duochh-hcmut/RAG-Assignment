# RAG-Assignment

LLM (CO5317) (IMP_HK261) [IM01]

## Link

- [RAG Assignment](https://drive.google.com/drive/folders/1gSX8w91c6Fu5Gsj5TimXoR8njeF8XFZu?usp=drive_link).

## Upgrade

- Add checkpoint and resume over it.

## Note

### Each LLM model will have different prompt format

| LLL | Prompt | Jupyter notebook |
| --- | --- | --- |
| Qwen/Qwen1.5-1.8B | `prompt = f"""`<br>`Bạn là một trợ lý thông minh. Trả lời câu hỏi dựa trên ngữ cảnh sau.`<br>`Nếu không đủ thông tin, hãy nói rõ điều đó, không được tự bịa đặt.`<br><br>`Ngữ cảnh:`<br>`{context}`<br><br>`Câu hỏi: {question}`<br>`Trả lời ngắn gọn và chính xác nhất có thể:`<br>`"""` | Baseline.ipynb |
| Qwen/Qwen1.5-1.8B-Chat | `messages = [`<br>&nbsp;&nbsp;&nbsp;&nbsp;`{"role": "system",`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"content": "Bạn là một trợ lý thông minh. Trả lời câu hỏi dựa trên ngữ cảnh được cung cấp. "`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"Nếu không đủ thông tin, hãy nói rõ điều đó, không được tự bịa đặt."},`<br>&nbsp;&nbsp;&nbsp;&nbsp;`{"role": "user",`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"content": f"Ngữ cảnh:\n{context}\n\nCâu hỏi: {question}\n"`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"Trả lời ngắn gọn và chính xác nhất có thể:"},`<br>`]`<br>`prompt = tokenizer.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)` | Baseline-new-chat.ipynb |
