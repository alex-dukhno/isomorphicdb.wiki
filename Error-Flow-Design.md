protocol 
`type QueryResult = std::result::Result<QueryEvent, QueryError>;`

query stages:
 * parsing
 * transforming
 * storage execution
     * frontend storage
     * backend storage