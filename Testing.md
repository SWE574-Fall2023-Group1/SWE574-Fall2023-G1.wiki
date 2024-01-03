### Unit test results

---

#### Mobile
![mobile](https://hackmd.io/_uploads/Syz1-rx_T.png)

https://swe574-fall2023-group1.github.io/mobile-test-coverage/

<a href="https://github.com/SWE574-Fall2023-Group1/SWE574-Fall2023-G1-mobile/actions/workflows/test_apk.yml" target=_blank>CI Test Pipeline - Mobile</a><br/>
  <details>
  <summary>Mobile code coverage report</summary>

<img src="https://github.com/SWE574-Fall2023-Group1/SWE574-Fall2023-G1-mobile/assets/23168063/c9afef9c-077f-4b37-b950-05685048e9db" />
</details>

---

#### Frontend

[Frontend Unit Test ‐ Local Run](https://github.com/SWE574-Fall2023-Group1/SWE574-Fall2023-G1/wiki/Frontend-Unit-Test-%E2%80%90-Local-Run)


<a href="https://github.com/SWE574-Fall2023-Group1/SWE574-Fall2023-G1/actions" target=_blank>CI Test Pipeline - Frontend</a><br/>

  <details>
  <summary>Frontend code coverage report</summary>
<img src="https://github.com/SWE574-Fall2023-Group1/SWE574-Fall2023-G1/assets/23168063/8a909a8e-d3d5-4615-b172-17fe28318767" />
</details>

---

#### Backend

[CI Test Pipeline - Backend](https://github.com/SWE574-Fall2023-Group1/SWE574-Fall2023-G1/actions/workflows/ci-backend.yml)

The coverage in `authentication.py` `functions.py` `recomFunctions.py` is a little bit low. Because, they are not directly API or Model related. So, we only test them manually if we need to test them. Also, we put some warning logs to keep tracking them easily for possible issues. For `views.py` part we have some unused API Views for us to test backend or take action directly. So this is why the `views.py` file has a low rate of coverage. 

<details>
  <summary>Backend code coverage report</summary>
<img src="https://github.com/SWE574-Fall2023-Group1/SWE574-Fall2023-G1/assets/23168063/43134430-3336-4256-a2c2-58a32285ae65" />
</details>
