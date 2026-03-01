# Matlab Copilot

To use coursera, when login, select login with organization. Then enter mathworks.com. Then login as mathworks credential.

## Module 1: Talking to Matlab Copilot
Note, the answer from copilot is not deterministic. The extact same input might generate different output. 
Guidelines:
* ask follow-up questions
* always verify the output
* if it doesn't work, ask again with the same question or reword it in a different ways

## Module 2: Copilot features

### Reusing code

* Understand: Use copilot actions, highlight code from matlab editor and right click and select copilot -> explain code.
* Try out: The above result is outputed to copilot chat. This becomes the context of the next follow up question. Fronm Copilot chat ask copilot to call this function with sample data. 
* Adapt: select a section of code from matlab editor, then right click->copliot->copilot actions. Ask something like "make lines thicker".

### Generate code
Common pitfalls
* At least for matlab copilot, it is not a good idea to ask too much as once and a complex prompt. Not easy to generate complex code as a single task. So break down into simpler sub-tasks?
* Hallucinations: LLM model predicts next word based on probability. There might be user written function being picked up and called as builtin function in code generation. Also, for color definition, matlab has document showing the color effect of each color definition, but this is not easy for LLM to understand. So matlab doc is still valuable. Also use check error action from copilot to understand the error
* Get stuck in a conversation. LLM went into a wrong direction, and is stuck within the wron context. Need to clear chat history to unstuck it. 

## Module 3: Copilot in a workflow
Combine Copilot with other tools of matlab. 
1. Use explain error to debug potential bugs. If wrong data/type, go to workspace to check the data/type that caused error. Go to line of code that has error and high light. Then Ask Copilot that this line of code caused the specific error. Copilot will then recommend fix. Run the code even before accepting it to make sure.
2. Select code and right click and "Convert to function". Refactor doesn't need copilot. Refactoring is better using the tool because it is more precise in generating input/output for the new function. Copilot on the other hand due to its uncertainties in word generation, might miss inputs/outputs when handling a specific local code segment like this. 
3. Once a new function is generated, use copilot to generate doc. High light the generated comments, and Ask Copilot to generate a sample usage.
