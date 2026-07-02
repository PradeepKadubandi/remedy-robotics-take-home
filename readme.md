# Pizza Robot

You work for a company that creates robots to make pizza. The robot works by making the pizza, cutting the pizza into slices, and sending those slices along a conveyor belt to be packaged.

However, there’s a new problem with the robot. Sometimes, the slices of pizza are placed at an incorrect angle on the conveyor belt. This is a problem because the slice packaging can only work when the slices are straight.

Your task is to train a neural network that takes as input an image of a single pizza slice, and predicts the angle of the pizza slice.

We have provided you with a (very small) dataset. The dataset contains images of pizzas. Some of these images also have corresponding labels in a csv file containing the pizza tip and the behind-pizza tip; these two points define a vector that indicates the angle of the pizza. Below is an example image:

![Untitled](example.png)

Your goal is to successfully train this neural network. Below is a list of requirements regarding your implementation:

- Use Python and a neural network library such as PyTorch
- Use the unlabelled pizza images as an unsupervised pre-training step, and then fine-tune using the labelled pizza images
- Split the dataset into a training and validation set
- Your implementation should be general enough such that if more data was added, your code would still run
- In order to make this problem more tractable and not take up too much of your time, focus solely on performance on the training set. Your code should still include the validation set, but we will not judge your performance on the validation set.
- We are being intentionally vague about what “success” means -- it is your job to prove to us that your implementation is correct.
- Include comments in your code to explain relevant design decisions.
- Your code should be well designed, concise, and documented. Rephrased, imagine you were passing this code off to another engineer -- if you were in their shoes, what code would you want to receive?
- Use an AI coding assistant to help you. Use any assistant you like, such as Claude Code, OpenAI Codex, or Github Copilot. Include in your solution a file containing your conversation with the AI assistant.
- Include instructions for how to run your code
- Email your solution back in a single self-contained zip/tar file.
