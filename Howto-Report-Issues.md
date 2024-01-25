Hello,

I'm using roundcube 1.6.5, I'm facing a problem where when using HTML to send email it can't convert special characters to text again.

Example if I select HTML and try to write FORÇA at the end of the submission it displays FORA not recognizing the Ç.

Even the recipient receives FORA instead of FORÇA.

But if I write in HTML format it is functional.

FOR&Ccedil;A

can anyone help?


Header

MIME-Version: 1.0
Date: Thu, 25 Jan 2024 09:15:37 -0300
From: testes@minescorp.com.br
To: pedro.henrique.hostone@gmail.com
Subject: =?UTF-8?Q?Teste_=C3=87?=
Message-ID: <c18bcff2ab470bf1b4510fc5ce677162@minescorp.com.br>
X-Sender: testes@minescorp.com.br
Content-Type: multipart/alternative;
 boundary="=_4fc001ba8d23b0b7162b38023e30a2d4"

--=_4fc001ba8d23b0b7162b38023e30a2d4
Content-Transfer-Encoding: 7bit
Content-Type: text/plain; charset=US-ASCII;
 format=flowed

Teste fora
--=_4fc001ba8d23b0b7162b38023e30a2d4
Content-Transfer-Encoding: quoted-printable
Content-Type: text/html; charset=UTF-8

<html><head><meta http-equiv=3D"Content-Type" content=3D"text/html; charset=
=3DUTF-8" /></head><body style=3D'font-size: 10pt; font-family: Verdana,Gen=
eva,sans-serif'>
<p>Teste fora</p>
</body></html>

--=_4fc001ba8d23b0b7162b38023e30a2d4--