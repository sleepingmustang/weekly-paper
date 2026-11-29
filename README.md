weekly-paper

Codeit AI Engineering Bootcamp - Weekly Study Papers

Week 2

Q. 경사하강법으로 모델을 학습시킬 때 학습률을 너무 크게 잡으면 어떤 일이 생길까요? 반대로 너무 작게 잡으면요?


A1. 학습률이 너무 큰 경우

먼저, 학습률이 적정치보다 크면 가중치의 변화량이 필요이상으로 커져 손실 함수의 최솟값을 지나쳐 버린다. 

최솟값에 가까워지지 못하고 양쪽으로 반복 이동하거나, 손실값이 커지면서 최솟값에서 점점 멀어져 학습에 실패할 수 있다.

'''
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-15, 15, 100)
y = x ** 2

plt.plot(x, y)

w = -5
lr = 1.1

for i in range(6):
    plt.scatter(w, w ** 2, color='red')
    w = w - lr * (2 * w)

plt.xlabel('Parameter')
plt.ylabel('Loss')
plt.grid()
plt.show()
'''


A2. 학습률이 너무 작은 경우

반대로 학습률이 너무 작으면 가중치의 변화량이 작아 손실 함수의 최솟값에 수렴하는 데 오랜 시간이 걸릴 수 있으며 

학습 효율이 떨어진다. 또한 제한된 학습 횟수 내에 최솟값에 충분히 가까워지지 못할 수 있다.

'''
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-5, 5, 100)
y = x ** 2

plt.plot(x, y)

w = -5
lr = 0.01

for i in range(10):
    plt.scatter(w, w ** 2, color='red')
    w = w - lr * (2 * w)

plt.xlabel('Parameter')
plt.ylabel('Loss')
plt.grid()
plt.show()
'''

결론

안정적이고 효율적인 학습을 위해서는 모델과 손실 함수에 적절한 학습률을 설정해야 한다.
