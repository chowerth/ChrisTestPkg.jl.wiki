# PkgTemplates
Use [PkgTemplates](https://github.com/JuliaCI/PkgTemplates.jl) to create your julia project.
1. Add it to your global environment (like v1.9) so it's easily available
1.5 Add your common development package template to Revise
`TBD...`
2. Run it in interactive mode and basically select all the defaults. The only thing you'll probably change is the Plugins. I'd use GitHub Actions for CICD and use Coveralls for test coverage
3. Once the project is created create a GitHub repo with the same name as your new project except add .jl to the end of it. 
So "MyTest" becomes "MyTest.jl". Then link your local git repository with GitHub's:

`git remote add origin https://github.com/chowerth/ChrisTestPkg.jl.git`

`git branch -M main`

 `git push -u origin main`

4. Create a coveralls account if you don't have one
5. Add and link your julia package repository with coveralls


7. [Create a GitHub Secret](https://docs.github.com/en/actions/security-guides/encrypted-secrets) with your Coveralls token so your test coverage will work for cicd

# The Manual Way
Follow this tutorial series: [manual CICD setup](https://www.youtube.com/playlist?list=PLFi8CfyKbgDFYCba471yBhrGc3n2Pd1fu)