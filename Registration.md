# Registration

The registration consists of the 3 messages sent between the client and the server, initiated by the client.

     Client                                         Server
    ------------------------------------------------------
    (request, blind) = CreateRegistrationRequest(password)

                           request
                 ------------------------->

    (response, oprf_key) = CreateRegistrationResponse(request,
                             server_public_key,
                             credential_identifier,
                             oprf_seed)

                           response
                 <-------------------------

    (record, export_key) = FinalizeRequest(client_private_key,
                                           password,
                                           blind,
                                           response)

                           record
                 ------------------------->

## CreateRegistrationRequest

todo

## CreateRegistrationResponse

todo

## FinalizeRequest

todo