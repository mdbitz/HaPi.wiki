# Get a client:

    $client_id = 11111;
    $result = $this->harvest_api->getClient($client_id);
    if ($result->isSuccess())
    {
        $client = $result->data;
    }


