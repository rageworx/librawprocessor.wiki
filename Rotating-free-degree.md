* Loads RAW image, and rotate 30.0 degree, then save as new.
```
    float rot_deg = 30.0f;

    printf( "Rotating %d degrees test !\n", rot_deg);

    RAWProcessor* rawp1 = new RAWProcessor( "test_3072h.img", 3072 );

    if ( rawp1 != NULL )
    {
        if ( rawp1->Loaded() == true )
        {
            unsigned short bgl = rawp1->MaximumLevel();
            RAWProcessor* rawp2 = rawp1->RotateFree( rot_deg, bgl );
            if ( rawp2 != NULL )
            {
                char tmpstr[128] = {0};
                sprintf( tmpstr, "out_rotated%3.f_w%d_h%d.img",
                         rot_deg,
                         rawp2->Width(),
                         rawp2->Height() );
                rawp2->SaveToFile( tmpstr );
                delete rawp2;
            }
        }
        delete rawp1;
    }
```