# checkpatch.pl for gfarm project

[checkpatch.pl](https://github.com/oss-tsukuba/gfarm/blob/2.8/util/checkpatch/checkpatch.pl) is modified version of linux kernel's checkpatch.pl script for gfarm project. 

Change summary from [original](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/scripts/checkpatch.pl?id=ab658321f) (from linux kernel git ab658321f):

  * check return values are surrounded by parentheses 
  * don't check assignment in condition 
  * don't check CVS keywords 
  * don't check redundant braces 
  * make --no-tree --no-signoff option to default 
  * add --no-utf8 option to disable invalid UTF-8 check 
  * modify help message 

## Sample Usage

  * check source code 
        
        $ checkpatch.pl -f *.[ch]
        

  * check before commit 
        
        $ env LANG=C svn diff | checkpatch.pl -
        
