For a library named `$lib`, in directory `$dir` (`common`, `gi`, `pando` or `sr` at the moment) run:

`nx g lib $dir-$lib --directory libs/$dir/$lib --importPath @genshin-optimizer/$dir/$lib`

For example, generating the Star Rail UI library named `sr-ui`:

`nx g lib sr-ui --directory libs/sr/ui --importPath @genshin-optimizer/sr/ui`