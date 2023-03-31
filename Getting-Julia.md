# Juliaup (local)
Use [juliaup](https://github.com/JuliaLang/juliaup) to manage all julia versioning

For some reason juliaup is hard for me to type. Set an alias for it like `jup`.
Instructions for PowerShell and Windows [here](https://www.youtube.com/watch?v=DuV7Erpr6yw&t=128s).
1. Edit your PowerShell profile ($PROFILE in ps)
2. Add `New-Alias -Name jup -Value juliaup`

# Startup.jl (local)
Macro to quickly edit my julia startup file
1. Edit your PowerShell profile ($PROFILE in ps)
2. Add a Function and set an alias to that function

`Function JuliaStartup { code $HOME/.julia/config/startup.jl }`
`Set-Alias -Name jst -Value JuliaStartup`

# Julia Docker Development (containerized local)
From what I can tell this is basically using a pre-made or custom environment (a julia docker image) and combining it with your local project. So you don't have Julia "installed" on your computer. You just have your project files and the Julia environment resides in a docker image in Docker Desktop. You build the image, run it as a container passing it your project and it magically works. Any edits made in the container are persisted to your local machine.
1. Install Docker Desktop
2. Create Dockerfile
3. <some fancy commeand here>
4. Remote Explorer

# Julia Docker Dev Environment (fancy containerized local)
1. Experiment with Docker Dev Environments when they're officially released

# JuliaHub (cloud-based)
1. TBD...