# Exercise 3: Create an agent

In this exercise you create a new custom agent prompt that specializes in a specific task: building tables and pages.

## Task 1: Scaffolding the agent

You start by tasking the agent to scaffold a new custom agent for you.

1. Press F1 to open the command palette, then start this command: `Chat: Configure Custom Agents...`

2. Select `+ Create new custom agent...`

3. When prompted to select a location, choose local (.github), but the global location will work as well.

4. When prompted to enter the name, enter `Table Builder`

   > This creates a new file named `Table Builder.agent.md` in your `.github` folder, and then opens it.

5. With this file opened, start a new chat session, and enter the following prompt:

   ```
   Complete this agent. The agent is tasked with building a Business Central table with matching list and card pages, in AL language.

   The agent must do the following:
   - Understand the table that will be created - if this understanding is missing, the agent must ask for clarification
   - Create the table object
   - Create the list page for that table
   - Create the card page for that table
   - Make sure tooltips are added in table fields, and not in page fields
   - Add the table to the permission set the user specifies. If the user didn't specify the permission set, add the table to all permission sets. If no permission set exists, create one that allows all operations for this table.
   ```

6. Keep all the changes to the agent file.

## Task 2: Testing the agent

Once your agent is scaffolded, you can use it immediately.

1. Start a new chat session.

2. Click the Agents icon, then choose the *Table Builder* agent.

3. Enter the following prompt:

   ```
   Create the "Demo" table with these fields: Code, Description
   ```

## Task 3: Testing the agent in parallel mode

True power of agents is in parallel execution. Try this.

1. Start a new chat session.

2. Click the Agents icon, then choose the *Agent* agent. You must make sure you are not using the *Table Builder* agent directly. If switching to plain *Agent* does not work, then switch to *Plan* first, then to *Agent*.

3. Enter the following prompt:

   ```
   Run the "Task Builder" agent in parallel to create these tables:
   - Edition table (Book No., Code, ISBN, Year)
   - Library table (No., Name, Address, Post Code, City, Country/Region Code)
   ```

