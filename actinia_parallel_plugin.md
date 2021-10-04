# ideas for a plugin for parallel processing chain organization and execution
actinia should be able to receive a list of PCs and execute them in parallel, e.g. to perform the same processing chain for different regions, or execute independent PCs at the same time

```
{
    "processing_host": "{{ processing_host }}",
    "processing_platform_name": "{{ processing_platform_name }}",
    "jobs": [
        {
            "list": [
                {
                    "module": "my.module.1",
                    "id": "dummy_1",
                    "inputs":[
                        {"param": "mykey", "value": "myval"},
                        {"param": "mykey2", "value": "myval2"}
                    ]
                }
            ],
            "parallel": "true",
            "version": "1"
        },
        {
            "list": [
                {
                    "module": "my.module.2",
                    "id": "dummy_2",
                    "inputs":[
                        {"param": "mykey", "value": "myval"},
                        {"param": "mykey2", "value": "myval2"}
                    ]
                }
            ],
            "parallel": "true",
            "version": "1"
        },
        {
            "list": [
                {
                    "module": "my.module.3",
                    "id": "dummy_3",
                    "inputs":[
                        {"param": "mykey", "value": "myval"},
                        {"param": "mykey2", "value": "myval2"}
                    ]
                },
                {
                    "module": "my.module.4",
                    "id": "dummy_4",
                    "inputs":[
                        {"param": "mykey", "value": "myval"},
                        {"param": "mykey2", "value": "myval2"}
                    ]
                }
            ],
            "parallel": "false",
            "version": "1"
        }
    ]
}
```