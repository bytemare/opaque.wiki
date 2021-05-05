# Online Login and Authenticated Key Exchange

Client                                         Server
    ------------------------------------------------------
     ke1 = ClientInit(client_identity, password, client_info)

                            ke1
                 ------------------------->

     ke2 = ServerInit(server_identity, server_private_key,
                       server_public_key, record,
                       credential_identifier, oprf_seed, ke1)

                            ke2
                 <-------------------------

       (ke3,
       server_info,
       session_key,
       export_key) = ClientFinish(password, client_identity,
                                 server_identity, ke2)

                            ke3
                 ------------------------->

                          session_key = ServerFinish(ke3)

## ClientInit

todo

## ServerInit

todo

## ClientFinish

todo

## ServerFinish

todo