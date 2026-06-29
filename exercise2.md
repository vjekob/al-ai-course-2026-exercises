# Exercise 2: Setting up MCP servers

This exercise teaches you how to set up an MCP server for your agent.

This exercise has two stages:
a) Setting up an MCP server manually
b) Setting up an MCP server agentically

# Exercise 2a: Setting up Serena (manual)

Serena is a semantic code navigation tool that allows agents to understand code as a logical structure, rather than as a stream of tokens.

## Task 1: Setting up Serena

1. Install Python Package Manager (uv)
   ```powershell
   powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
   ```

2. Run Serena as a project server
   ```powershell
   uvx --from git+https://github.com/oraios/serena serena start-project-server
   ```

   > Note: `uvx` downloads and runs Serena in a throwaway environment every time.
   > It works, but you have to type the full `--from git+...` command each time and
   > there is no `serena` command on your PATH. The next step fixes that.

   Once you confirm this works correctly, stop 

3. Install Serena as a global tool (so you can just type `serena`)

   `uvx` only runs Serena temporarily. To get a permanent `serena` command on your
   PATH, install it with `uv tool install`:

   ```powershell
   uv tool install git+https://github.com/oraios/serena
   ```

   This installs Serena into its own isolated environment and creates a `serena`
   executable in uv's tools `bin` directory (you can see where with `uv tool dir --bin`).

4. Run Serena as a project server directly
   ```powershell
   serena start-project-server
   ```

   If this doesn't work, perform step 5.

5. Make sure uv's tools directory is on your PATH **(only if step 4 didn't work)**

   If you open a **new** terminal and `serena` is still not recognized, the tools
   `bin` directory is not yet on your PATH. Have uv add it for you:

   ```powershell
   uv tool update-shell
   ```

   Then **close and reopen** your terminal (PowerShell reads the updated PATH only in
   new sessions). Verify it works:

   ```powershell
   serena --help
   ```

   You can now start the project server with the short command:

   ```powershell
   serena start-project-server
   ```

   > Tip: to upgrade Serena later, run `uv tool upgrade serena`. To remove it, run
   > `uv tool uninstall serena`.

## Task 2: Setting up Base App and System App project querying

In this task you clone Microsoft's published Business Central source history, pick the
version (branch) you want, and copy the **Base Application** and **System Application**
folders into a single location that Serena will index **as one project**.

> All paths below assume a single source root of `C:\Source`.
> **If your source lives somewhere else, replace `C:\Source` with your actual root
> everywhere it appears.**

1. Clone the BC source history repository

   **IF YOU ALREADY CLONED BC SOURCE AT THE BEGINNING OF THE COURSE, THEN SKIP THIS STEP! CONTINUE WITH STEP 2!**

   If you don't already have cloned the BC source, then execute this (this may take a long time).

   ```powershell
   cd C:\Source
   git clone https://github.com/StefanMaron/MSDyn365BC.Code.History.git
   ```

   This creates `C:\Source\MSDyn365BC.Code.History`.

2. Check out the version (branch) you want

   Each version lives in its own branch. For this exercise we use **`w1-28`** (W1,
   Business Central v28). **You must switch to the branch before copying**, because the
   files on disk change with the checked-out branch.

   ```powershell
   cd C:\Source\MSDyn365BC.Code.History
   git checkout w1-28
   ```

   > To index a different version later, repeat from this step with another branch name
   > (for example `git checkout w1-27`) and use that branch name as the subfolder in
   > step 5.

3. Create the target folder for this version

   Serena indexes one folder per version. Name the folder after the branch / version so
   you can keep several versions side by side:

   ```text
   C:\Source\BC\w1-28
   ```

   ```powershell
   New-Item -ItemType Directory -Force -Path C:\Source\BC\w1-28 | Out-Null
   ```

4. Copy the Base App and System App into the version folder

   Copy the two source folders so they sit next to each other under the version folder.
   Afterwards you have one folder that contains **both** apps:

   ```powershell
   $Repo   = "C:\Source\MSDyn365BC.Code.History"
   $Target = "C:\Source\BC\w1-28"

   Copy-Item -Recurse -Force "$Repo\BaseApp\Source\Base Application"               "$Target\Base Application"
   Copy-Item -Recurse -Force "$Repo\System Application\Source\System Application"  "$Target\System Application"
   ```

   The result looks like this:

   ```text
   C:\Source\BC\w1-28\
   ├── Base Application\
   └── System Application\
   ```

   > Why copy instead of indexing in place? The cloned repo mixes many apps, build
   > artifacts, and the full git history. Copying just these two folders into a clean
   > `BC\<version>` folder gives Serena a single, focused project to index — and lets it
   > treat the Base App and the System App **as one thing**.

5. Create the Serena project, then index it

   `serena project index` does **not** create the project configuration on its own — you
   must create the project first. Creating it also lets you give it a friendly name. We
   name this project **`BC-w1-28`** (otherwise it would default to the folder name,
   `w1-28`):

   ```powershell
   cd C:\Source\BC\w1-28

   # Create the Serena project: writes .serena\project.yml with project_name = BC-w1-28
   serena project create "C:\Source\BC\w1-28" --name BC-w1-28

   # Build the symbol/text index for both apps (do this once up front so queries are fast)
   serena project index
   ```

   > If asked to enable additional languages, other than AL, say "No" to each one. Only AL
   > is relevant.

   This creates a `.serena` folder (containing `project.yml`, where the name is stored as
   `project_name: BC-w1-28`) inside `C:\Source\BC\w1-28` and indexes both apps together.

   > The folder `C:\Source\BC\w1-28` is now a single Serena project named **`BC-w1-28`**
   > that contains both the Base Application and the System Application. In the next
   > exercise you reference it by that name (or by its path).
   >
   > Tip: if your Serena version supports it, `serena project create … --name BC-w1-28 --index`
   > creates and indexes in one step, making the separate `serena project index` call
   > unnecessary.
   >
   > Tip: to add another version, repeat steps 3–6 with a different branch (e.g.
   > `w1-27`), a matching target folder (`C:\Source\BC\w1-27`), and a matching name
   > (`--name BC-w1-27`).

## Task 3: Setting up Serena MCP Server and trying reading BC project

In this task you create a fresh AL project in VS Code with **AL: Go!**, connect it to a
**Business Central Sandbox** and download symbols, then attach the **Serena MCP server**
to that workspace and have **GitHub Copilot** query the `BC-w1-28` project from Task 2
through it.

> Prerequisites:
> - Task 2 is complete: the Serena project **`BC-w1-28`** exists and is indexed.
> - VS Code with the **AL Language** extension (Microsoft) and **GitHub Copilot**
>   installed.
> - A Business Central account that can sign in to a **Sandbox** environment.

1. Create a new AL project with **AL: Go!**

   - Open VS Code.
   - Open the Command Palette (**Ctrl+Shift+P**) and run **`AL: Go!`**.
   - When prompted, pick the project folder, then select the target platform
     **Microsoft cloud (sandbox)** (the latest cloud target).
   - AL: Go! scaffolds the project: `app.json`, a `HelloWorld.al` object, and a
     `.vscode\launch.json` preconfigured for a cloud environment.

2. Connect the project to your Sandbox

   Open `.vscode\launch.json` and confirm the cloud configuration targets a sandbox.
   The relevant fields look like this:

   ```json
   {
     "name": "Microsoft cloud sandbox",
     "type": "al",
     "request": "launch",
     "environmentType": "Sandbox",
     "environmentName": "sandbox"
   }
   ```

   > If you have a specific sandbox, set `environmentName` to its name. `"sandbox"` is the
   > default sandbox created with most BC environments.

3. Download the symbols

   Symbols are the metadata for the platform, System Application and Base Application
   objects you'll reference (and that Copilot will reason about).

   - Open the Command Palette (**Ctrl+Shift+P**) and run **`AL: Download symbols`**.
   - Sign in with your BC account when prompted.
   - The `.app` symbol packages are downloaded into the `.alpackages` folder.

   > If sign-in or download fails, double-check `launch.json` (step 2) and that your
   > account has access to the sandbox.

4. Add the Serena MCP server to this workspace

   You are **working in** your new AL app and **querying** the `BC-w1-28` project, so
   bind Serena's active project to *this* workspace (not to `BC-w1-28`) and enable the
   **`query-projects`** mode to read the BC source on demand.

   Create `.vscode\mcp.json` in the new project:

   ```json
   {
     "servers": {
       "serena": {
         "type": "stdio",
         "command": "serena",
         "args": [
           "start-mcp-server",
           "--context", "vscode",
           "--project", "${workspaceFolder}",
           "--mode", "interactive",
           "--mode", "editing",
           "--mode", "query-projects"
         ]
       }
     }
   }
   ```

   > Notes:
   > - `--context vscode` is the dedicated VS Code context. (`ide` is a generic
   >   alternative; there is **no** `ide-assistant` context.)
   > - `--project ${workspaceFolder}` makes your **AL app** the active project — the one
   >   Serena reads and can edit. VS Code expands `${workspaceFolder}` to this folder.
   > - The three `--mode` values set Serena up exactly as we need:
   >   - `interactive` — conversational, back-and-forth use.
   >   - `editing` — lets Serena modify the active project (your AL app).
   >   - `query-projects` — adds the cross-project tools (`list_queryable_projects`,
   >     `query_project`) so the agent can read **`BC-w1-28`** (registered in Task 2 by
   >     `serena project create`) **read-only**, without leaving your app.
   > - If `serena` isn't on your PATH, use the uvx form:
   >   ```json
   >   "command": "uvx",
   >   "args": [
   >     "--from", "git+https://github.com/oraios/serena",
   >     "serena", "start-mcp-server",
   >     "--context", "vscode",
   >     "--project", "${workspaceFolder}",
   >     "--mode", "interactive",
   >     "--mode", "editing",
   >     "--mode", "query-projects"
   >   ]
   >   ```

   In `.vscode\mcp.json`, click the **Start** code-lens above the `"serena"` entry (or run
   **MCP: List Servers → serena → Start Server** from the Command Palette).

5. Verify Serena is available in Copilot's tools

   - Open **Copilot Chat** and switch to **Agent** mode.
   - Open the **Tools** picker (the tools/🛠 icon in the chat input).
   - Confirm a **serena** group is listed with tools such as `find_symbol`,
     `get_symbols_overview`, `search_for_pattern`, `read_file`, and `list_dir` — plus
     the cross-project tools `list_queryable_projects` and `query_project` (these come
     from the `query-projects` mode and are what you'll use to read `BC-w1-28`).

   > If Serena isn't listed: confirm the server shows as **Running** under
   > **MCP: List Servers**, then reopen the Tools picker. Serena also prints a local
   > dashboard URL in its log where you can watch tool calls.

6. Ask Copilot to use Serena to read from the BC source

   In **Copilot Chat (Agent mode)**, paste this prompt. It forces the agent to query the
   indexed `BC-w1-28` project through Serena's cross-project tools rather than guessing:

   > Using **Serena**, query the **`BC-w1-28`** project (call `list_queryable_projects`
   > first to confirm it's available, then use `query_project` targeting `BC-w1-28`) to
   > find event publishers defined on the **Customer** table (table 18) in the **Base
   > Application** — i.e. procedures marked with `[IntegrationEvent(...)]` or
   > `[BusinessEvent(...)]`. Inside that project use `search_for_pattern` (and
   > `find_symbol` if available). List each event's procedure name and full signature,
   > and the file path and line where it's declared. Do not rely on prior knowledge.

   ✅ Expected: Copilot calls `query_project` against `BC-w1-28` and returns events such
   as `OnBeforeInsert`, `OnAfterValidateEvent`, and other `OnBefore…/OnAfter…`
   publishers, each pointing to a file under `…\Base Application\…` with its signature.

# Exercise 2b: Setting up Microsoft Learn MCP Server

We don't normally do things like these manually, anymore. Those days are gone. Agents can automate every single step involved in managing your development environments, including setting up MCP servers.

Let's task the agent with setting up Microsoft Learn MCP Server.

1. Start a new chat session, then enter this prompt:

   ```
   Set up this MCP server for me: https://learn.microsoft.com/en-us/training/support/mcp
   ```

   Approve any steps when asked.

2. Restart VS Code. In chat box, click Tools icon, then *Configure Tools*, then click the checkbox next to the *Microsoft Learn MCP Server* to enable it.

   > If asked to trust this MCP server, click *Trust*.

3. Start a new chat session, then enter this prompt:

   ```
   Check official documentation about writing upgrade codeunits and then give me high-level steps.
   ```

   Observe what the agent does. It will automatically select correct tools from Microsoft Learn MCP Server to find the most accurate last stage of documentation, rather than depend on its built-in knowledge from training (which may be out-of-date already).