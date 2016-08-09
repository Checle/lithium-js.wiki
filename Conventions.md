## Git messages

    issue = "#" integer
    closing_issue = issue
    tag = issue

    upper_case = %x41-5A  ; A-Z
    string = upper_case *(ALPHA / DIGIT / " " / "," / ";") ALPHA  ; Messages start with an upper case letter and end in a letter

    topic = string
    verb_infinitive = string
    body = verb_infinitive " " string  ; Messages contain a verb

    message = [closing_issue] [topic ":"] body *tag