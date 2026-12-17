# diff files and folders

    diff -ur folder_1 folder_2i | diffnav        # compare folders
    diff -r -x ".git" folder1 folder2            # compare folders, but exclude .git
    cmp -cl binary_1 binary_2                    # compare binary files
    diff -y <(ls -l dir1) <(ls -l dir2)          # compare result of two streams
