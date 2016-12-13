# Example 
* It could be create a new RAWProcessor from new size with filtering method.
```
#include <cstdio>
#include <cstdlib>
#include "rawprocessor.h"

int main( int argc, char** argv )
{
    RAWProcessor* rawp1 = new RAWProcessor( "test_3072h.img", 3072 );

    if ( rawp1 != NULL )
    {
        if ( rawp1->isLoaded() == true )
        {
            RAWProcessor* rawp2 = rawp1->rescale( 1000, 1000, RAWProcessor::RESCALE_LANZCOS3 );

            if ( rawp2 != NULL )
            {
                FILE* fp = fopen( "out_1000h.img", "wb" );
                if ( fp != NULL )
                {
                    fwrite( rawp2->data(), 1, rawp2->datasize() * 2, fp );
                    fclose( fp );
                }

                delete rawp2;
            }
        }

        delete rawp1;
    }

    return 0;
}
```