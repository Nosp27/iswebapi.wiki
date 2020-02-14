# How to add new column

### Iswebapi
1. Create new field in entity in `.model` package
2. Create getter and setter for field
2. Go to entity `Controller` class, find update method and call setter for newly added field
2. Create migration file: `V<version>__<migration_description>.sql` in `resources/db/migration`
3. Run web api
3. Stop web api
3. Run web api tests


### Ismobileapp
1. Create new field in needed model
2. Annotate it with `@JSONField`
2. Modify `StubConnector` results for sufficient method if needed
2. Check json tests. Run them and add jsonned field result where it is failing
3. If fails nowhere, write new test


### Isadmin
1. Open `EntityView.js`. If there is no sufficient view for column data, write it
2. Go go method `CategoryView`, `RegionView` or `FacilityView`
3. Add `EntityField` with name, id and description
4. If column is not of text type, add mappings