Intellinode offers a unified layer for models fine-tuning. The current version supports OpenAI, with additional models to be included in future versions.

# Openai Tuning

1. Import the required modules:
```JS
const { RemoteFineTuneModel, SupportedFineTuneModels, FineTuneInput } = require('intellinode');
```
2. Create a FormData object with your training data and purpose:
```JS
const filePath = 'training_data.jsonl'
const filePayload = new FormData();
filePayload.append('file', createReadStream(filePath));
filePayload.append('purpose', 'fine-tune');
```
3. Create an instance of the RemoteFineTuneModel class:
```JS
const tuner = new RemoteFineTuneModel(openaiKey, SupportedFineTuneModels.OPENAI);
```
4. Fine-tune your model by uploading your training data, preparing the tuning input, and initiating the tuning process. 
```JS
// // Upload your training file
const file = await tuner.uploadFile(filePayload)
// Prepare the tuning input
const input = new FineTuneInput({
      model: 'gpt-3.5-turbo',
      training_file: file.id
})
// start the training activity
const result = await tuner.generateFineTune(input)
// list available fine-tunes
const list = await tuner.listFineTune()
```




