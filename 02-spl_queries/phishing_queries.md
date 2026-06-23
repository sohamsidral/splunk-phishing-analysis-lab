# SPL Queries Used

## View All Logs
```spl
index=phishing
```

## SPF Failure Analysis
```spl
index=phishing spf_status=Fail
```

## SPF Investigation
```spl
index=phishing spf_status=Fail
| table _time sender recipient subject
```

## DMARC Failure Analysis
```spl
index=phishing dmarc_status=Fail
| table _time sender recipient subject spf_status dkim_status dmarc_status
```

## Suspicious Attachments
```spl
index=phishing attachment!="None"
| table _time sender recipient subject attachment
```

## CEO Impersonation Analysis
```spl
index=phishing
| search sender="ceo*"
| table _time sender recipient subject
```
