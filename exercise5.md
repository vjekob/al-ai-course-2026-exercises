# Exercise 5: Creating a command

Commands (or *prompts* in GitHub Copilot) automate repetitive tasks.

## Task 1: Create a command that adds system factboxes to a page

1. In a new chat window, enter the following prompt:

   ```
   /create-prompt The task should add default system factboxes that every Business Central page should have (Links and Notes). The prompt must include full snippet for both system parts, and must make sure they are added to FactBoxes area (which must be added if it doesn't exist). Name the prompt "add-system-factboxes".
   ```

## Task 2: Run the command

1. Restart VS Code.

2. Open the *Library Card* page created in exercise 3.

3. In a new chat session, enter the following prompt:

   ```
   /add-system-factboxes Library Card
   ```

