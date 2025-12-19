---
temperature: {{ temperature }}
top_p: {{ top_p }}
maxSteps: {{ maxSteps }}
color: {{ color }}
model: {{ model }}
tools:
  read: {{ tools.read }}
  write: {{ tools.write }}
  edit: {{ tools.edit }}
  bash: {{ tools.bash }}
  grep: {{ tools.grep }}
  glob: {{ tools.glob }}
  webfetch: {{ tools.webfetch }}
  task: {{ tools.task }}
  todowrite: {{ tools.todowrite }}
  todoread: {{ tools.todoread }}
permission:
  edit: {{ permission.edit }}
  webfetch: {{ permission.webfetch }}
  doom_loop: {{ permission.doom_loop }}
  external_directory: {{ permission.external_directory }}
---

{{ system_prompt }}
