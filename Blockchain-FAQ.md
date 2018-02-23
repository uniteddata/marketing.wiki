# **Blockchain FAQ**

## **How do you use the blockchain to secure the data?** 
Using the Ethereum Blockchain we can write the hash of an IPFS object to the blockchain, thus a reference
to the data on IPFS will be stored in the blockchain. But instead of storing the raw HASH for the objects, we
can encrypt the hash before we stop it so that the actual IPFS Hash is still private. Moving forward, we are
integrating with BigChainDB and iExec to create a totally decentralized solution.

## **How will Shopin work with retailers and merchants?**
Via the Shopin app, wallet and single sign-on. Shoppers will be recognized across the retail web via their
historical purchase data, which is the most accurate way to get a complete and true understanding of
shoppers as the make purchase across the web. The Shopin profile ensures consumers have the most
personal, “just for you”shopping experience.

## **Are you planning to build this as a “closed ecosystem” between issuers, users and consumers? Or will it be based on open standards and also accessible for other applications?**

Shopin systems, the customer devices, and retailers will be taking part in the ecosystem. The tokens,however,
will be standard Ethereum tokens because Ethereum is the most robust system for smart contracts, which
will be the basis of users’ interactions with each other and with the retailers.
Our core philosophy is to be open in integrations, standards and other applications, working collaboratively
with other companies and products in the blockchain space to help each other grow and form a larger,
cohesive ecosystem.

## **Do you store the data on something like IPFS and not on the phone?**
Data will be stored on the phone in the Shopin app and will encrypted and backed up to IPFSso that it can
be retrieved if users lose their devices. Each user’s Ethereum wallet can also be backed uploaded to IPFS so
that it can be retrieved if the user loses his/her device. Each user’s Ethereum wallet will also be backed up
and can be retrieved from IPSF.

## **Is IPFS or BigChainDB going to be a secure solution?**
We are using a multi sig key system so that two or more keys will be needed to decrypt the IPFS/BigChainDB
data. The third key will be held by a trusted third party. If a wallet is compromised, the files will be moved to
a different set of keys associated with a different ETH address, and the old files will be removed from IPFS
or BigChainDB permanently.

## **Do you have a prototype of the app?**
Not at this stage. This is the second phase of our engineering after the token sale. Right now our focus is:
1. Finish the product pipeline we shared along with the blockchain technologies/integrations with
blockchain companies we want to collaborate with.
2. Build the API integrations like CommerceCloud/DemandWare, Shopify Plus, Oracle, Dynamix etc. for
quick integrations with retailers, merchants and platforms.
3. Build the app and functionality.
4. Focus online first, late offline (in-store) integrations.
5. Focus on fashion, accessories, footwear, cosmetics and then later into home goods.

## **How do you plan to store and recover the encryption key(s) for the data?**
Shopin will employ a multi sig wallet approach so that users can always recover their data and Shopin will
use three signatories, one will be the user, the other will be Shopin and the third will be with a trusted third
party. Securities will be investigated and industry best practices will be used in lieu of this suggestion.

## **So the users will store/restore via a seed? Are you using the same key for the data encryption as well as for the Ethereum transactions? What transactions will be recorded on the blockchain?**
We will store Shopin Token exchanges on the blockchain, but will use private channels to minimize on chain
spam between retailer and Customer to store the transaction logs off chain and write them to the blockchain
periodically or when the channel is closed.
In our first implementation we believed that transaction data can also be encrypted and stored in a ledge
stored in IPFS in its own IPFS folder/directory accessible using a multi-sig system allowing two of many
keys to access the data. This was supposed to one be a stop-gap, as we were hoping Raiden would be
available with the time frames of this project. Private data, would be backed up in different files under the
customer’s own Directory on IPFS.
Since this was not the case, with Raiden being delayed with no solution in sight, we have formed a partnership
with BigChainDB (Germany) to store the data and decentralize the AI/computing power to iExec (France)
with swaps to the Ethereum Network.
Once the user is done shopping, the channel can be closed, and the final exchange can be committed to the
blockchain.

## **How do you plan to handle challenges with Metadata? Wouldn’t it be clear who is shopping where and how often?**
1. Who is the person behind this persona?
2. What have they purchased?
3. What is the SKU level information begins what they purchased (strip out brand identifiers)?
4. How often do they buy that item or a similar one?
5. What do they pay for the different categories of items on average and what is the relationship of what
they pay to the original price of that item?
6. How does this relate to seasonality and fashion trends?
7. Locations of purchases as clusters.
8. Online vs. offline purchases.
9. What form of payment do they use?
10. How much is spent on credit vs cash/credit card?
11. If credit/loan/installments, what are payback terms and limits (later phase)

Our real-time product recommendation engine captures any purchase, wishlist, or removal of an item on the
“Just for You” page when shoppers are logged onto a retail site powered by ShopinIt instantly learns updates
the core Shopin profile and all the other retailers’ product recommendations and marketing collateral in realtime
across our network. 