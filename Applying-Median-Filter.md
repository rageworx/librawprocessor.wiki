### Example: Applying Sharpen Filter.
```
    RAWProcessor* rawp = new RAWProcessor( "test_1000h.img", 1000 );
    if ( rawp != NULL )
    {
        if ( rawp->isLoaded() == true )
        {
            rawp->ApplyMedianFilter();
        }

        delete rawp;
    }
```
