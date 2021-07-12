## Search String Format

### [**attribute**][**operation**][**value**]
.e.g. _/movies?search=ranking>5_

### [**relatedEntity**].[**attribute**][**operation**][**value**]
.e.g. _/movies?search=actors.lastName~deniro_

### [**relatedEntity**].[**nestedRelatedEntity/ies**][**operation**]{[**attribute**]=[**value**]}
.e.g. _/movies?search=actors.genres:{name=drama}_

encoded .e.g: _/movies?search=actors.genres:%7Bname=drama%7D_

{ = %7B

} = %7D

**IMPORTANT**: Don't forget to encode the URL before interacting with the API to avoid
malformed request errors
