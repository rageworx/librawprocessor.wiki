## Examples 1
 * Create a new RAWProcessor from test.raw image file that decided to 1566 height.
 * width automatically adjusted by height.
```
    RAWProcessor* rawproc = new RawProcessor( "test.raw", 1566 );
    if ( rawproc != NULL )
    {
    	if ( rawproc->isLoaded() == true )
    	{
        	// some works ...
            
            rawproc->Unload();
            delete rawproc;
            rawproc = NULL;
        }
    }
```

## Example 2
* Create a new class, and load then later.
```
    RAWProcessor* rawproc = new RawProcessor();
    if ( rawproc != NULL )
    {
    	rawproc->Load( 'test.raw', RAWProcessor::LMATRIX_NONE, 1566 );
    	if ( rawproc->isLoaded() == true )
    	{
        	// some works ...

			rawproc->Unload();
            delete rawproc;
            rawproc = NULL;
        }
    }
```
## Example 3
* Create a new class, and load from memory pointer.
* Remember, RAWProcessor not duplicate memory from reference pointer.
* Don't delete reference memory while RAWProcessor need work.
```
    RAWProcessor* rawproc = new RawProcessor();
    if ( rawproc != NULL )
    {
    	rawproc->LoadFromMemory( refrawmem, refrawmemsz, RAWProcessor::LMATRIX_NONE, 1566 );
    	if ( rawproc->isLoaded() == true )
    	{
        	// some works ...

            delete rawproc;
            rawproc = NULL;
	}
    }
```
