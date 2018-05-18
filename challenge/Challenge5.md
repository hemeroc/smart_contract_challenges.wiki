# Challenge 5 - Alt Bekanntes

## Story

Neuer Job, neues Haus, neue Stadt. Ihr Leben könnte nicht aufregender sein. Sie genießen das Dasein als angesehener Block-Chain Experte in einer renomierten Firma und bekommen endlich die Art von Arbeit, die Sie wirklich interessiert. 

«Hab hier nur noch einen Contract eines Kunden vor Feierabend.» 

«Alles klar, schicks einfach rüber», antworten Sie zufrieden Ihrem neuen Arbeitskollegen. Eine halbe Minute später haben Sie die Zeilen vor sich. Üblicher-Code, Übliche-Routine... wie langweilig, denken Sie. Ein übliches Vorgehen mit ein paar Änderungen, aber eigentlich nichts Neues. Sie wollen Ihre Antwort schon senden, als es plötzlich Klick macht. 

«Halt Stop», flüstern Sie, als Sie ein alt bekanntes Gefühl überrollt. Hinter einer Hürde, versteckt sich etwas das Ihnen nur allzu bekannt vorkommt. Innerlich müssen Sie leicht lachen: «Ich bitte euch, das ist doch Schnee von gestern.» 

Und Runde 5 beginnt.

## Source Code (gekürzt)

```javascript
contract StakeVoting{
    address private a;
    address private b;
    mapping (bytes32 => uint) public totalVotes;
    mapping (bytes32 => mapping(address => uint)) public votes;
    bytes32[] public candidateList;
    // will be published after the voting is over.
    bytes32 private redemptionCode;

    constructor(bytes32 _redemptionCode, bytes32[] _candidateNames) public  {
        candidateList = _candidateNames;
        redemptionCode = _redemptionCode;
    }

    function totalVotesFor(bytes32 _candidate) view public returns (uint)  {
        require(validCandidate(_candidate));
        return totalVotes[_candidate];
    }

    function voteForCandidate(bytes32 _candidate) public payable {
        require(validCandidate(_candidate));
        votes[_candidate][msg.sender] += msg.value;
        totalVotes[_candidate] += msg.value;
    }

    function redeemVote(bytes32 _redemptionCode, bytes32 _candidate) public {
        require(votes[_candidate][msg.sender] > 0);
        require(_redemptionCode == redemptionCode);
        msg.sender.call.value(votes[_candidate][msg.sender])();
        votes[_candidate][msg.sender] = 0;
    }

    function validCandidate(bytes32 candidate) constant private returns (bool) {
        for(uint i = 0; i < candidateList.length; i++) {
            if (candidateList[i] == candidate) {
                return true;
            }
        }
        return false;
    }
}

```