# LLM Learnings
Ad-hoc llm related topics

## [Manual_AutoRegressive_Loop](Manual_AutoRegressive_Loop.ipynb)

 LLM are autocomplete by profession, given a tokens will predict the logits of next token. 
 Every input needs to be tokenized i.e. conveted to a tokenIds that corresponds to a vector in LLM's vocab. 

 ### Loop is
 1. Feed current context to the model
 2. Model predicts next-token logits
 3. Convert to proabilty respecting tempurature
 4. Filter Logits via topK and topP
 5. Sample the enxt token 
 6. Append the next token to context
 7. Repeat step #1 till maz token limit is hit or EOS token.

