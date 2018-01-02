## Deprecated sections

* [Enable encryption of Data at rest](#encrypt-data-at-rest)

## <a name="encrypt-data-at-rest"></a>Enable encryption of data at rest

This system uses AWS Dynamo DB as the internal event store.
If you require the data stored in this table to be encrypted, ensure to set up 
`KMS_KEY_ARN` and `DATA_ENCRYPTION_KEY`.

`KMS_KEY_ARN` - refers to the AWS KMS key to be used for encrypting
`DATA_ENCRYPTION_KEY` - refers to the salt that goes along with encryption

It is recommended to encrypt this file if it included in the repository.
