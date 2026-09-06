# Chapter 6: Shell Scripting Basics

## What is Shell Scripting?

Shell scripting is the process of writing a series of commands for the shell to execute. It automates repetitive tasks and makes system administration easier.

## Shell Script Fundamentals

A shell script is a file containing commands that the shell executes sequentially. You can use:
- Variables
- Conditional statements (if/else)
- Loops (for, while)
- Functions
- Command substitution

## Basic Shell Script Structure

```bash
#!/bin/bash
# This is a comment
echo "Hello World"
```

The first line `#!/bin/bash` is called a shebang and tells the system to use bash to execute the script.

## Variables in Shell Scripts

Variables store data that can be used throughout the script:

```bash
name="Venkatesh"
echo "Hello, $name"
```

## Conditional Statements

```bash
if [ condition ]; then
    # commands
else
    # commands
fi
```

## Loops

**For loop:**
```bash
for i in 1 2 3; do
    echo $i
done
```

**While loop:**
```bash
while [ condition ]; do
    # commands
done
```

## Real-World Application at Work

From my production experience:

- **Automating log rotation** — Scripts to clean up old logs
- **Monitoring disk usage** — Alert when disk is full
- **Starting/stopping services** — Automate service management
- **Data backup** — Schedule and automate backups
- **Incident response** — Scripts to gather diagnostic information

## Making Scripts Executable

```bash
chmod +x script.sh
./script.sh
```

## Common Mistakes to Avoid

- Forgetting the shebang line
- Not quoting variables properly
- Incorrect conditional syntax
- Not making script executable

## Key Takeaways

✓ Shell scripts automate repetitive tasks
✓ Start with #!/bin/bash shebang
✓ Use variables, conditionals, and loops for complex logic
✓ Make script executable with chmod +x
✓ Shell scripting is essential for DevOps automation
EOF
cat /home/claude/devops-learning-journey/01-Linux-Foundation/06-shell-scripting.md
Output

# Chapter 6: Shell Scripting Basics

## What is Shell Scripting?

Shell scripting is the process of writing a series of commands for the shell to execute. It automates repetitive tasks and makes system administration easier.

## Shell Script Fundamentals

A shell script is a file containing commands that the shell executes sequentially. You can use:
- Variables
- Conditional statements (if/else)
- Loops (for, while)
- Functions
- Command substitution

## Basic Shell Script Structure

```bash
#!/bin/bash
# This is a comment
echo "Hello World"
```

The first line `#!/bin/bash` is called a shebang and tells the system to use bash to execute the script.

## Variables in Shell Scripts

Variables store data that can be used throughout the script:

```bash
name="Venkatesh"
echo "Hello, $name"
```

## Conditional Statements

```bash
if [ condition ]; then
    # commands
else
    # commands
fi
```

## Loops

**For loop:**
```bash
for i in 1 2 3; do
    echo $i
done
```

**While loop:**
```bash
while [ condition ]; do
    # commands
done
```

## Real-World Application at Work

From my production experience:

- **Automating log rotation** — Scripts to clean up old logs
- **Monitoring disk usage** — Alert when disk is full
- **Starting/stopping services** — Automate service management
- **Data backup** — Schedule and automate backups
- **Incident response** — Scripts to gather diagnostic information

## Making Scripts Executable

```bash
chmod +x script.sh
./script.sh
```

## Common Mistakes to Avoid

- Forgetting the shebang line
- Not quoting variables properly
- Incorrect conditional syntax
- Not making script executable

## Key Takeaways

✓ Shell scripts automate repetitive tasks
✓ Start with #!/bin/bash shebang
✓ Use variables, conditionals, and loops for complex logic
✓ Make script executable with chmod +x
✓ Shell scripting is essential for DevOps automation
