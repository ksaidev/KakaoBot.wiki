보이스톡 걸기

    attachment = {'type': 'invite', 'csIP': '', 'csIP6': '', 'csPort': 9000, 'callId': '', 'duration': 0}
    message = {'type': 'invite', 'csIP': '', 'csIP6': '', 'csPort': 9000, 'callId': '', 'duration': 0}
    await chat.channel.sendChat(json.dumps(message),json.dumps(attachment),51)

보이스톡 끊기

    attachment = {'type': 'cancel', 'csIP': '', 'csIP6': '', 'csPort': 9000, 'callId': '', 'duration': 0}
    message = {'type': 'cancel', 'csIP': '', 'csIP6': '', 'csPort': 9000, 'callId': '', 'duration': 0}
    await chat.channel.sendChat(json.dumps(message),json.dumps(attachment),51)

페이스톡 걸기

    attachment = {'type': 'v_invite', 'csIP': '', 'csIP6': '', 'csPort': 9000, 'callId': '', 'duration': 0}
    message = {'type': 'v_invite', 'csIP': '', 'csIP6': '', 'csPort': 9000, 'callId': '', 'duration': 0}
    await chat.channel.sendChat(json.dumps(message),json.dumps(attachment),51)

페이스톡 끊기

    attachment = {'type': 'v_cancel', 'csIP': '', 'csIP6': '', 'csPort': 9000, 'callId': '', 'duration': 0}
    message = {'type': 'v_cancel', 'csIP': '', 'csIP6': '', 'csPort': 9000, 'callId': '', 'duration': 0}
    await chat.channel.sendChat(json.dumps(message),json.dumps(attachment),51)