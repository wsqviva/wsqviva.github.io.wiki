&#8194;&#8194;Gulp is a prevalent task runner used to project building. It believe in code than configuration, which based on stream, and it's api looks friendly to developer, especially `gulp.watch` method, endow you auto build, when file changes happen the listener perform the build task. But with the project growing rapidly, the build process may takes a long time, it's annoying. So the problem arise, what we can do in this scenario?
 
&#8194;&#8194;In fact, gulp offical README, recommend four plugins
> gulp-changed - only pass through changed files  
> gulp-cached - in-memory file cache, not for operation on sets of files  
> gulp-remember - pairs nicely with gulp-cached  
> gulp-newer - pass through newer source files only, supports many:1 source:dest

