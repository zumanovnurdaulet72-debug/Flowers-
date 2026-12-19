
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation
from IPython.display import HTML, display

fig = plt.figure(figsize=(7, 7), facecolor="black")
ax = fig.add_subplot(111, projection="3d")
ax.set_facecolor("black")
ax.set_xlim(-2, 2)
ax.set_ylim(-2, 2)
ax.set_zlim(0, 3)
ax.axis("off")

t = np.linspace(0, 1, 50)
a = np.linspace(0, 2*np.pi, 100)
T, A = np.meshgrid(t, a)

def flower(frame):
    ax.clear()
    ax.set_facecolor("black")
    ax.set_xlim(-2, 2)
    ax.set_ylim(-2, 2)
    ax.set_zlim(0, 3)
    ax.axis("off")

    opening = 0.35 + 0.65 * (0.5 - 0.5*np.cos(frame*2*np.pi/100))

    # Гүл жапырақтары
    for k in range(6):
        angle = k*np.pi/3
        spread = opening * (0.35 + 0.8*T)

        X = spread * np.cos(A) * np.cos(angle)
        Y = spread * np.cos(A) * np.sin(angle)
        Z = 1.7 + 0.8*T + 0.35*np.sin(A)*T

        ax.plot_surface(
            X, Y, Z,
            color="#ff4fa3",
            alpha=0.88,
            shade=True
        )

    # Сабағы
    z = np.linspace(0, 1.8, 100)
    ax.plot(
        0.08*np.sin(z*2), 
        0.08*np.cos(z*2),
        z,
        color="limegreen",
        linewidth=5
    )

    # Жапырақтары
    for side in [-1, 1]:
        x = np.linspace(0, side*0.9, 50)
        y = 0.25*np.sin(np.linspace(0, np.pi, 50))
        zz = np.linspace(0.6, 1.1, 50)
        ax.plot(x, y, zz, color="green", linewidth=5)

    # Гүлдің ортасы
    ax.scatter([0], [0], [1.8], color="white", s=100)

    ax.view_init(elev=25, azim=frame*0.8)

ani = FuncAnimation(fig, flower, frames=120, interval=50)

display(HTML(ani.to_jshtml()))
