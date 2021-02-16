사진은 업로드 이후 전송과정이 필요하기 때문에 내장되어 있는

    await chat.sendPhoto(data, w, h)
    await chat.sendPhotoPath(path, w, h)
    await chat.sendPhotoUrl(url, w, h)

함수들을 이용하는것이 편하다

파일도 업로드 이후 전송과정이 필요하지만, 아직 구현하지 못하였다