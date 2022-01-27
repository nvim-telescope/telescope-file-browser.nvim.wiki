A place for the community to share configurations.

## Table Of Contents
- [Input Callbacks](#input-callbacks)
- [ Make selection start at the second index](#make-selection-start-at-the-second-index)

## Input Callbacks

### Trigger The File Browser on /

```lua
local os_sep = require "plenary.Path".sep
local action_state = require "telescope.actions.state"
local fb_actions = require "telescope".extensions.file_browser.actions

require("telescope").setup({
extensions = {
  file_browser = {
    on_input_filter_cb = function(prompt)
      if prompt:sub(-1, -1) == os_sep then
        local prompt_bufnr = vim.api.nvim_get_current_buf()
	if vim.bo[prompt_bufnr].filetype == "TelescopePrompt" then
	  local current_picker = action_state.get_current_picker(prompt_bufnr)
	  if current_picker.finder.files then
	  fb_actions.toggle_browser(prompt_bufnr, { reset_prompt = true })
	  current_picker:set_prompt(prompt:sub(1, -2))
         end
      end
     end
			end,
		},
	},
})
```

## Make selection start at the second index

This is useful when you want to use file browser in normal mode and navigate as if you are in lf, ranger or nnn.

```bash 
Telescope file_browser default_selection_index=2
```
