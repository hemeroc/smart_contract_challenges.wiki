# Challenge 8 - The One and Only

## Story

Die Zeit vergeht. Alte Fehler sind vergessen und Sie haben sich einen Namen in der Firma gemacht. Ihr Tag beginnt wie jeder andere auf dem Weg durch die Lobby hin zum Aufzug. 

"Da sind aber viele Leute", wundern Sie sich und gehen zu der Traube an Menschen, die sich vor dem schwarzen Brett der Firma gesammelt hat. Ein großer Zettel ist aufgehängt worden, mit folgender Aufschrift: 

"Langsam aber doch wird es Zeit für mich in den Ruhestand zu gehen. Du denkst, du könntest der neue Chef sein? Das werden wir sehen. Reiße einen Zettel ab und beiweise, dass du mir ein würdiger Nachfolger sein kannst. Du hast Zeit bis genau in 48 Stunden. Gespannt werde ich auf den Einen warten." 

Verdutzt blicken Ihre Augen zu den Abreiß-Streifen am unteren Ende des Zettels. Doch dann müssen Sie schmunzeln. Ja, so kannten Sie Ihren Boss, immer eine Herausforderung auf Lager. "Meine eigene Firma", Ihr Kopf hängt noch an dem verlockenden Gedanken fest, als Ihr Körper Ihnen schon voraus eilt und einen Zettel abreißt. 

"Ich werde es sein", murmeln sie nur und beginnen vor Aufregung die Stufen hinauf zu laufen. 

Die finale Runde beginnt.

## Source Code (gekürzt)

```javascript
contract FinalQuest {
    address private addr1;
    address private addr2;
    mapping(address => uint256) public worthiness;
    uint256 private seed;
    address public theNewBoss;
    uint public commitment;

    event ProofOfWorthiness(address from, bool eingabe, uint randomValue);

    constructor(uint256 _seed) public payable {
        seed = _seed;
        theNewBoss = msg.sender;
        commitment = msg.value;
    }

    function iAmTheOnlyOne() public payable {
        require(msg.sender != theNewBoss);
        require(worthiness[msg.sender] >= 10);
        require(msg.value > commitment);

        theNewBoss.transfer(address(this).balance);
        commitment = msg.value;
        theNewBoss = msg.sender;
    }

    function proofOfWorthiness(bool _head) public {
        uint pr = pseudoRandom(0, 100);
        if ((pr < 50 && !_head) || (pr >= 50 && _head))
            worthiness[msg.sender] += 1;
        else
            worthiness[msg.sender] = 0;
        emit ProofOfWorthiness(msg.sender, _head, pr);
    }

    function pseudoRandom(uint _min, uint _max) private returns(uint256) {
        // adapt the seed for increased entropy
        seed = uint(keccak256(seed, msg.sender, tx.origin));
        // random number depends on the miner choosen values: difficulty, timestamp (extra entropy) 
        // miner could interfere with this part
        uint rand = uint(keccak256(seed, block.difficulty, block.timestamp, block.number));
        // mix with the current block hash (increase entropy)
        // this should be very hard for the miner to foul around with
        rand = uint(keccak256(blockhash(block.number), rand));
        // adjust the random to specified range
        rand = _min + (rand) % ((_max - _min) + 1);
        return rand;
    }
}
```