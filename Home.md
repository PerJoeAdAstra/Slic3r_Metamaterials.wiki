Welcome to the Slic3r_Metamatrials wiki!

This project can be compiled from source using the slic3r compilation instructions found on their wiki:
- OS-X: https://github.com/slic3r/Slic3r/wiki/Running-Slic3r-from-git-on-OS-X
- Linux: https://github.com/slic3r/Slic3r/wiki/Running-Slic3r-from-git-on-GNU-Linux
- Windows: https://github.com/slic3r/Slic3r/wiki/Running-Slic3r-from-git-on-Windows

To use the extra settings you can either 
- startup slic3r from the command line with settings for the metamaterials as arguments. This will make them appear as options in the slic3r software
  e.g. `perl slic3r.pl --fill-pattern arrowhead --fill-meta-angle 10 --fill-meta-l 1 --fill-meta-h 1 --fill-density 10` \newline
  note: These menu options will disappear if switching to a preset

- Right click on an individual shape and go into settings. This will bring up a menu where you can add the metamaterial 
  infill to the specific shape. The metamaterial options are under infill.