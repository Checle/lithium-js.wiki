# Conventions

## Git message

    issue = "#" integer
    closing_issue = issue
    tag = issue

    string = 1*(ALPHA / DIGIT / " " / "," / ";")
    topic = string

    message = [closing_issue] [topic ":"] string *tag