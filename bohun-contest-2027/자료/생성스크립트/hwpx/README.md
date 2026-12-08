# 공모서식(HWP) → 채워진 HWPX 만들기

1. `Conv.java`: 공모서식 `.hwp`를 `.hwpx`로 변환합니다 ([neolord0/hwp2hwpx](https://github.com/neolord0/hwp2hwpx) + hwplib/hwpxlib 사용, Java 8+).
2. 변환된 `.hwpx`의 압축을 풀고 `python3 fill.py <압축 푼 폴더> <출력.hwpx>`를 실행하면 `content.py`의 내용으로 서식을 채웁니다.
3. 내용 수정은 `content.py`만 고치면 됩니다 (앱 장면명, 성취기준 코드 등).

4. K-SEL 기반 수정본은 `CONTENT=content_ksel python3 fill.py <폴더> <출력.hwpx>`로 만듭니다. (`content.py`는 이전 버전 내용)
5. 웹앱 반영본(현재 제출본)은 `틀_KSEL1차.hwpx`를 틀로 쓰는 `fill_v2.py`로 만듭니다. 틀은 반드시 이 파일이어야 합니다(제출본을 틀로 쓰면 오류).
   ```
   python3 -m zipfile -e 틀_KSEL1차.hwpx work
   CONTENT=content_ksel_v2 python3 fill_v2.py work ../../수업안_공모서식_KSEL기반_웹앱반영.hwpx
   ```
   `work`는 실행할 때마다 지우고 새로 풉니다.
