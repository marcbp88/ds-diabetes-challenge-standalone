# Diabetes Challenge

After we learned some interesting algorithms to solve classification problems, it's time to implement them on new data and to compare their performance. In the first notebook [Diabetes Challenge](Diabetes_Challenge.ipynb) you will find a task as well as some helpful links and a description of the data.

The second notebook "SOLUTION-Diabetes-Challenge.ipynb" contains the workflow for implementing KNN on the data set and tuning the hyperparameter as well as a discussion of the the results.

In the [Data Profiling](Data_Profiling.ipynb) you can find an example of a quick way to profile pandas and also how to use great expectations to check some expectations about the data. (Normally you would save these expectations to check later data and see if the expectations still hold true)

If you need more information about the data set, you can have a look at the [Paper](Paper_on_Diabetes_Mellitus_Data_Set.pdf) included in this repo.

## Environment

Use the requirements file in this repo to create a new virtual environment for this task.

We have also addeed a [Makefile](Makefile) which has the recipe called 'setup' which will run all the commands for setting up the environment. Feel free to check and use if you are tired of copy pasting so many commands.

```BASH
make setup
#or
pyenv local 3.8.5
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```
