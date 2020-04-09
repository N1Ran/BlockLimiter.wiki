```xml  
<?xml version="1.0" encoding="utf-8"?>
<BlockLimiterConfig xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <LimitItems>
    <LimitItem>
      <Name>GridShipTools</Name>
      <BlockList>
        <string>drill</string>
        <string>shipgrinder</string>
        <string>shipwelder</string>
      </BlockList>
      <BlockPairName />
      <Exceptions />
      <Limit>15</Limit>
      <LimitFaction>false</LimitFaction>
      <GridTypeBlock>AllGrids</GridTypeBlock>
      <LimitGrids>true</LimitGrids>
      <LimitPlayers>false</LimitPlayers>
      <Punishment>DeleteBlock</Punishment>
      <IgnoreNpcs>true</IgnoreNpcs>
      <RestrictProjection>true</RestrictProjection>
    </LimitItem>
    <LimitItem>
      <Name>GridProduction</Name>
      <BlockList>
        <string>Assembler</string>
        <string>Refinery</string>
      </BlockList>
      <BlockPairName />
      <Exceptions />
      <Limit>15</Limit>
      <LimitFaction>false</LimitFaction>
      <GridTypeBlock>AllGrids</GridTypeBlock>
      <LimitGrids>true</LimitGrids>
      <LimitPlayers>false</LimitPlayers>
      <Punishment>DeleteBlock</Punishment>
      <IgnoreNpcs>true</IgnoreNpcs>
      <RestrictProjection>true</RestrictProjection>
    </LimitItem>
    <LimitItem>
      <Name>ShipToolsPlayers</Name>
      <BlockList>
        <string>drill</string>
        <string>shipgrinder</string>
        <string>shipwelder</string>
      </BlockList>
      <BlockPairName />
      <Exceptions />
      <Limit>50</Limit>
      <LimitFaction>false</LimitFaction>
      <GridTypeBlock>AllGrids</GridTypeBlock>
      <LimitGrids>false</LimitGrids>
      <LimitPlayers>true</LimitPlayers>
      <Punishment>DeleteBlock</Punishment>
      <IgnoreNpcs>false</IgnoreNpcs>
      <RestrictProjection>true</RestrictProjection>
    </LimitItem>
    <LimitItem>
      <Name>PlayerProduction</Name>
      <BlockList>
        <string>Assembler</string>
        <string>Refinery</string>
        <string>blastfurnace</string>
      </BlockList>
      <BlockPairName />
      <Exceptions />
      <Limit>100</Limit>
      <LimitFaction>false</LimitFaction>
      <GridTypeBlock>AllGrids</GridTypeBlock>
      <LimitGrids>false</LimitGrids>
      <LimitPlayers>true</LimitPlayers>
      <Punishment>DeleteBlock</Punishment>
      <IgnoreNpcs>false</IgnoreNpcs>
      <RestrictProjection>true</RestrictProjection>
    </LimitItem>
    <LimitItem>
      <Name>SurvivalKit</Name>
      <BlockList>
        <string>survivalkit</string>
      </BlockList>
      <BlockPairName />
      <Exceptions />
      <Limit>2</Limit>
      <LimitFaction>false</LimitFaction>
      <GridTypeBlock>AllGrids</GridTypeBlock>
      <LimitGrids>true</LimitGrids>
      <LimitPlayers>false</LimitPlayers>
      <Punishment>DeleteBlock</Punishment>
      <IgnoreNpcs>false</IgnoreNpcs>
      <RestrictProjection>true</RestrictProjection>
    </LimitItem>
    <LimitItem>
      <Name>GridGasTanks</Name>
      <BlockList>
        <string>OxygenTank</string>
      </BlockList>
      <BlockPairName />
      <Exceptions />
      <Limit>15</Limit>
      <LimitFaction>false</LimitFaction>
      <GridTypeBlock>AllGrids</GridTypeBlock>
      <LimitGrids>true</LimitGrids>
      <LimitPlayers>false</LimitPlayers>
      <Punishment>DeleteBlock</Punishment>
      <IgnoreNpcs>false</IgnoreNpcs>
      <RestrictProjection>true</RestrictProjection>
    </LimitItem>
    <LimitItem>
      <Name>GridGasGen</Name>
      <BlockList>
        <string>OxygenGenerator</string>
      </BlockList>
      <BlockPairName />
      <Exceptions />
      <Limit>10</Limit>
      <LimitFaction>false</LimitFaction>
      <GridTypeBlock>AllGrids</GridTypeBlock>
      <LimitGrids>true</LimitGrids>
      <LimitPlayers>false</LimitPlayers>
      <Punishment>DeleteBlock</Punishment>
      <IgnoreNpcs>false</IgnoreNpcs>
      <RestrictProjection>true</RestrictProjection>
    </LimitItem>
  </LimitItems>
  <ServerName>BlockLimiter</ServerName>
  <EnableLimits>true</EnableLimits>
  <EnableConvertBlock>true</EnableConvertBlock>
  <BlockOwnershipTransfer>true</BlockOwnershipTransfer>
  <MaxBlockSizeShips>25000</MaxBlockSizeShips>
  <MaxBlockSizeStations>75000</MaxBlockSizeStations>
  <MaxBlocksLargeGrid>0</MaxBlocksLargeGrid>
  <MaxBlocksSmallGrid>15000</MaxBlocksSmallGrid>
  <UseVanillaLimits>false</UseVanillaLimits>
  <EnableLog>true</EnableLog>
  <Annoy>true</Annoy>
  <PunishInterval>300000</PunishInterval>
  <AnnoyMessage>You're over set limit.  Use "!blocklimit mylimit" to access your limits</AnnoyMessage>
  <AnnoyInterval>300</AnnoyInterval>
  <AnnoyDuration>30000</AnnoyDuration>
</BlockLimiterConfig>
```