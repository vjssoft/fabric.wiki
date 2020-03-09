https://medium.com/1950labs/setup-hyperledger-fabric-in-multiple-physical-machines-d8f3710ed9b4

1. 조직 생성
- config-orderer.yaml
```
OrdererOrgs:
  - Name: Orderer
    Domain: $MYDOMAIN
    EnableNodeOUs: true
    Specs:
      - Hostname: orderer
```

- config-org1.yaml
peer를 2개 이상 만든다.
```
PeerOrgs:
  - Name: Org1
    Domain: org1.$MYDOMAIN
    EnableNodeOUs: true
    Template:
      Count: 2
      SANS:
        - localhost
    Users:
      Count: 0
```

```bash
cryptogen generate --config=./config/crypto-config-org1.yaml --output="organizations"
```

`
