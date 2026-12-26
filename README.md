# survepy

survepy automatically processes responses to paper surveys and questionnaires using color recognition.

The idea arose when I had to manually enter over 20,000 questionnaire responses into an Excel spreadsheet.

### How it works

1. The program identifies the response area for each item using the red dots that delimit its response options.
2. Within each item's response area, the program identifies the area corresponding to each response option.
3. The participant's answer is determined by identifying the response option containing the fewest white pixels (i.e., the most filled-in option).

**Concrete example:** https://i.imgur.com/5ZBaQAa.jpeg

### Settings

The `settings.xlsx` file allows users to specify how each item should be processed, including the number of response options and whether reverse-scoring should be applied.
