# diff files and folders

    diff -ur folder\_1 folder\_2 | diffnav        # compare folders
    diff -r -x ".git" folder\_1 folder\_2            # compare folders, but exclude .git
    cmp -cl binary\_1 binary\_2                    # compare binary files
    diff -y <(ls -l dir1) <(ls -l dir2)          # compare result of two streams
