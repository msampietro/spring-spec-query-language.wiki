General Search String Required Format

[attribute][operation][value]

.e.g. /movies?search=ranking>5

[relatedEntity].[attribute][operation][value]

.e.g. /movies?search=actors.lastName~deniro

[relatedEntity].[nestedRelatedEntity/ies][operation]{[attribute]=[value]}

.e.g. /movies?search=actors.genres:{name=drama}

encoded .e.g: /movies?search=actors.genres:%7Bname=drama%7D

{ = %7B

} = %7D

IMPORTANT: Don't forget to encode the URL before interacting with the API to avoid malformed request errors
