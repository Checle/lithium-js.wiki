# Conventions

## Git message

    issue = "#" integer
    closing_issue = issue
    tag = issue

    string = *(ALPHA / DIGIT / " " / "," / ";")
    topic = string

    message = [closing_issue] [topic ":"] string *tag