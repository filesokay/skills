---
name: filesokay
description: >-
  Processes files, such as compressing videos, with FilesOkay through its MCP
  server. It finds the operation, sends the files from the user's computer,
  runs the job on the Workspace's credits and saves the results. Use when the
  user asks to compress, convert or otherwise process files with FilesOkay,
  mentions FilesOkay or its credits, jobs or Workspaces, or asks for file
  processing that the FilesOkay MCP tools cover.
license: MIT
compatibility: >-
  Needs the FilesOkay MCP server (https://mcp.filesokay.com) and a FilesOkay
  Workspace with an active subscription. Sending files needs an agent that can
  run commands where the files are.
metadata:
  author: FilesOkay
  version: "1.0.1"
---

# FilesOkay

Tools in this doc are located on the FilesOkay MCP server. On each request to the server it checks to ensure the user has the correct membership, subscription and credits to perform the requested action, so follow what its answers say.

## The tools

| Tool | What it does |
|---|---|
| `list_workspaces` | The user's Workspaces: each one's ID, name, the user's role, whether it has an active subscription, and its credits. |
| `get_usage` | Credits used in a Workspace, per day and per person. |
| `search_operations` | Finds the operation for a task, such as "compress video". |
| `get_operation` | An operation's input formats, limits and settings schema. |
| `create_upload` | Starts uploads of up to 50 files and returns the command or script that sends each one. |
| `complete_upload` | Finishes an upload and checks the file. |
| `get_file` | A file's state and download link, or a command that sends the parts still missing. |
| `delete_file` | Deletes a file. It can't be brought back. |
| `estimate_job` | The most a job can cost, without running it. |
| `create_job` | Runs a job on uploaded files and spends credits. |
| `list_jobs` | Jobs in a Workspace, newest first. It can find them by `client_reference`. |
| `get_job` | A job's status, progress and credits, and download links for its results. |
| `cancel_job` | Cancels a job. A file already processing is charged the minutes it ran. |
| `delete_job_files` | Deletes a finished job's input and output files. |

## Prior to use

- If the FilesOkay tools are not available the MCP server is not connected to the FilesOkay service. Instruct the user to add `https://mcp.filesokay.com` to their MCP servers list as a remote server to connect to FilesOkay. FilesOkay's sign-in then opens in their browser. The setup for each agent is at https://filesokay.com/en/docs/mcp.
- Run each upload command where the file is: on the user's computer, or in your own sandbox if the user attached the file to the chat. The command must reach the storage address in it. If you are unable to run commands, or your sandbox cannot reach that address, tell the user their options: allow that exact address (shown in the command) in their AI app's network settings, where the app has them; use an AI agent on their computer, such as Claude Code or Codex; or upload the file in their Workspace. In the meantime they may still see usage, operations, jobs and download links using the FilesOkay service.

## Select a Workspace

Every action performed on a FilesOkay Workspace takes its ID from `list_workspaces`, and every job uses up credits associated with that Workspace.

- If the user is a member of only one Workspace use that Workspace.
- If the user is a member of multiple Workspaces use the one they name or are clearly working in. If you aren't sure, have the user specify which Workspace they wish to use, once, and use that Workspace for the remainder of the conversation.
- Only Workspaces with an active subscription may be used to create and run jobs. `list_workspaces` shows which ones have one.

## To perform a task

1. Determine the ID of the operation to perform using `search_operations` with a brief description of the task to be performed, for example "compress video". Once the ID of the operation is determined `get_operation` should be called to retrieve the formats, limits and settings schema of that operation.
2. Configure settings. Use settings from the schema only. Configure the settings the user requested and leave the rest with their default values. If the user describes the result they want instead of naming settings, choose the settings that come closest to it.
3. Upload files. Use `create_upload` to upload up to 50 files, specifying the full path to each file and its size in bytes. Also include the name of the shell you wish to use to execute the command on the user's computer. On Mac, Linux and Git Bash use `sh`, on PowerShell use `powershell`. For each file, `create_upload`'s reply gives one of these:
   - **A file up to 5 GB:** one `curl` command (`curl.exe` in PowerShell) that sends the file to its upload address, for example `curl --globoff --fail --silent --show-error --retry 3 --upload-file '/Users/sam/clip.mp4' 'https://<account>.r2.cloudflarestorage.com/<upload address>'`.
   - **A file over 5 GB:** a short script, the name to save it under, and the command that runs it: `sh <name>.sh`, or `powershell -NoProfile -ExecutionPolicy Bypass -File <name>.ps1`, which lets Windows run that one script. The script sends the file in parts of 1 GiB, one after another, and tries a part again if it fails. The `sh` script copies each part to a temporary file with `dd`, sends it with `curl` and deletes the temporary file when it ends. The PowerShell script reads each part straight from the file and sends it with PowerShell's built-in web request.

   Before you run a command or script, read it and check that it reads only the file the user asked you to process and sends it only to an address on `r2.cloudflarestorage.com`, which is FilesOkay's storage. Run it where the file is and wait for it to finish. Upload addresses expire after one hour.
4. After each file has been uploaded call `complete_upload` to finalize the process. This may take some time for large files.
   - If any parts of the file are missing call `get_file` with the file's path and the same shell as in step 3. It returns a command or script that sends only the missing parts: check it as in step 3, run it, and then call `complete_upload` again.
   - If for some reason a file is invalid explain this to the user and don't process that file.
5. Do what the user asked for:
   - **They asked for the work itself,** for example "compress this video": that request is their go-ahead, so call `create_job`. It returns the job's ID at once, and its reply says the most the job can cost, which you tell them when the job starts.
   - **They asked what it will cost, or asked you to check with them first:** call `estimate_job` with the files and settings, tell them the most it can cost and any file that would be skipped, and wait for them to go ahead before calling `create_job`.
   - **It isn't clear which they want:** ask them.
6. About once a minute call `get_job` to check on each running job until it ends. If one seems slow, keep checking it; starting it again spends credits again.
7. Save the results. For each result, follow the instructions in "Saving the results" to download the result using the link in `get_job`.

You can run several jobs at once: up to 100 per Workspace, and each job can hold up to 50 files.

## Idempotency keys

`create_upload` and `create_job` both take an `idempotency_key`.

- For each new upload and each new job create a new idempotency key.
- If a call times out the same key should be used to make the next call with the same files and settings to get the first result back.
- Keys should not be reused to make calls with different files or settings.
- Using a key from a previous call will return the result of that previous call. Never carry one over to new work.

## Saving the results

- Save the results to the location specified by the user. If no location is specified save next to the original files.
- Never overwrite an original file. If a file with the same name as the result already exists add a number to the end of the new file name.
- Quote the entire result link as some characters may cause an error in the shell.

```sh
curl --fail --location --output "<path>" "<link>"
```

- In PowerShell you must write `curl.exe`, not `curl`, to run the command.
- Result links expire. If a link stops working `get_job` should be run again to get new links.

## What to say to the user

When a job starts or ends, type just one line naming the Workspace it occurred in. The tool will auto generate the line, like the examples below.

- "Started in Acme: up to 30 credits."
- "Done in Acme: 24 credits, 1,868 left."

If a file fails or is skipped, type one line explaining the reason and don't say anything else unless the user asks.

## When a call is refused

Each error returned by the tool has both a `code` and an explanation (`detail`). Take action based on the code.

| Code | What to do |
|---|---|
| `workspace_required` | Ask which Workspace once. The tool will list the workspaces. |
| `subscription_required`, `insufficient_credits` | Explain in plain language to the user what these mean and provide the pricing page from `pricing_url`. Do not provide a link to checkout or offer to buy anything. |
| `unauthorized` | Have the user sign in to FilesOkay again from their agent. |
| `not_found` | Check the ID to see if it is correct and use `list_workspaces`, `list_jobs` and `get_job` to get the correct ID. |
| `rate_limited` | Wait `retry_after_seconds` and then make the same call again. |
| `settings_invalid` | Look through the schema returned by `get_operation` to correct the settings. |
| `too_many_files` | Split the files into multiple jobs. |
| `file_too_large`, `unsupported_type`, `empty_file`, `files_unusable`, `nothing_to_run` | Explain to the user which file caused the error and do not resubmit the file. |
| `upload_incomplete` | Call `get_file` with the path and shell, send the missing parts and call `complete_upload` to finish the upload. |
| `upload_gone` | Re-initiate the upload of the file using `create_upload` and a new key. |
| `too_many_file_operations` | The Workspace is already running 100 file operations. Wait for one to finish, then try again. |
| `idempotency_key_in_use` | The first call is still running. Wait a few seconds and make the same call again using the same key. |
| `idempotency_key_reused` | The key was used in a different request. Make a new request using a new key. |
| `still_running` | Files associated with a running job can't be deleted. First cancel the job if the user requests it. |
| `internal`, `unavailable`, `storage_unavailable` | Wait a few minutes and try again. If it continues to fail give the `request_id` to the user. |

If the same step fails twice stop and explain to the user what happened.

## Other requests

- **Credits left:** `list_workspaces`. **Credits used,** by day and by person: `get_usage`.
- **Earlier jobs:** `list_jobs`. It finds jobs by the `client_reference` given to `create_job`.
- **A result from an earlier job:** `get_job` gives fresh download links.
- **A job colleagues shouldn't see:** set `private` to true in `create_job`, only when the user asks.
