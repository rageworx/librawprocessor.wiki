### Example: Flip horizontal.
```
    RAWProcessor* rawp = new RAWProcessor( "test_1000h.img", 1000 );
    if ( rawp != NULL )
    {
        if ( rawp->isLoaded() == true )
        {
            unsigned int param = TRANSFORM_SWAP | TRANSFORM_PARAM_SWAP_V;

            if ( rawp->ApplyTransform( param ) == true )
            {
                // here you can something ...
            }
        }

        delete rawp;
    }
```

### Example: Flip vertical.
```
    RAWProcessor* rawp = new RAWProcessor( "test_1000h.img", 1000 );
    if ( rawp != NULL )
    {
        if ( rawp->isLoaded() == true )
        {
            unsigned int param = TRANSFORM_SWAP | TRANSFORM_PARAM_SWAP_H;

            if ( rawp->ApplyTransform( param ) == true )
            {
                // here you can something ...
            }
        }

        delete rawp;
    }
```

### Example: Rotate 90 degree
```
    RAWProcessor* rawp = new RAWProcessor( "test_1000h.img", 1000 );
    if ( rawp != NULL )
    {
        if ( rawp->isLoaded() == true )
        {
            unsigned int param = TRANSFORM_ROTATE | TRANSFORM_PARAM_ROT_C90;

            if ( rawp->ApplyTransform( param ) == true )
            {
                // here you can something ...
            }
        }

        delete rawp;
    }
```

### Example: Flip vertical & Rotate 90 degree
```
    RAWProcessor* rawp = new RAWProcessor( "test_1000h.img", 1000 );
    if ( rawp != NULL )
    {
        if ( rawp->isLoaded() == true )
        {
            unsigned int param = TRANSFORM_SWAP | TRANSFORM_PARAM_SWAP_V |
                                 TRANSFORM_ROTATE | TRANSFORM_PARAM_ROT_C90;

            if ( rawp->ApplyTransform( param ) == true )
            {
                // here you can something ...
            }
        }

        delete rawp;
    }
```
