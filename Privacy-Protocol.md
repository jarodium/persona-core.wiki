# Comm Protocol

This page describes the protocol instated by the Core SecPack server, which all components must follow as the Core will allow only communication from the SecPack.

1. All requests from end-componentes ( henceforth Devices ) must go through their HUB system. No calling home from other channels.

   1.1 - The HUB system will validate the Device's ID by requesting its filesystem's ( or key files ) SHA1 hash, and by requesting a library of pre-approved requests from the SecPack. This library will consist of the Device's range of requests by matching it's class.

   1.2 - Upon receiving it, the HUB will relay the command to the SecPack, by first signaling a request from the Device, by sending the SHA1 hash, the Device's ID and the payload command.

   1.3 - If the SecPack validates the hash against the device listing, the ID and the payload then it will relay the request to the target of the command. All answers are relayed to the HUB without the need of filtering or validation, but the replies must not exceed 255 characters length.

# Privacy Protocol

2. When such need arises, a Device may query personal information about the Human: like for example, a light switch may want to know personal sleep times in order to turn on lights or start dimming them.

   2.1 - The device will target the SecPack and ask for information which is protected by the privacy web service.

   2.2 - Upon validation, the SecPack will check if the Device's HUB is allowed for that kind of inquiry ( it would be better to target the Device's class, but at this point, I'm not sure if I should allow this ).

   2.3 - If the checks are cleared, then the SecPack will reply with information.

Example:

My camera surveillance devices want to know who is that guy inside the house ( which happens to be me ) and they intend to target my photos from the E-ID. If I have blocked that information, then the CSD's won't be able to recognized me and treat me like a guest or a robber. 

This will ensure that not data is relayed to the devices themselves if there are privacy blocks.

# Blacklisting

3. It must be possible to blacklist devices with a permanent block. If the Human is suspicious of such device, he must add the device to the blacklist. Once a device is blacklisted, it will be refused connections to the HUB but it must be able to perform it's functions. In that event the Core System should prompt the user to contact the Core installer company (henceforth CIC ) to validate the device. A device will leave the blacklist in the presence of a Core installer company employee and the Human. 

   3.1 - When the Human gives the order to unlist, the Device should shutdown and format its storage so no files are there.

   3.2 - The Employee of CIC should restore its filesystem and confirm that the hash is accepted by the overall system. 



