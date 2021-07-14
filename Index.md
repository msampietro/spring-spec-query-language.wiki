## Usage

SpecificationBuilder<Movie> movieSpecBuilder = new SpecificationBuilderImpl<>(objectMapper, Movie.class); 

## Search String Required Format

### [**attribute**] [**operation**] [**value**]
e.g. _/movies?search=ranking>5_

### [**relatedEntity**] . [**attribute**] [**operation**] [**value**]
e.g. _/movies?search=actors.lastName~deniro_

### [**relatedEntity**] . [**nestedRelatedEntity/ies**] [**operation**] { [**attribute**] = [**value**] }
e.g. _/movies?search=actors.genres:{name=drama}_

encoded e.g: _/movies?search=actors.genres:%7Bname=drama%7D_

{ = %7B

} = %7D

**IMPORTANT**: Do not forget to encode the URL before interacting with the API to avoid
malformed request errors.

## Supported Operations:

* [Equality](https://github.com/msampietro/spring-spec-query-language/wiki/Equality-Operation)
* [Negation](https://github.com/msampietro/spring-spec-query-language/wiki/Negation-Operation)
* [GreaterThanOrEqual](https://github.com/msampietro/spring-spec-query-language/wiki/GreaterThanOrEqual-Operation)
* [LessThanOrEqual](https://github.com/msampietro/spring-spec-query-language/wiki/LessThanOrEqual-Operation)
* [Like](https://github.com/msampietro/spring-spec-query-language/wiki/Like-Operation)
* [Contains](https://github.com/msampietro/spring-spec-query-language/wiki/Contains-Operation)
* [Starts With](https://github.com/msampietro/spring-spec-query-language/wiki/Starts-With-Operation)
* [Ends With](https://github.com/msampietro/spring-spec-query-language/wiki/Ends-With-Operation)
* [Collection Contains](https://github.com/msampietro/spring-spec-query-language/wiki/Collection-Contains-Operation)

## Search Concatenation Using AND Predicate [ **,** ]

e.g: _/movies?search=ranking>5,name:\*wars\*_

Hibernate: select […] **from movie** movie0_ **where movie0_.ranking>=5 and (upper(movie0_.name) like ?)**

## Search Concatenation Using OR Predicate [ **'** ]

e.g: _/movies?search=ranking>5'name:\*wars\*_

Hibernate: select […] **from movie** movie0_ **where movie0_.ranking>=5 or upper(movie0_.name) like ?**