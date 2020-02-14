# How to add new column

### Iswebapi
1. Create new field in entity in `.model` package
2. Change `auto-ddl` in `application.properties` to `update`
3. Run web api
3. Stop web api
3. Run tests
4. Set back to `verify`


### Ismobileapp
1. Create new field in needed model
2. Modify `StubConnector` results for sufficient method if needed
2. Check json tests. Run them and add jsonned field result where it is failing
3. If fails nowhere, write new test


### Isadmin
1. Add new field to View if needed
2. If column is not of text type, add mappings