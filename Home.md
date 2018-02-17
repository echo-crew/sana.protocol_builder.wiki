## Setting Up the Project
https://github.com/SanaMobile/sana.protocol_builder/wiki/Setting-Up-Development-Environment-Guide

## Connect to psql:
`psql sample_db_user  -h 127.0.0.1 -d sample_db_name`

## Starting server
https://github.com/SanaMobile/sana.protocol_builder/wiki/Setting-Up-Development-Environment-Guide

## Adding a new Concept:
1. run `python manage.py createsuperuser` to create a new admin user
2. go to [http://localhost:8000/admin/](http://localhost:8000/admin/)
3. Click on the `Add` link on the `Concepts` row
4. Add the following 2 concepts:
    1. Text type:
        - name: FEVER POST SX
        - display_name: Fever post surgery.
        - description: Patient presents with fever subsequent to surgical procedure.
        - data_type: 'string' 
        - mime_type: 'text/plain'

    2. Complex concept:
        - name: SX SITE IMAGE
        - display_name: Surgical site image.
        - description: Image of surgical site post surgery.
        - data_type: 'complex' 
        - mime_type: 'image/png'
