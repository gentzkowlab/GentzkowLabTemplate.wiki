This is a to-do list as described in this [comment](https://github.com/gentzkow/template/issues/96#issuecomment-1872567507).

* Revisit dependency handling
* Add examples scripts and run_XXX commands for Lyx and Matlab
* Improve error handling -- make.sh should report errors in Python / R / Stata / Latex scripts
* Improve logging -- make.log should nicely report the start and end of make logging, the start and end of each script, and as much verbose feedback on what's going on within each script as possible
* Creating /external/ with links
* Use .yaml for local_env?
* Defaults for executables
* Make local_env totally optional?
* Write nice header comments for shell commands
* check_setup command
* What about output_local / external output?
* How to separate tables/figures from main scripts
* License
* Add to lab manual recommended tools -- VS Code?
* Path handling for repo graph; scripts report their dependencies?
* Update so individual make.sh scripts can run out of the box without any setup step; need to handle case where local_env.sh doesn't exist; use default version
* Revisit filling tables in Excel (see [#277](https://github.com/project-alethea/deactivation/issues/277) in `deactivation`)
* Create an automated script to check that all examples run correctly without errors