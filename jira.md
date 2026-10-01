# jira(1)

    jira issue list                                                 # list issues of default project
    jira issue list --project PROJECT\_ID                            # list issues of project `PROJECT_ID`

    jira issue list -s ~Closed -s ~Cancelled -a $(jira me)          # issues assigned to me other than Closed or Cancelled
    jira issue list -q 'fixVersion = "1.17.3"' --plain              # issues assigned to a release (fixed version)
    jira issue list "foo"                                           # issues containing "foo"


