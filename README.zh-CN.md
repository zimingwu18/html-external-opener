# HTML External Opener

�� Obsidian �ʼ��е������ HTML ���ӣ����������ҳ�档

[��װ���](https://obsidian.md/plugins?id=html-external-opener) �� [���ٿ�ʼ](#���ٿ�ʼ) �� [����](#����) �� [English](README.md)

![����ʾ�⣺Obsidian �ʼ����ӵ�ͬһ Vault �ڵ� HTML �ļ����ٽ����ⲿ������򿪡�](docs/images/overview.zh-CN.svg)

�ѽ���ͼ����HTML �������ҳ��ʾ��ʼǷ���һ��ͨ����ͨ Markdown ���Ӵ򿪡��Ķ���ͼ��ֱ�ӵ�����༭ʱ����ʹ��������塣Ĭ��ʹ��ϵͳ�� HTML �򿪳���Ҳ����ָ���������

- ֧�� Vault �ڵ� `.html`��`.htm` �ļ���
- ���ݵ�ǰ�ʼǽ������ӣ�֧�������ļ����ͱ����Ŀո�
- �ṩԴ��ģʽ��ʵʱԤ���µĴ����
- ��ǰ����ļ��Ƿ�λ�� Vault �ڣ���������������ռ�ʹ�����ݡ�

������ **Obsidian ����� 1.5.0 �����ϰ汾**��֧�� Windows��macOS��Linux����Ҫ�����ļ�ϵͳ Vault��

## ��װ

���**���ϼ� Obsidian ��������г�**������ֱ��������װ��

1. �� **���� �� ��������� �� ���**��
2. ���� **HTML External Opener**��
3. ��� **��װ**��Ȼ��**����**��

[�򿪲���̵�ҳ�� ��](https://obsidian.md/plugins?id=html-external-opener)

![��װ����ʾ�⣺���������������� HTML External Opener����װ�����á�](docs/images/install.zh-CN.svg)

<details>
<summary>�ֶ���װ</summary>

1. �� [���� Release](https://github.com/zimingwu18/html-external-opener/releases/latest) ���� `main.js` �� `manifest.json`��
2. �� Vault �ڴ��� `.obsidian/plugins/html-external-opener/` �ļ��У��������ļ�ֱ�ӷ������С�
3. ���� Obsidian���� **���� �� ���������** �����ò����

</details>

## ���ٿ�ʼ

### 1. �� HTML �ļ��Ž� Vault

���ֿ������ [examples �ļ���](examples)���Ƶ� Vault �У�Ҳ����ʹ���Լ��� HTML �ļ���

```text
��� Vault/
������ examples/
    ������ Start here.md
    ������ weekly-report.html
```

### 2. �ڱʼ�����������

�� `Start here.md` ��д�룺

```markdown
[��ÿ�ܱ���](weekly-report.html)
```

·������ڵ�ǰ�ʼǡ���� HTML �ļ��������ļ�����ͼ����ļ����������� `[�򿪱���](reports/weekly-report.html)`��

![���·��ʾ�⣺�ʼ��� HTML �ļ���ͬһ�ļ��У�����ָ�� weekly-report.html��](docs/images/link-path.zh-CN.svg)

### 3. ��ҳ��

| ��ǰģʽ | ���� |
| --- | --- |
| **�Ķ���ͼ** | ֱ�ӵ�����ӣ����ⲿ�����д� HTML�� |
| **Դ��ģʽ / ʵʱԤ��** | �����Ž� Markdown �����ڣ��� `Ctrl/Cmd + P` ��������壬ִ�� **HTML External Opener: Open HTML link at cursor in external browser**�� |

�ļ��������ո�ʱ���ü����Ű�ס·�����򽫿ո�д�� `%20`��

```markdown
[�򿪱���](<reports/weekly report.html>)
[�򿪱���](reports/weekly%20report.html)
[�򿪱���](reports/ÿ�ܱ���.html)
```

## ����

Ĭ�����ü��ɿ�ʼʹ�á����ϵͳ�� HTML �ļ������ı��༭����������̶�ʹ��ĳ�������������д�����·����

<img src="https://github.com/user-attachments/assets/abad9ae2-fa75-49fd-a67a-9fffbe5e94a6" width="855" alt="Obsidian �еĲ�����ý�ͼ�����������·����HTML ��չ������Ⱦ�������ؿ��ء�" />

*�˴�Ϊ���ý���Ľ�ͼ��ǰ���������ͼ��ʾ��ͼ��*

| ������ | Ĭ��ֵ | ��; |
| --- | --- | --- |
| **Browser executable path** | ���� | ʹ��ϵͳ�� HTML �ļ���������д�������ִ���ļ��ľ���·���󣬸���ָ��������� |
| **HTML extensions** | `html, htm` | �����������չ������Ӣ�Ķ��ŷָ��� |
| **Intercept rendered Markdown links** | ���� | �����Ƿ��Զ�����Ⱦ��ı��� HTML ���ӣ��رպ��Կ�ʹ�ñ༭����� |

Windows �ϵ� Chrome ·��ʾ����

```text
C:\Program Files\Google\Chrome\Application\chrome.exe
```

����������ϵ�ʵ��·��Ϊ׼��macOS ��Ҫ��дӦ�ð��ڵĿ�ִ���ļ������� `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`��

## ��������

| ���� | �Ų鷽�� |
| --- | --- |
| ���û�д�ҳ�� | ȷ�ϲ�������ã��л����Ķ���ͼ�������� **Intercept rendered Markdown links**���༭ģʽ����ʹ��������塣 |
| ��ʾ�Ҳ��� HTML �ļ� | ����ļ���������ڵ�ǰ�ʼǵ�·����ȷ���ļ�λ��ͬһ Vault �ڡ� |
| HTML ���ı��༭���� | �޸�ϵͳ�� HTML �ļ���Ĭ�ϴ򿪳��򣬻���д **Browser executable path**�� |
| ָ��������޷����� | ��дʵ�ʴ��ڵĿ�ִ���ļ��ľ���·������Ҫ���������в����� |
| ҳ���ܴ򿪣����ű�������ʧ�� | ����ģ�鵼�롢����� Service Worker ��Ҫͨ������ Web ���������С� |
| `#section` ê��û����Ч | ָ���������ִ���ļ���ϵͳĬ�ϴ򿪷�ʽ���ᴫ��ê�㡣 |

����������⣬��[�ύ Issue](https://github.com/zimingwu18/html-external-opener/issues/new?template=bug_report.md)������ Obsidian �汾������ϵͳ��ʾ�����Ӻ�ʵ�ʱ��֡�

## ʹ�÷�Χ����˽

���ֻ������ǰ Vault �ڵı����ļ��������� `https:`��`mailto:`��`file:` ���ⲿЭ�顣��֧�� Obsidian �ƶ��ˡ�Զ�̻��Զ��� Vault ��������

��ǰ�����ļ���ʵ·�����ܾ�Խ���ļ���ָ�� Vault �ⲿ�ķ������ӡ�ָ�������ͨ����ʹ�� shell �ķ�ʽ�����������������������Ҳ���ռ�ʹ�����ݡ�

HTML ҳ�汾���Կ���ִ�� JavaScript �����Զ����Դ����ֻ�򿪿�����Դ��ҳ�档��ȫ����ķ�����ʽ�� [SECURITY.md](SECURITY.md)��

## ���빱��

��ӭ�������⡢�����ĵ����ύ��Χ��ȷ�ĸĶ������ؿ�����Ҫ **Node.js 20 �����ϰ汾**��

```bash
npm ci
npm run check
```

������������в��ԡ������������� manifest���������λ�� `main.js` �� `release-assets/`�������ύ�� Git��

[����ָ��](CONTRIBUTING.md) �� [���¼�¼](CHANGELOG.md) �� [��������嵥](PUBLISHING.md) �� [MIT ����֤](LICENSE)
