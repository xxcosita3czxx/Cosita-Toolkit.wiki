# Info

This module can be used for various things, like windows memory address editing, or getting some info.

and here is all things you can do:

# Cosita's ToolKit

## memMod

This function can edit windows memory address of pid

----------

| Parameter | Args | Type     | Description                |
| :-------- | :---------- |:------- | :------------------------- |
| `memMod.check()` | `pid, memory_address` | `value` | Checks for value inside address | 
| `memMod.modify()` | `pid, memory_address, new_value` | `func` | Edits value inside address |
| `memMod.pid_by_name()` | `window_tittle, exe_name` | `int` | Gets pid from name and exe |

## github_api

This one can do things with github API, like getting persons name

----------

| Parameter | Args        | Type    | Description                |
| :-------- | :---------- |:------- | :------------------------- |
| `github_api.get_last_info_raw` | `name, save_place(optional), file_name(optional)` | `json file` | Gets last info of person raw, and saves it inside json file |