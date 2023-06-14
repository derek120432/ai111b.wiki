# 請用爬山演算法找出回歸線 
原本是跟著老師hillClimbing2.py
```
import random

def hillClimbing(f, x, y, h=0.01):
    while (True):
        fxy = f(x, y)
        print('x={0:.3f} y={1:.3f} f(x,y)={2:.3f}'.format(x, y, fxy))
        if f(x+h, y) >= fxy:
            x = x + h
        elif f(x-h, y) >= fxy:
            x = x - h
        elif f(x, y+h) >= fxy:
            y = y + h
        elif f(x, y-h) >= fxy:
            y = y - h
        else:
            break
    return (x,y,fxy)

def f(x, y):
    return -1 * ( x*x - 2*x + y*y + 2*y - 8 )

hillClimbing(f, 0, 0)
```
> 發現有問題
# 看莊汶娟同學的程式碼解決
```
import matplotlib.pyplot as plt
import numpy as np

# x = np.array([0, 1, 2, 3, 4], dtype=np.float32)
# y = np.array([2, 3, 4, 5, 6], dtype=np.float32)
x = np.array([0, 1, 2, 3, 4], dtype=np.float32)
y = np.array([1.9, 3.1, 3.9, 5.0, 6.2], dtype=np.float32)

def predict(a1,a2, xt):
	return a1+a2*xt		# y = a0 + a1*x

def MSE(a1,a2, x, y):
	total = 0
	for i in range(len(x)):
		total += (y[i]-predict(a1,a2,x[i]))**2
	return total

def loss(a1,a2):
	return MSE(a1,a2, x, y)

# p = [0.0, 0.0]
# plearn = optimize(loss, p, max_loops=3000, dump_period=1)
def optimize():
    # 請修改這個函數，自動找出讓 loss 最小的 p
    p = [0,0] # 這個值目前是手動填的，請改為自動尋找。(即使改了 x,y 仍然能找到最適合的回歸線)
    h = 0.01
    while(True):
        if (loss(p[0]+h,p[1]) < loss(p[0],p[1])):
            p[0] = p[0] + h
        elif (loss(p[0]-h,p[1]) < loss(p[0],p[1])):
            p[0]= p[0]-h
        elif (loss(p[0],p[1]+h) < loss(p[0],p[1])):
            p[1] = p[1]+h
        elif (loss(p[0],p[1]-h) < loss(p[0],p[1])):
            p[1] = p[1]-h
        else:
            break
    return p

p = optimize()

# Plot the graph
y_predicted = list(map(lambda t: p[0]+p[1]*t, x))
print('y_predicted=', y_predicted)
plt.plot(x, y, 'ro', label='Original data')
plt.plot(x, y_predicted, label='Fitted line')
plt.legend()
plt.show()
```