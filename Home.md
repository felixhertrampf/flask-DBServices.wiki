Welcome to the flask-DBServices wiki!

The Flask DB Services:

**DBService(db)**
* Base class for simple CRUD operations


**ModelService(db, model)**
* Advanced functionality extending DBService
* Model-specific actions like: count, existsBy, get_latest, get_random etc

**OptionalModelService(db, model)**
* Wraps methods that return a model or None with [PyOptional](https://github.com/felixhertrampf/PyOptional/)